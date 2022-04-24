# CacheType

Cache type of a cached image.

``` swift
public enum CacheType 
```

  - none: The image is not cached yet when retrieving it.

  - memory: The image is cached in memory.

  - disk: The image is cached in disk.

## Enumeration Cases

### `none`

The image is not cached yet when retrieving it.

``` swift
case none
```

### `memory`

The image is cached in memory.

``` swift
case memory
```

### `disk`

The image is cached in disk.

``` swift
case disk
```

## Properties

### `cached`

Whether the cache type represents the image is already cached or not.

``` swift
public var cached: Bool 
```
