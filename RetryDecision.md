# RetryDecision

Represents decision of behavior on the current retry.

``` swift
public enum RetryDecision 
```

## Enumeration Cases

### `retry`

A retry should happen. The associated `userInfo` will be pass to the next retry in the `RetryContext` parameter.

``` swift
case retry(userInfo: Any?)
```

### `stop`

There should be no more retry attempt. The image retrieving process will fail with an error.

``` swift
case stop
```
