# CacheSerializer

An `CacheSerializer` is used to convert some data to an image object after
retrieving it from disk storage, and vice versa, to convert an image to data object
for storing to the disk storage.

``` swift
public protocol CacheSerializer 
```

## Requirements

### data(with:​original:​)

Gets the serialized data from a provided image
and optional original data for caching to disk.

``` swift
func data(with image: KFCrossPlatformImage, original: Data?) -> Data?
```

#### Parameters

  - image: The image needed to be serialized.
  - original: The original data which is just downloaded. If the image is retrieved from cache instead of downloaded, it will be `nil`.

#### Returns

The data object for storing to disk, or `nil` when no valid data could be serialized.

### image(with:​options:​)

Gets an image from provided serialized data.

``` swift
func image(with data: Data, options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage?
```

#### Parameters

  - data: The data from which an image should be deserialized.
  - options: The parsed options for deserialization.

#### Returns

An image deserialized or `nil` when no valid image could be deserialized.
