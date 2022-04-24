# Resource

Represents an image resource at a certain url and a given cache key.
Kingfisher will use a `Resource` to download a resource from network and cache it with the cache key when
using `Source.network` as its image setting source.

``` swift
public protocol Resource 
```

## Default Implementations

### `convertToSource(overrideCacheKey:)`

Converts `self` to a valid `Source` based on its `downloadURL` scheme. A `.provider` with
`LocalFileImageDataProvider` associated will be returned if the URL points to a local file. Otherwise,
`.network` is returned.

``` swift
public func convertToSource(overrideCacheKey: String? = nil) -> Source 
```

## Requirements

### cacheKey

The key used in cache.

``` swift
var cacheKey: String 
```

### downloadURL

The target image URL.

``` swift
var downloadURL: URL 
```
