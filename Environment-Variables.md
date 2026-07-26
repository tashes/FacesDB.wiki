# Environment variables

## `FS`

Sets the FacesDB data root.

```bash
FS="/srv/my-application/facesdb"
```

When omitted, FacesDB uses the platform application-data directory:

- macOS: `~/Library/Application Support/FacesDB`
- Windows: `%APPDATA%/FacesDB`
- Linux: `$XDG_DATA_HOME/FacesDB` or `~/.local/share/FacesDB`

Every process sharing a database must resolve `FS` to the same local directory.

## `PAGESIZE`

Controls the number of index entries returned by each finite `viewIndex` or `searchIndex` page.
It defaults to `10`.

```bash
PAGESIZE=100
```

## `FACESDB_MAINTENANCE`

Set this to `off` to prevent FacesDB from starting its automatic index-maintenance worker.

```bash
FACESDB_MAINTENANCE=off
```

Use this for read-only or worker-restricted processes. Pending updates remain visible even when
maintenance is disabled, but their journal continues growing until another process compacts it or
`compactIndex`/`runMaintenance` is called manually.

In test environments (`NODE_ENV=test`), the worker is disabled unless
`FACESDB_MAINTENANCE=on` is explicitly set.
