# Base64ImageDataProvider

Represents an image data provider for loading image from a given Base64 encoded string.

``` swift
public struct Base64ImageDataProvider: ImageDataProvider 
```

## Inheritance

[`ImageDataProvider`](./ImageDataProvider)

## Initializers

### `init(base64String:cacheKey:)`

Creates an image data provider by supplying the Base64 encoded string.

``` swift
public init(base64String: String, cacheKey: String) 
```

#### Parameters

  - base64String: The Base64 encoded string for an image.
  - cacheKey: The key is used for caching the image data. You need a different key for any different image.

## Properties

### `base64String`

The encoded Base64 string for the image.

``` swift
public let base64String: String
```

### `cacheKey`

The key used in cache.

``` swift
public var cacheKey: String
```

## Methods

### `data(handler:)`

``` swift
public func data(handler: (Result<Data, Error>) -> Void) 
```
