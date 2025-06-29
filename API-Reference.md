# API Reference

- Collections
    - [list](#list)
    - [listCollectionDocuments](#listcollectiondocuments)
    - [listCollectionIndexes](#listCollectionIndexes)
    - [deleteCollection](#deleteCollection)
- Documents
    - [createDocument](#createDocument)
    - [viewDocument](#viewDocument)
    - [putDocument](#putDocument)
    - [deleteDocument](#deleteDocument)
- Indexes
    - [createIndex](#createIndex)
    - [viewIndex](#viewIndex)
    - [viewIndexConfig](#viewIndexConfig)
    - [deleteIndex](#deleteIndex)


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

#### collection
The collection from which to list the indexes.

_Required_

### Return Value
Returns an array of index names that are present in the collection.