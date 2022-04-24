# PropagationError

A struct that stores some related information of an `KingfisherError`. It provides some context information for
a pure error so you can identify the error easier.

``` swift
public struct PropagationError 
```

## Properties

### `source`

The `Source` to which current `error` is bound.

``` swift
public let source: Source
```

### `error`

The actual error happens in framework.

``` swift
public let error: KingfisherError
```
