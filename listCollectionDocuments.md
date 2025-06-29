# listCollectionDocuments

## Function Signature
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

## Args

### collection
The collection from which to list the documents.

_Required_

## Return Value
Returns an array of document ids that are present in the collection.