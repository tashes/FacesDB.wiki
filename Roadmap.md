# Roadmap

Here are the functions that still need to be implemented:
- Collections
    - [createCollection](https://github.com/tashes/FacesDB/wiki/roadmap/createcollection)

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