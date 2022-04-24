# StorageExpiration

Represents the expiration strategy used in storage.

``` swift
public enum StorageExpiration 
```

  - never: The item never expires.

  - seconds: The item expires after a time duration of given seconds from now.

  - days: The item expires after a time duration of given days from now.

> 

## Enumeration Cases

### `never`

The item never expires.

``` swift
case never
```

### `seconds`

The item expires after a time duration of given seconds from now.

``` swift
case seconds(TimeInterval)
```

### `days`

The item expires after a time duration of given days from now.

``` swift
case days(Int)
```

### `date`

The item expires after a given date.

``` swift
case date(Date)
```

### `expired`

Indicates the item is already expired. Use this to skip cache.

``` swift
case expired
```
