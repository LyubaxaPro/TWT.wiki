# DefaultCacheSerializer

Represents a basic and default `CacheSerializer` used in Kingfisher disk cache system.
It could serialize and deserialize images in PNG, JPEG and GIF format. For
image other than these formats, a normalized `pngRepresentation` will be used.

``` swift
public struct DefaultCacheSerializer: CacheSerializer 
```

## Inheritance

[`CacheSerializer`](./CacheSerializer)

## Initializers

### `init()`

Creates a cache serializer that serialize and deserialize images in PNG, JPEG and GIF format.

``` swift
public init() 
```

> 

## Properties

### `` `default` ``

The default general cache serializer used across Kingfisher's cache.

``` swift
public static let `default` 
```

### `compressionQuality`

The compression quality when converting image to a lossy format data. Default is 1.0.

``` swift
public var compressionQuality: CGFloat = 1.0
```

### `preferCacheOriginalData`

Whether the original data should be preferred when serializing the image.
If `true`, the input original data will be checked first and used unless the data is `nil`.
In that case, the serialization will fall back to creating data from image.

``` swift
public var preferCacheOriginalData: Bool = false
```

## Methods

### `data(with:original:)`

``` swift
public func data(with image: KFCrossPlatformImage, original: Data?) -> Data? 
```

  - Parameters:
    
      - image: The image needed to be serialized.
      - original: The original data which is just downloaded.
        If the image is retrieved from cache instead of
        downloaded, it will be `nil`.

  - Returns: The data object for storing to disk, or `nil` when no valid
    data could be serialized.

  - Note:
    Only when `original` contains valid PNG, JPEG and GIF format data, the `image` will be
    converted to the corresponding data type. Otherwise, if the `original` is provided but it is not
    If `original` is `nil`, the input `image` will be encoded as PNG data.

### `image(with:options:)`

Gets an image deserialized from provided data.

``` swift
public func image(with data: Data, options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage? 
```

#### Parameters

  - data: The data from which an image should be deserialized.
  - options: Options for deserialization.

#### Returns

An image deserialized or `nil` when no valid image could be deserialized.
