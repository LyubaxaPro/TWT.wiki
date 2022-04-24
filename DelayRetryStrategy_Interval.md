# DelayRetryStrategy.Interval

Represents the interval mechanism which used in a `DelayRetryStrategy`.

``` swift
public enum Interval 
```

## Enumeration Cases

### `seconds`

The next retry attempt should happen in fixed seconds. For example, if the associated value is 3, the
attempts happens after 3 seconds after the previous decision is made.

``` swift
case seconds(TimeInterval)
```

### `accumulated`

The next retry attempt should happen in an accumulated duration. For example, if the associated value is 3,
the attempts happens with interval of 3, 6, 9, 12, ... seconds.

``` swift
case accumulated(TimeInterval)
```

### `custom`

Uses a block to determine the next interval. The current retry count is given as a parameter.

``` swift
case custom(block: (_ retriedCount: Int) -> TimeInterval)
```
