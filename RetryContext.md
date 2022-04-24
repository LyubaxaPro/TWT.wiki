# RetryContext

Represents a retry context which could be used to determine the current retry status.

``` swift
public class RetryContext 
```

## Properties

### `source`

The source from which the target image should be retrieved.

``` swift
public let source: Source
```

### `error`

The last error which caused current retry behavior.

``` swift
public let error: KingfisherError
```

### `retriedCount`

The retried count before current retry happens. This value is `0` if the current retry is for the first time.

``` swift
public var retriedCount: Int
```

### `userInfo`

A user set value for passing any other information during the retry. If you choose to use `RetryDecision.retry`
as the retry decision for `RetryStrategy.retry(context:​retryHandler:​)`, the associated value of
`RetryDecision.retry` will be delivered to you in the next retry.

``` swift
public internal(set) var userInfo: Any? = nil
```
