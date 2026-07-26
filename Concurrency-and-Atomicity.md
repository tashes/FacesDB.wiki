# Concurrency and atomicity

FacesDB coordinates multiple Node.js processes using filesystem-backed FIFO locks. This is
designed for arrangements such as a web application and metadata worker sharing one local data
directory.

## Lock scopes

- KV operations lock individual keys.
- Document operations lock individual document IDs.
- Bucket operations lock individual bucket IDs.
- Index mutations lock only the affected index.
- Collection creation/deletion uses a collection-wide exclusive lock.

Multi-resource operations acquire deterministic SHA-256-sorted lock sets and release them in
reverse order, preventing deadlocks. Shared readers may proceed together; they queue behind an
exclusive writer for the same resource.

## Why `updateDocument` and `updateKV` exist

Waiting in `viewDocument` prevents reading a half-published write, but it cannot protect a later
separate `putDocument`:

```js
// Both processes can read views === 10 before either writes 11.
const article = await viewDocument("articles", id)
await putDocument("articles", id, { ...article, views: article.views + 1 })
```

Atomic update APIs hold the same resource lock across the read and final write:

```js
await updateDocument("articles", id, (article) => ({
  ...article,
  views: article.views + 1,
}))
```

Callbacks must be synchronous and quick. Perform network requests or expensive calculations
before acquiring the lock. KV callers can use `getVersionedKV` plus `compareAndSetKV` when they
need to reject a calculation based on stale state.

## FIFO scheduling and leases

Requests for a resource are processed in strict cross-process arrival order. The labels
`foreground`, `normal`, and `background` appear in diagnostics but do not jump the queue.

Owners maintain short renewable leases. Tickets from dead processes or expired owners are
recovered. The default wait limit is 30 seconds; a timeout removes its waiter and rejects with a
hashed resource identifier.

## Diagnostics and privacy

```js
import { observeResourceLocks } from "facesdb"

const stop = observeResourceLocks((event) => {
  console.log(event.type, event.operation, event.resourceHash)
})

// queued, acquired, released, timeout
stop()
```

Events expose stable SHA-256 resource hashes, timing, queue depth, priority, and an optional
caller namespace. They never expose raw document IDs, KV keys, or values. Listener failures do
not affect database operations.

## Guarantee boundary

The locking guarantee covers multiple local Node.js processes on one host using a local
filesystem. Do not assume equivalent semantics on NFS, SMB, cloud-synchronized folders, or other
network filesystems.

Old pre-1.0 processes do not understand these locks. Never run old and 1.0 processes concurrently
against the same data root.
