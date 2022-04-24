# ExpirationExtending

Represents the expiration extending strategy used in storage to after access.

``` swift
public enum ExpirationExtending 
```

  - none: The item expires after the original time, without extending after access.

  - cacheTime: The item expiration extends by the original cache time after each access.

  - expirationTime: The item expiration extends by the provided time after each access.

## Enumeration Cases

### `none`

The item expires after the original time, without extending after access.

``` swift
case none
```

### `cacheTime`

The item expiration extends by the original cache time after each access.

``` swift
case cacheTime
```

### `expirationTime`

The item expiration extends by the provided time after each access.

``` swift
case expirationTime(_ expiration: StorageExpiration)
```
