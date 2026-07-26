# API reference

This page documents the public API exported by FacesDB 1.0.0. Every function is asynchronous
unless its signature says otherwise.

## Contents

- [Collections](#collections)
- [Documents](#documents)
- [Buckets](#buckets)
- [Indexes](#indexes)
- [Index maintenance](#index-maintenance)
- [KV cache](#kv-cache)
- [Lock diagnostics](#lock-diagnostics)

## Collections

### `list()`

```ts
list(): Promise<string[]>
```

Lists collection directories in the configured FacesDB root. Internal `.locks` and
`.kvstore-cache` directories are excluded.

### `createCollection(collection)`

```ts
createCollection(collection: string): Promise<void>
```

Creates a collection and its bucket directory. It rejects if the collection already exists.

### `listCollectionDocuments(collection)`

```ts
listCollectionDocuments(collection: string): Promise<string[]>
```

Lists the document IDs currently present in a collection.

### `listCollectionIndexes(collection)`

```ts
listCollectionIndexes(collection: string): Promise<string[]>
```

Lists published indexes. On an older database, the first call calculates a hidden index
catalogue; later calls use that catalogue instead of scanning every document filename.

### `deleteCollection(collection)`

```ts
deleteCollection(collection: string): Promise<void>
```

Exclusively locks and recursively deletes the collection. File deletion uses bounded
concurrency, but removing very large numbers of individual files can still be expensive.

### `migrate(collection, transform)`

```ts
migrate<T>(
  collection: string,
  transform: (document: T & { _id: string }) =>
    T & { _id: string } | Promise<T & { _id: string }>,
): Promise<{ migrated: number; changed: number }>
```

Transforms the schema of every document. The returned object must contain the original `_id`.
Changed documents are staged before the commit, concurrent changes are detected, and indexes
are rebuilt after publication. Back up large collections first. This API changes document
schemas; it is **not** required when upgrading FacesDB itself.

## Documents

### `createDocument(collection, document)`

```ts
createDocument<T extends object>(
  collection: string,
  document: T,
): Promise<T & { _id: string }>
```

Clones and stores a JSON-serializable document, assigns `_id`, and appends the corresponding
entries to existing index update journals.

### `viewDocument(collection, id)`

```ts
viewDocument<T>(collection: string, id: string): Promise<T & { _id: string }>
```

Returns the document after waiting for a writer holding that document's lock.

### `putDocument(collection, id, replacement)`

```ts
putDocument<T extends object>(
  collection: string,
  id: string,
  replacement: T,
): Promise<T & { _id: string }>
```

Atomically replaces an existing document and records its new index revisions. `_id` is set from
the `id` argument. This is a last-write-wins replacement; use `updateDocument` for an atomic
read-modify-write.

### `updateDocument(collection, id, updater)`

```ts
updateDocument<T extends object>(
  collection: string,
  id: string,
  updater: (current: T & { _id: string }) => T,
): Promise<T & { _id: string }>
```

Locks the document, reads its current value, calls `updater`, validates the result, and publishes
the document and index revisions before unlocking. The callback must be synchronous and quick.
Calculate expensive inputs before calling this function.

```js
await updateDocument("articles", id, (article) => ({
  ...article,
  views: (article.views ?? 0) + 1,
}))
```

### `deleteDocument(collection, id)`

```ts
deleteDocument(collection: string, id: string): Promise<void>
```

Deletes the document and appends tombstones to affected index journals. Physical index cleanup
happens during compaction.

## Buckets

Buckets store Node.js file data under a generated UUID. Bucket operations use collection- and
bucket-level locks.

### `saveToBucket(collection, value)`

```ts
saveToBucket(collection: string, value: unknown): Promise<string>
```

Stores a value accepted by Node's `writeFileSync`—normally a string, `Buffer`, typed array, or
`DataView`—and returns its UUID. `undefined`, `null`, `NaN`, and other rejected falsy values cannot
be stored; `0` passes FacesDB validation but is not directly writable by Node's file API.

### `viewInBucket(collection, id)`

```ts
viewInBucket<T = unknown>(collection: string, id: string): Promise<T>
```

Reads and returns the bucket entry as a Node.js `Buffer`.

### `deleteFromBucket(collection, id)`

```ts
deleteFromBucket(collection: string, id: string): Promise<void>
```

Deletes the bucket entry if it exists.

## Indexes

Index names are 1–16 letters or underscores. An index entry always contains `_id` plus every
field named by its configuration.

### `createIndex(index, config, collection)`

```ts
createIndex(
  index: string,
  config: Record<string, boolean>,
  collection: string,
): Promise<void>
```

Builds an index from every document. A `true` field is required: documents missing it are
excluded. A `false` field is optional but is still copied into entries. Reads are bounded and
concurrent; document mutations made during the build are reconciled before publication.

```js
await createIndex("published", {
  published: true,
  title: false,
  createdAt: false,
}, "articles")
```

### `viewIndex(index, collection, pageNumber = 0)`

```ts
viewIndex(index: string, collection: string, pageNumber?: number): Promise<object[]>
```

Returns one `PAGESIZE` page in current index order. Pass `Infinity` to read the complete logical
index. Normal pages use calculated byte offsets when the base has no pending updates.

### `searchIndex(index, collection, predicate, pageNumber = 0)`

```ts
searchIndex(
  index: string,
  collection: string,
  predicate: (entry: object) => boolean,
  pageNumber?: number,
): Promise<object[]>
```

Scans the logical index and returns matching entries. Pass `Infinity` to collect all matches.
The predicate is synchronous; search is linear in the number of entries inspected.

### `findIndexEntry(index, collection, documentId)`

```ts
findIndexEntry<T>(
  index: string,
  collection: string,
  documentId: string,
): Promise<T | undefined>
```

Finds one entry by document ID using the calculated lookup plus pending updates. Returns
`undefined` if the document is absent from the logical index.

### `rankIndex(index, collection, sorter, exclusion?)`

```ts
rankIndex<T>(
  index: string,
  collection: string,
  sorter: (left: T, right: T) => number,
  exclusion?: (entry: T) => boolean,
): Promise<void>
```

Filters and stable-sorts the complete index using bounded external-sort runs, then atomically
publishes the result. Equal comparisons retain their original order. Callback or write failures
leave the published source unchanged.

```js
await rankIndex(
  "published",
  "articles",
  (a, b) => b.createdAt - a.createdAt,
  (entry) => entry.hidden === true,
)
```

### `viewIndexConfig(index, collection)`

```ts
viewIndexConfig(index: string, collection: string): Promise<Record<string, boolean>>
```

Returns the index configuration.

### `deleteIndex(index, collection)`

```ts
deleteIndex(index: string, collection: string): Promise<void>
```

Deletes the configuration, JSONL source, update journals, and calculated sidecars.

## Index maintenance

### `compactIndex(index, collection)`

```ts
compactIndex(index: string, collection: string): Promise<boolean>
```

Rotates pending updates, merges them with the base, rebuilds calculated sidecars, and atomically
publishes the replacement. Returns `true` when work was performed and `false` when no updates
needed compaction.

### `configureMaintenance(options = {})`

```ts
configureMaintenance(options?: {
  intervalMs?: number
  updateLimitBytes?: number
  staleRatio?: number
  minimumUpdateRecords?: number
}): void
```

Configures the in-library maintenance worker. Defaults are 30 seconds, 64 MiB, a 10% stale
ratio, and at least 1,000 update records.

### `ensureMaintenanceWorker()`

```ts
ensureMaintenanceWorker(): Worker | undefined
```

Starts the unreferenced maintenance worker if allowed and not already running. Indexed writes do
this automatically, so applications rarely need to call it.

### `runMaintenance(options = {})`

```ts
runMaintenance(options?: MaintenanceOptions & { force?: boolean }): Promise<
  Array<{ collection: string; index: string }>
>
```

Checks every collection and returns the indexes compacted by this run. `{ force: true }` compacts
every index that has pending updates.

### `stopMaintenance()`

```ts
stopMaintenance(): Promise<void>
```

Stops this process's worker. This is mainly useful for controlled shutdowns and tests.

## KV cache

All KV operations accept an optional options object:

```ts
interface KVOptions {
  priority?: "foreground" | "normal" | "background" // diagnostics only
  timeoutMs?: number                                  // default 30,000
  namespace?: string                                  // diagnostics only
  durability?: "buffered" | "sync"                  // default buffered
}
```

Keys are converted to non-empty strings. Values must be JSON-serializable and are defensively
cloned. See [KV Cache](KV-Cache) for persistence and batch semantics.

### `setKV(key, value, options?)`

```ts
setKV<T>(key: string, value: T, options?: KVOptions): Promise<T>
```

Sets one key and returns a clone of the stored value.

### `setManyKV(entries, options?)`

```ts
setManyKV<T>(entries: Array<readonly [string, T]>, options?: KVOptions): Promise<T[]>
```

Validates the complete input before writing and returns cloned values in input order. Duplicate
keys are applied in order, so the last value remains stored. Empty input returns `[]`.

### `getKV(key, options?)` and `getManyKV(keys, options?)`

```ts
getKV<T>(key: string, options?: KVOptions): Promise<T | undefined>
getManyKV<T>(keys: string[], options?: KVOptions): Promise<Array<T | undefined>>
```

Reads cloned values. Batch results align with the input, including duplicates and missing keys.
Reads wait behind a writer for the same key but not writers for unrelated keys.

### `hasKV(key, options?)` and `hasManyKV(keys, options?)`

```ts
hasKV(key: string, options?: KVOptions): Promise<boolean>
hasManyKV(keys: string[], options?: KVOptions): Promise<boolean[]>
```

Tests logical presence. Batch results align with the input.

### `deleteKV(key, options?)` and `deleteManyKV(keys, options?)`

```ts
deleteKV(key: string, options?: KVOptions): Promise<boolean>
deleteManyKV(keys: string[], options?: KVOptions): Promise<boolean[]>
```

Returns whether each key existed. Deletions append cache tombstones; compaction later removes
obsolete records.

### `updateKV(key, updater, options?)`

```ts
updateKV<T>(
  key: string,
  updater: (current: T | undefined) => T,
  options?: KVOptions,
): Promise<T>
```

Performs an atomic read-modify-write while holding the key's exclusive lock. The callback must be
synchronous and quick.

### `getVersionedKV(key, options?)`

```ts
getVersionedKV<T>(key: string, options?: KVOptions): Promise<{
  value: T | undefined
  revision: number
}>
```

Returns a cloned value and its revision. A missing key has revision `0` unless a prior tombstone
provides a later revision.

### `compareAndSetKV(key, expectedRevision, value, options?)`

```ts
compareAndSetKV<T>(
  key: string,
  expectedRevision: number,
  value: T,
  options?: KVOptions,
): Promise<boolean>
```

Stores the value only when the current revision equals `expectedRevision`. This lets expensive
work happen outside the lock and rejects stale results.

### `importManyKV(entries, options?)`

```ts
importManyKV<T>(
  entries: Iterable<readonly [string, T]> | AsyncIterable<readonly [string, T]>,
  options?: KVOptions & { batchSize?: number },
): Promise<{ count: number; batches: number }>
```

Imports very large streams in bounded batches. `batchSize` defaults to 10,000 and must be between
1 and 100,000. Completed batches are not rolled back if a later input or persistence error occurs.

## Lock diagnostics

### `observeKVLocks(listener)`

```ts
observeKVLocks(listener: (event: LockEvent) => void): () => void
```

Observes KV lock events and returns an unsubscribe function.

### `observeResourceLocks(listener)`

```ts
observeResourceLocks(listener: (event: LockEvent) => void): () => void
```

Observes document, index, collection, bucket, and KV resource events. Events are `queued`,
`acquired`, `released`, or `timeout`. They contain SHA-256 hashes rather than raw keys or values.
Listener exceptions are isolated from database operations.

```js
const unsubscribe = observeKVLocks((event) => {
  console.log(event.type, event.keyHash, event.waitMs)
})

// ...operations...
unsubscribe()
```
