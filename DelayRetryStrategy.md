# DelayRetryStrategy

A retry strategy that guides Kingfisher to retry when a `.responseError` happens, with a specified max retry count
and a certain interval mechanism.

``` swift
public struct DelayRetryStrategy: RetryStrategy 
```

## Inheritance

[`RetryStrategy`](./RetryStrategy)

## Initializers

### `init(maxRetryCount:retryInterval:)`

Creates a delay retry strategy.

``` swift
public init(maxRetryCount: Int, retryInterval: Interval = .seconds(3)) 
```

#### Parameters

  - maxRetryCount: The max retry count.
  - retryInterval: The retry interval mechanism. By default, `.seconds(3)` is used to provide a constant retry interval.

## Properties

### `maxRetryCount`

The max retry count defined for the retry strategy

``` swift
public let maxRetryCount: Int
```

### `retryInterval`

The retry interval mechanism defined for the retry strategy.

``` swift
public let retryInterval: Interval
```

## Methods

### `retry(context:retryHandler:)`

``` swift
public func retry(context: RetryContext, retryHandler: @escaping (RetryDecision) -> Void) 
```
