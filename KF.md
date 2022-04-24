# KF

A helper type to create image setting tasks in a builder pattern.
Use methods in this type to create a `KF.Builder` instance and configure image tasks there.

``` swift
public enum KF 
```

## Methods

### `source(_:)`

Creates a builder for a given `Source`.

``` swift
public static func source(_ source: Source?) -> KF.Builder 
```

#### Parameters

  - source: The `Source` object defines data information from network or a data provider.

#### Returns

A `KF.Builder` for future configuration. After configuring the builder, call `set(to:​)` to start the image loading.

### `resource(_:)`

Creates a builder for a given `Resource`.

``` swift
public static func resource(_ resource: Resource?) -> KF.Builder 
```

#### Parameters

  - resource: The `Resource` object defines data information like key or URL.

#### Returns

A `KF.Builder` for future configuration. After configuring the builder, call `set(to:​)` to start the image loading.

### `url(_:cacheKey:)`

Creates a builder for a given `URL` and an optional cache key.

``` swift
public static func url(_ url: URL?, cacheKey: String? = nil) -> KF.Builder 
```

#### Parameters

  - url: The URL where the image should be downloaded.
  - cacheKey: The key used to store the downloaded image in cache. If `nil`, the `absoluteString` of `url` is used as the cache key.

#### Returns

A `KF.Builder` for future configuration. After configuring the builder, call `set(to:​)` to start the image loading.

### `dataProvider(_:)`

Creates a builder for a given `ImageDataProvider`.

``` swift
public static func dataProvider(_ provider: ImageDataProvider?) -> KF.Builder 
```

#### Parameters

  - provider: The `ImageDataProvider` object contains information about the data.

#### Returns

A `KF.Builder` for future configuration. After configuring the builder, call `set(to:​)` to start the image loading.

### `data(_:cacheKey:)`

Creates a builder for some given raw data and a cache key.

``` swift
public static func data(_ data: Data?, cacheKey: String) -> KF.Builder 
```

#### Parameters

  - data: The data object from which the image should be created.
  - cacheKey: The key used to store the downloaded image in cache.

#### Returns

A `KF.Builder` for future configuration. After configuring the builder, call `set(to:​)` to start the image loading.
