# FacesDB 1.0 documentation

FacesDB is a local-first, filesystem-backed database for Node.js. Documents and indexes use
human-readable JSON and JSONL source files, making the authoritative data easy to inspect,
back up, and replicate with tools such as Git. Rebuildable binary sidecars accelerate index
access without replacing those source files.

Version 1.0 adds cross-process resource locking, append-only index updates, automatic index
maintenance, ranked indexes, atomic read-modify-write operations, and a persistent rebuildable
KV cache.

## Install

```bash
npm install facesdb@1
```

FacesDB supports ESM and CommonJS:

```js
import { createCollection, createDocument, viewDocument } from "facesdb"

// CommonJS:
// const { createCollection, createDocument, viewDocument } = require("facesdb")

await createCollection("articles")
const article = await createDocument("articles", {
  title: "A local-first database",
  published: true,
})
console.log(await viewDocument("articles", article._id))
```

Collection names are 1–16 lowercase letters. Document IDs are generated 24-character
hexadecimal strings.

## Where to go next

- [Complete API reference](API-Reference)
- [Indexes and automatic maintenance](Indexes-and-Maintenance)
- [KV cache](KV-Cache)
- [Concurrency and atomicity](Concurrency-and-Atomicity)
- [Storage layout and Git](Storage-and-Git)
- [Upgrading from pre-1.0 releases](Upgrading-to-1.0)
- [Environment variables](Environment-Variables)

## Important model

Documents are authoritative long-term data. Indexes are derived views of those documents. The
KV system is a restart-persistent cache for values that can be rebuilt; it is not intended to be
the sole long-term source of truth.

All public operations return promises. FacesDB coordinates processes that share a **local
filesystem on one host**. Network filesystems are outside the locking guarantee.
