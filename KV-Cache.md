# KV cache

The KV subsystem stores frequently used or expensive-to-calculate values that can be rebuilt. It
survives restarts so applications do not need to warm every cache entry on startup, but it should
not be the only copy of permanent business data.

## Storage

```text
.kvstore-cache/
├── manifest.json
└── partitions/
    └── 7f/
        ├── CURRENT
        ├── base-<generation>.jsonl
        ├── base-<generation>.lookup
        └── writers/
            ├── <application-process>.active.jsonl
            └── <worker-process>.active.jsonl
```

A SHA-256 key prefix selects one of 256 storage partitions. A partition is a persistence division,
not a lock scope. Every process writes its own append-only log, so unrelated keys can proceed
concurrently even when they share a partition.

Cache files are Git-ignored. They are calculated runtime state.

## Basic and batch operations

```js
import {
  setKV,
  setManyKV,
  getKV,
  getManyKV,
  hasManyKV,
  deleteManyKV,
} from "facesdb"

await setKV("article:42", { views: 10 })

await setManyKV([
  ["article:42", { views: 11 }],
  ["article:84", { views: 3 }],
])

const values = await getManyKV(["article:42", "missing"])
// [{ views: 11 }, undefined]

await hasManyKV(["article:42", "missing"])
// [true, false]

await deleteManyKV(["article:42", "missing"])
// [true, false]
```

Inputs are validated and cloned before a batch mutation begins. Results align with the original
input. Duplicate sets are applied in order and the last value wins. A batch may span persistence
partitions; atomicity is per locked key/partition, not a global database transaction.

## Atomic read-modify-write

This is unsafe because another process may write between the calls:

```js
const value = await getKV("counter")
await setKV("counter", value + 1)
```

Use `updateKV` instead:

```js
await updateKV("counter", (value = 0) => value + 1)
```

The callback runs while holding the key lock, so it must be synchronous and quick.

When calculation is expensive, use optimistic revisions:

```js
const { value, revision } = await getVersionedKV("homepage")
const rebuilt = await expensiveBuild(value)

const published = await compareAndSetKV("homepage", revision, rebuilt)
if (!published) {
  // The cache changed while rebuilding; discard or retry.
}
```

## Large imports

`setManyKV` returns one result per input and therefore retains input-sized state. Use
`importManyKV` for very large sources:

```js
const result = await importManyKV(sourceAsyncIterable, { batchSize: 10_000 })
// { count: 1_000_000, batches: 100 }
```

Each completed chunk remains committed if later iteration fails.

## Options and durability

```js
await setKV("homepage", value, {
  timeoutMs: 5_000,
  priority: "foreground",
  namespace: "pages",
  durability: "sync",
})
```

- `timeoutMs` defaults to 30 seconds.
- `priority` is diagnostic metadata and never changes strict FIFO ordering.
- `namespace` is optional diagnostic metadata.
- `buffered` durability is the cache-oriented default.
- `sync` requests an fsync before acknowledging the mutation.

## Recovery and compaction

Checksummed writer records allow incomplete or corrupt cache records to be treated as cache
misses. Immutable bases and lookup tables are published by generation. Old writer logs are
retired after compaction without preventing active processes from appending new records.

Pre-1.0 `.kvstore`, snapshot, and WAL files are imported automatically under a cross-process
migration lock. Original files are retained with `.legacy` suffixes.
