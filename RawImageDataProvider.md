# RawImageDataProvider

Represents an image data provider for a raw data object.

``` swift
public struct RawImageDataProvider: ImageDataProvider 
```

## Inheritance

[`ImageDataProvider`](./ImageDataProvider)

## Initializers

### `init(data:cacheKey:)`

Creates an image data provider by the given raw `data` value and a `cacheKey` be used in Kingfisher cache.

``` swift
public init(data: Data, cacheKey: String) 
```

#### Parameters

  - data: The raw data reprensents an image.
  - cacheKey: The key is used for caching the image data. You need a different key for any different image.

## Properties

### `data`

The raw data object to provide to Kingfisher image loader.

``` swift
public let data: Data
```

### `cacheKey`

The key used in cache.

``` swift
public var cacheKey: String
```

## Methods

### `data(handler:)`

``` swift
public func data(handler: @escaping (Result<Data, Error>) -> Void) 
```
