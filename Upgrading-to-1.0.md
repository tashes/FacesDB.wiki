# Upgrading to FacesDB 1.0

Version 1.0 reads existing pre-1.0 documents, buckets, index configurations, JSONL indexes, and
`.kvstore` cache values in place. A document-schema `migrate()` call is not required.

## Required cutover

Do not perform a rolling mixed-version deployment against one filesystem. Old processes ignore
1.0 locks and index update journals.

1. Stop every old application and worker process using the FacesDB root.
2. Commit or snapshot the authoritative data.
3. Upgrade every service to `facesdb@1.0.0` or later.
4. Start a single process and exercise each collection/index to calculate catalogues and sidecars.
5. Verify document counts, index counts, sample lookups, and cache behavior.
6. Start the remaining application processes.

## Automatic changes on first use

- `.index-catalog.json` is calculated when indexes are first enumerated.
- `.offsets`, `.lookup`, and `.lookup.delta` are calculated when an index first needs them.
- `.kvstore` is imported into `.kvstore-cache` and renamed `.kvstore.legacy`.
- `.locks` is created as operations acquire resources.

The first index access can therefore take longer than steady-state access. Prewarm large indexes
during the maintenance window.

## Rollback warning

After 1.0 accepts indexed writes, older releases cannot see entries in
`<index>.updates.jsonl` until those updates are compacted into the base. Older releases also ignore
the new KV cache. Do not roll back binaries independently after reopening writes; restore the
pre-upgrade snapshot or perform a coordinated data conversion.

## Git status

The 1.0 `.gitignore` excludes calculated sidecars, locks, and caches. Git does not automatically
untrack files that were already committed. Remove obsolete tracked cache/runtime files from the
repository index deliberately, after confirming they are not authoritative application data.
