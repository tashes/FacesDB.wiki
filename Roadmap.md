# Roadmap

Here are the functions that still need to be implemented:
- Collections
    - [createCollection](https://github.com/tashes/FacesDB/wiki/roadmap/#createcollection)
- Sync
    - [openSyncChannel](https://github.com/tashes/FacesDB/wiki/roadmap/#opensyncchannel)
    - [closeSyncChannel](https://github.com/tashes/FacesDB/wiki/roadmap/#closesyncchannel)
    - [syncCollection](https://github.com/tashes/FacesDB/wiki/roadmap/#synccollection)
- Buckets
    - [saveToBucket](https://github.com/tashes/FacesDB/wiki/roadmap/#savetobucket)
    - [viewInBucket](https://github.com/tashes/FacesDB/wiki/roadmap/#viewinbucket)
    - [replaceInBucket](https://github.com/tashes/FacesDB/wiki/roadmap/#replaceinbucket)
    - [deleteFromBucket](https://github.com/tashes/FacesDB/wiki/roadmap/#deletefrombucket)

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

## openSyncChannel

## closeSyncChannel

## syncCollection

## saveToBucket

## viewInBucket

## replaceInBucket

## deleteFromBucket