# API Reference

- Collections
    - [list](#list)
    - [createCollection](#createcollection)
    - [listCollectionDocuments](#listcollectiondocuments)
    - [listCollectionIndexes](#listcollectionindexes)
    - [deleteCollection](#deletecollection)
    - [migrate](#migrate)
- Documents
    - [createDocument](#createdocument)
    - [viewDocument](#viewdocument)
    - [putDocument](#putdocument)
    - [deleteDocument](#deletedocument)
- Buckets
    - [saveInBucket](#saveinbucket)
    - [viewInBucket](#viewinbucket)
    - [deleteFromBucket](#deletefrombucket)
- Indexes
    - [createIndex](#createindex)
    - [viewIndex](#viewindex)
    - [searchIndex](#searchindex)
    - [viewIndexConfig](#viewindexconfig)
    - [deleteIndex](#deleteindex)
- KV Stores
    - [setKV](#setkv)
    - [getKV](#getkv)
    - [deleteKV](#deletekv)
    - [hasKV](#haskv)


## list

### Function Signature

```
list() -> <
    @type('array')
    @each(
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    )
>
```

### Return Value
It returns a list of all the collections currently in the directory.

## createCollection

### Function Signature
```
createCollection(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <>
```

### Args

#### collection
The name of the collection

## listCollectionDocuments

### Function Signature
```
listCollectionDocuments(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <
    @type('array')
    @each(
        @type('string')
        @match(@raw('/^[0-9a-fA-F]{24}$/'))
    )
>
```

### Args

#### collection
The collection from which to list the documents.

_Required_

### Return Value
Returns an array of document ids that are present in the collection.

## listCollectionIndexes

### Function Signature
```
listCollectionIndexes(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <
    @type('array')
    @each(
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    )
>
```
### Args

#### collection
The collection from which to list the indexes.

_Required_

### Return Value
Returns an array of index names that are present in the collection.

## deleteCollection

### Function Signature
```
deleteCollection(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <>
```

### Args

#### collection
The collection which is to be deleted.

_Required_

## migrate

### Function Signature
```
migrate(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/')),
    transform
        @type('function')
        @returns(
            @type('object')
            @prop('_id', @type('string'))
        )
) -> <
    @type('object')
    @prop('migrated', @type('number'))
    @prop('changed', @type('number'))
>
```

### Args

#### collection
Name of the collection whose documents should be migrated.

_Required_

#### transform
A callback that receives each document object. It must return a new object containing the same _id. Returning an identical document skips any write for that record.

_Required_

### Return Value
Resolves with { migrated, changed }, where migrated is the total number of documents processed and changed counts how many were actually rewritten.

### Notes
- Documents are processed sequentially for small collections and with bounded concurrency for collections over 1000 items.
- Changes are transactional: each updated document is staged in a hidden temporary folder, originals are backed up, and everything is swapped atomically. Any error restores the previous state and surfaces the failure to the caller.
- Indexes are rebuilt once after all document updates succeed so they reflect the new document shapes

## createDocument

### Function Signature
```
createDocument(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    documentobj
        @type('object')
        @keys(
            @type('string')
        )
) -> <
    @type('object')
    @keys(
        @type('string')
    )
>
```

### Args

#### collection
The collection where the document is created.

_Required_

#### documentobj
The object that is saved in the document (It's saved as JSON)

_Required_

### Return Value
Returns the document object with the `_id` field. The `_id` is generated.

## viewDocument

### Function Signature
```
viewDocument(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    document
        @type('string')
        @match(@raw('/^[0-9a-fA-F]{24}$/'))
) -> <
    @type('object')
    @keys(
        @type('string')
    )
>
```

### Args

#### collection
The collection where the document is situated.

#### document
The document id of the document in the collection.

### Return Value
Returns the document object with the `_id` field.

## putDocument

### Function Signature
```
putDocument(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    document
        @type('string')
        @match(@raw('/^[0-9a-fA-F]{24}$/'))
    documentobj
        @type('object')
        @keys(
            @type('string')
        )
) -> <
    @type('object')
    @keys(
        @type('string')
    )
>
```

### Args

#### collection
The collection where this document is stored

#### document
The document ID of the document to be updated

#### documentobj
The object to replace the currently saved document

### Return Value
Returns the document object with the _id field.

## deleteDocument

### Function Signature
```
deleteDocument(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    document
        @type('string')
        @match(@raw('/^[0-9a-fA-F]{24}$/'))
) -> <>
```

### Args

#### collection
The collection where the document is stored

#### document
The document ID of the document to be deleted

## saveInBucket

### Function Signature
```
saveInBucket(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    object
        @type(@not(@raw('undefined')))
) -> <
    @type('string')
    @match(@raw('/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/'))
>
```

### Args

#### collection
The collection where the object is to be stored

#### object
The object to be stored in the bucket. It can be anything except for undefined, null or NaN.

### Return Value
This function returns the id of the object stored in the bucket.

## viewInBucket

### Function Signature
```
viewInBucket(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    id
        @type('string')
        @match(@raw('/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/'))
) -> <
    @type(@not(@raw('undefined')))
>
```

### Args

#### collection
The collection where the object is stored

#### id
the id of the object stored in the bucket.

### Return Value
The object stored in the bucket.

## deleteFromBucket

### Function Signature
```
deleteFromBucket(
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    id
        @type('string')
        @match(@raw('/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/'))
) -> <>
```

### Args

#### collection
The collection where the object is stored

#### id
the id of the object stored in the bucket.

## createIndex

### Function Signature
```
createIndex(
    index
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    config
        @type('object')
        @keys(
            @type('string')
        )
        @values(
            @type('boolean')
        )
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <>
```

### Args

#### Index
The index name

#### config
The config of the index. The object is the property name and the boolean representing if the property is required to be defined or not. All the properties in the config will be put into the index.

#### collection
The collection where the index should be stored.

## viewIndex

### Function Signature
```
viewIndex(
    index
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    pageNumber
        @type('number')
        @gte('0')
) -> <
    @type('array')
    @each(
        @type('object')
        @keys(
            @type('string')
            @required(@raw('[ "_id" ]'))
        )
    )
>
```

### Args

#### index
The index name

#### collection
The collection where the index should be stored.

#### pageNumber
The page number of the index fetched. The page number will give the next `process.env.PAGESIZE` number of index entries. If the page number is `Infinity`, it will return the entire index.

_Optional_

### Return Value
An array of index entries at a page number.

## searchIndex

### Function Signature
```
searchIndex(
    index
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
    fn 
        @type('function')
    pageNumber
        @type('number')
        @gte('0')
) -> <
    @type('array')
    @each(
        @type('object')
        @keys(
            @type('string')
            @required(@raw('[ "_id" ]'))
        )
    )
>
```

### Args

#### index
The index name to be searched.

#### collection
The collection from which the index is searched.

#### fn
A filter function that determines which documents to include in the search results. It should return `true` for documents that match the search criteria.

#### pageNumber
The page number indicating which part of the results to retrieve. If set to `Infinity`, it retrieves all matching documents without pagination.

_Optional_

### Return Value
Returns an array of documents that match the search criteria, as determined by the supplied filter function `fn`. Each document will contain an `_id` field.

## viewIndexConfig

### Function Signature
```
viewIndexConfig(
    index
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <
    @type('object')
    @keys(
        @type('string')
    )
    @values(
        @type('boolean')
    )
>
```

### Args

#### index
The index name.

#### collection
The collection name where the index is stored.

### Return Value
Returns the config of the index.

## deleteIndex

### Function Signature
```
deleteIndex(
    index
        @type('string')
        @match(@raw('/^[a-zA-Z_]{1,16}$/'))
    collection
        @type('string')
        @match(@raw('/^[a-z]{1,16}$/'))
) -> <>
```

### Args

#### index
The index name to be deleted.

#### collection
The collection where the index is stored.

## setKV

### Function Signature
```
setKV(
    key
        @type('string')
        @minLength(1),
    value
        @type('json')
) -> <
    @type('json')
>
```

### Args

**key**
Unique identifier for the entry. Blank strings and null/undefined values are rejected.

_Required_

**value**
Any JSON-serializable payload (objects, arrays, primitives, or null). Values are deep-cloned before storage to keep callers from mutating the in-memory copy.

_Required_

### Return Value
Resolves with a deep clone of the value that was stored. All data is persisted to the FacesDB data root under env("FS")/.kvstore.

## getKV

### Function Signature
```
getKV(
    key
        @type('string')
        @minLength(1)
) -> <
    @type('union')
    @options(
        @type('json'),
        @type('undefined')
    )
>
```

### Args

**key**
Identifier to look up.

_Required_

### Return Value
If present, returns a deep-cloned copy of the stored JSON payload so callers can mutate it safely. Resolves with undefined when the key does not exist.

## deleteKV

### Function Signature
```
deleteKV(
    key
        @type('string')
        @minLength(1)
) -> <
    @type('boolean')
>
```

### Args

**key**
Identifier of the record to remove.

_Required_

### Return Value
Resolves with true when the key existed and was deleted, otherwise false. Deletions are immediately flushed to env("FS")/.kvstore.

## hasKV

### Function Signature
```
hasKV(
    key
        @type('string')
        @minLength(1)
) -> <
    @type('boolean')
>
```

### Args

**key**
Identifier to check.

_Required_

### Return Value
Returns true if the key is present in the in-memory Map (and therefore in the persisted .kvstore file), else false.