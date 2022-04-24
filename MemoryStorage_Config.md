# MemoryStorage.Config

Represents the config used in a `MemoryStorage`.

``` swift
public struct Config 
```

## Initializers

### `init(totalCostLimit:cleanInterval:)`

Creates a config from a given `totalCostLimit` value.

``` swift
public init(totalCostLimit: Int, cleanInterval: TimeInterval = 120) 
```

> 

#### Parameters

  - totalCostLimit: Total cost limit of the storage in bytes.
  - cleanInterval: The time interval between the storage do clean work for swiping expired items. Default is 120, means the auto eviction happens once per two minutes.

## Properties

### `totalCostLimit`

Total cost limit of the storage in bytes.

``` swift
public var totalCostLimit: Int
```

### `countLimit`

The item count limit of the memory storage.

``` swift
public var countLimit: Int = .max
```

### `expiration`

The `StorageExpiration` used in this memory storage. Default is `.seconds(300)`,
means that the memory cache would expire in 5 minutes.

``` swift
public var expiration: StorageExpiration 
```

### `cleanInterval`

The time interval between the storage do clean work for swiping expired items.

``` swift
public var cleanInterval: TimeInterval
```

### `keepWhenEnteringBackground`

Whether the newly added items to memory cache should be purged when the app goes to background.

``` swift
public var keepWhenEnteringBackground: Bool = false
```

By default, the cached items in memory will be purged as soon as the app goes to background to ensure
least memory footprint. Enabling this would prevent this behavior and keep the items alive in cache even
when your app is not in foreground anymore.

Default is `false`. After setting `true`, only the newly added cache objects are affected. Existing
objects which are already in the cache while this value was `false` will be still be purged when entering
background.
