# API Reference

- Collections
    - [list](https://github.com/tashes/FacesDB/wiki/API-Reference#list)
    - [listCollectionDocuments](#listcollectiondocuments)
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