# RetrieveImageResult

Represents the result of a Kingfisher retrieving image task.

``` swift
public struct RetrieveImageResult 
```

## Properties

### `image`

Gets the image object of this result.

``` swift
public let image: KFCrossPlatformImage
```

### `cacheType`

Gets the cache source of the image. It indicates from which layer of cache this image is retrieved.
If the image is just downloaded from network, `.none` will be returned.

``` swift
public let cacheType: CacheType
```

### `source`

The `Source` which this result is related to. This indicated where the `image` of `self` is referring.

``` swift
public let source: Source
```

### `originalSource`

The original `Source` from which the retrieve task begins. It can be different from the `source` property.
When an alternative source loading happened, the `source` will be the replacing loading target, while the
`originalSource` will be kept as the initial `source` which issued the image loading process.

``` swift
public let originalSource: Source
```
