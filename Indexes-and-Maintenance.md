# Indexes and automatic maintenance

## Source and calculated files

For an index named `published`, FacesDB stores:

```text
articles/
├── published.json                 # configuration (authoritative)
├── published.jsonl                # compact base (authoritative)
├── published.updates.jsonl        # revisions and tombstones (authoritative)
├── published.offsets              # row → byte ranges (calculated)
├── published.lookup               # document ID → byte range (calculated)
└── published.lookup.delta         # bounded lookup additions (calculated)
```

The logical index is the base plus the latest update for each document ID. Sidecars can always be
rebuilt from JSONL and are ignored by Git.

## Mutation path

`createDocument`, `putDocument`, `updateDocument`, and `deleteDocument` do not rewrite the full
base. They acquire narrow locks and append a revision or tombstone to the update journal. Readers
overlay those updates immediately, so compaction is not required for correctness.

This keeps foreground mutations proportional to the changed records rather than collection size.

## Compaction

Compaction:

1. Briefly locks and rotates the active update journal.
2. Streams the base plus rotated updates into a temporary JSONL file.
3. Builds fresh offsets and lookup files.
4. Briefly locks again and atomically publishes the replacement.
5. Removes the compacted journal while preserving updates written after rotation.

```js
import { compactIndex, runMaintenance } from "facesdb"

await compactIndex("published", "articles")
await runMaintenance({ force: true })
```

## Automatic worker

The first indexed mutation lazily starts an unreferenced worker thread inside the library. It
checks approximately every 30 seconds and compacts when either:

- the journal reaches 64 MiB; or
- its record count reaches the greater of 1,000 and 10% of the base row count.

Only one process can perform global maintenance at a time. Application processes continue to
write to a fresh journal while the expensive merge runs.

```js
import { configureMaintenance } from "facesdb"

configureMaintenance({
  intervalMs: 30_000,
  updateLimitBytes: 64 * 1024 * 1024,
  staleRatio: 0.10,
  minimumUpdateRecords: 1_000,
})
```

Set `FACESDB_MAINTENANCE=off` when worker threads are forbidden.

## Ranking

`rankIndex` first compacts pending updates, snapshots the source, creates bounded sorted runs, and
performs a stable merge. It verifies that the source did not change before publishing. This is an
exact full ranking and is `O(n log n)` in comparisons.

```js
await rankIndex(
  "published",
  "articles",
  (left, right) => right.score - left.score,
  (entry) => entry.deleted === true,
)
```

The exclusion callback runs before sorting. Exceptions preserve the prior published index.

## Lookup and paging

- `viewIndex` uses `published.offsets` to read only the requested byte range.
- `findIndexEntry` binary-searches `published.lookup`, then consults pending updates.
- `searchIndex` remains a linear predicate scan because an arbitrary JavaScript callback cannot
  be represented by a calculated lookup.

Missing or stale sidecars are rebuilt automatically on first use.
