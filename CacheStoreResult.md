# CacheStoreResult

Represents the caching operation result.

``` swift
public struct CacheStoreResult 
```

## Properties

### `memoryCacheResult`

The cache result for memory cache. Caching an image to memory will never fail.

``` swift
public let memoryCacheResult: Result<(), Never>
```

### `diskCacheResult`

The cache result for disk cache. If an error happens during caching operation,
you can get it from `.failure` case of this `diskCacheResult`.

``` swift
public let diskCacheResult: Result<(), KingfisherError>
```
