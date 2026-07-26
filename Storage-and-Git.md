# Storage layout and Git

An illustrative FacesDB root looks like this:

```text
facesdb/
├── articles/
│   ├── bucket/
│   │   └── <uuid>
│   ├── <document-id>.json
│   ├── .index-catalog.json
│   ├── published.json
│   ├── published.jsonl
│   ├── published.updates.jsonl
│   ├── published.offsets
│   ├── published.lookup
│   └── published.lookup.delta
├── .kvstore-cache/
└── .locks/
```

## Authoritative, Git-friendly files

- `<document-id>.json`: document source of truth
- `<index>.json`: index configuration
- `<index>.jsonl`: compact index base
- `<index>.updates.jsonl`: current index revisions and tombstones
- bucket files, when the application treats them as replicated source data

Commit the base and its update journal together. A clone can reconstruct the same logical index
and rebuild missing sidecars.

## Rebuildable runtime files

The following should be ignored:

```gitignore
*.offsets
*.lookup
*.lookup.delta
.*.updates.rotated.jsonl
.index-catalog.json
.kvstore-cache/
.locks/
.kvstore.snapshot*
.kvstore.wal*
.kvstore.legacy
```

Sidecars and the index catalogue are calculated. Locks are process coordination. KV files are a
rebuildable cache. Rotated update files are transient compaction state.

## Git replication boundary

FacesDB deliberately keeps permanent data in ordinary files, but it does not itself run Git,
push commits, merge branches, or resolve replication conflicts. Applications must coordinate Git
operations and must not replace files underneath active database mutations.

For a consistent snapshot, stop writers or use an application-level maintenance window before
committing/pulling a large set of database changes.
