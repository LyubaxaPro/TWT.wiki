# MemoryStorage.Backend

Represents a storage which stores a certain type of value in memory. It provides fast access,
but limited storing size. The stored value type needs to conform to `CacheCostCalculable`,
and its `cacheCost` will be used to determine the cost of size for the cache item.

``` swift
public class Backend<T: CacheCostCalculable> 
```

You can config a `MemoryStorage.Backend` in its initializer by passing a `MemoryStorage.Config` value.
or modifying the `config` property after it being created. The backend of `MemoryStorage` has
upper limitation on cost size in memory and item count. All items in the storage has an expiration
date. When retrieved, if the target item is already expired, it will be recognized as it does not
exist in the storage. The `MemoryStorage` also contains a scheduled self clean task, to evict expired
items from memory.

## Initializers

### `init(config:)`

Creates a `MemoryStorage` with a given `config`.

``` swift
public init(config: Config) 
```

#### Parameters

  - config: The config used to create the storage. It determines the max size limitation, default expiration setting and more.

## Properties

### `config`

The config used in this storage. It is a value you can set and
use to config the storage in air.

``` swift
public var config: Config 
```

## Methods

### `removeExpired()`

Removes the expired values from the storage.

``` swift
public func removeExpired() 
```

### `store(value:forKey:expiration:)`

Stores a value to the storage under the specified key and expiration policy.

``` swift
public func store(
            value: T,
            forKey key: String,
            expiration: StorageExpiration? = nil)
```

#### Parameters

  - value: The value to be stored.
  - key: The key to which the `value` will be stored.
  - expiration: The expiration policy used by this store action.

#### Throws

No error will

### `value(forKey:extendingExpiration:)`

Gets a value from the storage.

``` swift
public func value(forKey key: String, extendingExpiration: ExpirationExtending = .cacheTime) -> T? 
```

#### Parameters

  - key: The cache key of value.
  - extendingExpiration: The expiration policy used by this getting action.

#### Returns

The value under `key` if it is valid and found in the storage. Otherwise, `nil`.

### `isCached(forKey:)`

Whether there is valid cached data under a given key.

``` swift
public func isCached(forKey key: String) -> Bool 
```

#### Parameters

  - key: The cache key of value.

#### Returns

If there is valid data under the key, `true`. Otherwise, `false`.

### `remove(forKey:)`

Removes a value from a specified key.

``` swift
public func remove(forKey key: String) 
```

#### Parameters

  - key: The cache key of value.

### `removeAll()`

Removes all values in this storage.

``` swift
public func removeAll() 
```
