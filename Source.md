# Source

Represents an image setting source for Kingfisher methods.

``` swift
public enum Source 
```

A `Source` value indicates the way how the target image can be retrieved and cached.

  - network: The target image should be got from network remotely. The associated `Resource`
    value defines detail information like image URL and cache key.

  - provider: The target image should be provided in a data format. Normally, it can be an image
    from local storage or in any other encoding format (like Base64).

## Inheritance

`Hashable`

## Enumeration Cases

### `network`

The target image should be got from network remotely. The associated `Resource`
value defines detail information like image URL and cache key.

``` swift
case network(Resource)
```

### `provider`

The target image should be provided in a data format. Normally, it can be an image
from local storage or in any other encoding format (like Base64).

``` swift
case provider(ImageDataProvider)
```

## Properties

### `cacheKey`

The cache key defined for this source value.

``` swift
public var cacheKey: String 
```

### `url`

The URL defined for this source value.

``` swift
public var url: URL? 
```

For a `.network` source, it is the `downloadURL` of associated `Resource` instance.
For a `.provider` value, it is always `nil`.

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `==`

``` swift
public static func == (lhs: Source, rhs: Source) -> Bool 
```
