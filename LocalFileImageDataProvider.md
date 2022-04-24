# LocalFileImageDataProvider

Represents an image data provider for loading from a local file URL on disk.
Uses this type for adding a disk image to Kingfisher. Compared to loading it
directly, you can get benefit of using Kingfisher's extension methods, as well
as applying `ImageProcessor`s and storing the image to `ImageCache` of Kingfisher.

``` swift
public struct LocalFileImageDataProvider: ImageDataProvider 
```

## Inheritance

[`ImageDataProvider`](./ImageDataProvider)

## Initializers

### `init(fileURL:cacheKey:loadingQueue:)`

Creates an image data provider by supplying the target local file URL.

``` swift
public init(
        fileURL: URL,
        cacheKey: String? = nil,
        loadingQueue: ExecutionQueue = .dispatch(DispatchQueue.global(qos: .userInitiated))
    ) 
```

#### Parameters

  - fileURL: The file URL from which the image be loaded.
  - cacheKey: The key is used for caching the image data. By default, the `absoluteString` of `fileURL` is used.
  - loadingQueue: The queue where the file loading should happen. By default, the dispatch queue of `.global(qos: .userInitiated)` will be used.

## Properties

### `fileURL`

The file URL from which the image be loaded.

``` swift
public let fileURL: URL
```

### `cacheKey`

The key used in cache.

``` swift
public var cacheKey: String
```

### `contentURL`

The URL of the local file on the disk.

``` swift
public var contentURL: URL? 
```

## Methods

### `data(handler:)`

``` swift
public func data(handler:@escaping (Result<Data, Error>) -> Void) 
```
