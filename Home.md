# FacesDB Documentation

Welcome to the FacesDB documentation! FacesDB is a local-first database solution designed to offer seamless data management and synchronization across various environments. Whether your application requires offline capabilities or efficient syncing with a central database, FacesDB provides the tools necessary for robust and user-friendly data handling.

## Key Concepts

### Local-First Design

FacesDB prioritizes local storage, ensuring that your application runs efficiently regardless of network conditions. This approach allows your application to function smoothly without constant internet connectivity, making it ideal for scenarios where offline access is a priority.

### Synchronization

One of the core features of FacesDB is its efficient synchronization mechanism. When network connectivity is re-established, FacesDB automatically syncs local data with the central database, maintaining consistency and integrity across all devices and platforms.

### User-Friendly API

FacesDB provides a straightforward API designed to simplify common database operations. With intuitive functions to create, update, view, and delete documents, developers can focus on building their applications without worrying about complex database interactions.

## Getting Started

### Installation

To start using FacesDB in your project, install it via npm:

```bash
npm install facesdb
```

### Basic Usage

Begin by importing FacesDB functions into your project:

```javascript
import { createCollection, createDocument, putDocument, viewDocument, deleteDocument } from "facesdb";
```

#### Create a Collection

```javascript
await createCollection("myCollection");
```

#### Create a Document

```javascript
const doc = await createDocument("myCollection", { item: "value" });
console.log(doc);
```

#### Update a Document

```javascript
await putDocument("myCollection", "<document_id>", { newItem: "newValue" });
```

#### View a Document

```javascript
const doc = await viewDocument("myCollection", "<document_id>");
console.log(doc);
```

#### Delete a Document

```javascript
await deleteDocument("myCollection", "<document_id>");
```

## API Reference
- Collections
    - [list](https://github.com/tashes/FacesDB/wiki/list)
    - [listCollectionDocuments](https://github.com/tashes/FacesDB/wiki/listcollectiondocuments)
    - [listCollectionIndexes]()
    - [deleteCollection]()
- Documents
    - [createDocument]()
    - [viewDocument]()
    - [putDocument]()
    - [deleteDocument]()
- Indexes
    - [createIndex]()
    - [viewIndex]()
    - [viewIndexConfig]()
    - [deleteIndex]()