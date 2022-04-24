# ImageCacheResult

Represents the getting image operation from the cache.

``` swift
public enum ImageCacheResult 
```

  - disk: The image can be retrieved from disk cache.

  - memory: The image can be retrieved memory cache.

  - none: The image does not exist in the cache.

## Enumeration Cases

### `disk`

The image can be retrieved from disk cache.

``` swift
case disk(KFCrossPlatformImage)
```

### `memory`

The image can be retrieved memory cache.

``` swift
case memory(KFCrossPlatformImage)
```

### `none`

The image does not exist in the cache.

``` swift
case none
```

## Properties

### `image`

Extracts the image from cache result. It returns the associated `Image` value for
`.disk` and `.memory` case. For `.none` case, `nil` is returned.

``` swift
public var image: KFCrossPlatformImage? 
```

### `cacheType`

Returns the corresponding `CacheType` value based on the result type of `self`.

``` swift
public var cacheType: CacheType 
```
