# DiskStorage.Backend

Represents a storage back-end for the `DiskStorage`. The value is serialized to data
and stored as file in the file system under a specified location.

``` swift
public class Backend<T: DataTransformable> 
```

You can config a `DiskStorage.Backend` in its initializer by passing a `DiskStorage.Config` value.
or modifying the `config` property after it being created. `DiskStorage` will use file's attributes to keep
track of a file for its expiration or size limitation.

## Initializers

### `init(config:)`

Creates a disk storage with the given `DiskStorage.Config`.

``` swift
public convenience init(config: Config) throws 
```

#### Parameters

  - config: The config used for this disk storage.

#### Throws

An error if the folder for storage cannot be got or created.

## Properties

### `config`

The config used for this disk storage.

``` swift
public var config: Config
```

### `directoryURL`

``` swift
public let directoryURL: URL
```

## Methods

### `store(value:forKey:expiration:writeOptions:)`

Stores a value to the storage under the specified key and expiration policy.

``` swift
public func store(
            value: T,
            forKey key: String,
            expiration: StorageExpiration? = nil,
            writeOptions: Data.WritingOptions = []) throws
```

#### Parameters

  - value: The value to be stored.
  - key: The key to which the `value` will be stored. If there is already a value under the key, the old value will be overwritten by `value`.
  - expiration: The expiration policy used by this store action.
  - writeOptions: Data writing options used the new files.

#### Throws

An error during converting the value to a data format or during writing it to disk.

### `value(forKey:extendingExpiration:)`

Gets a value from the storage.

``` swift
public func value(forKey key: String, extendingExpiration: ExpirationExtending = .cacheTime) throws -> T? 
```

#### Parameters

  - key: The cache key of value.
  - extendingExpiration: The expiration policy used by this getting action.

#### Throws

An error during converting the data to a value or during operation of disk files.

#### Returns

The value under `key` if it is valid and found in the storage. Otherwise, `nil`.

### `isCached(forKey:)`

Whether there is valid cached data under a given key.

``` swift
public func isCached(forKey key: String) -> Bool 
```

> 

#### Parameters

  - key: The cache key of value.

#### Returns

If there is valid data under the key, `true`. Otherwise, `false`.

### `isCached(forKey:referenceDate:)`

Whether there is valid cached data under a given key and a reference date.

``` swift
public func isCached(forKey key: String, referenceDate: Date) -> Bool 
```

> 

#### Parameters

  - key: The cache key of value.
  - referenceDate: A reference date to check whether the cache is still valid.

#### Returns

If there is valid data under the key, `true`. Otherwise, `false`.

### `remove(forKey:)`

Removes a value from a specified key.

``` swift
public func remove(forKey key: String) throws 
```

#### Parameters

  - key: The cache key of value.

#### Throws

An error during removing the value.

### `removeAll()`

Removes all values in this storage.

``` swift
public func removeAll() throws 
```

#### Throws

An error during removing the values.

### `cacheFileURL(forKey:)`

The URL of the cached file with a given computed `key`.

``` swift
public func cacheFileURL(forKey key: String) -> URL 
```

> 

#### Parameters

  - key: The final computed key used when caching the image. Please note that usually this is not the `cacheKey` of an image `Source`. It is the computed key with processor identifier considered.

### `removeExpiredValues()`

Removes all expired values from this storage.

``` swift
public func removeExpiredValues() throws -> [URL] 
```

#### Throws

A file manager error during removing the file.

#### Returns

The URLs for removed files.

### `totalSize()`

Gets the total file size of the folder in bytes.

``` swift
public func totalSize() throws -> UInt 
```
