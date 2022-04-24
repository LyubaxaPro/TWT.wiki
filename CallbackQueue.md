# CallbackQueue

Represents callback queue behaviors when an calling of closure be dispatched.

``` swift
public enum CallbackQueue 
```

  - asyncMain: Dispatch the calling to `DispatchQueue.main` with an `async` behavior.

  - currentMainOrAsync: Dispatch the calling to `DispatchQueue.main` with an `async` behavior if current queue is not
    `.main`. Otherwise, call the closure immediately in current main queue.

  - untouch: Do not change the calling queue for closure.

  - dispatch: Dispatches to a specified `DispatchQueue`.

## Enumeration Cases

### `mainAsync`

Dispatch the calling to `DispatchQueue.main` with an `async` behavior.

``` swift
case mainAsync
```

### `mainCurrentOrAsync`

Dispatch the calling to `DispatchQueue.main` with an `async` behavior if current queue is not
`.main`. Otherwise, call the closure immediately in current main queue.

``` swift
case mainCurrentOrAsync
```

### `untouch`

Do not change the calling queue for closure.

``` swift
case untouch
```

### `dispatch`

Dispatches to a specified `DispatchQueue`.

``` swift
case dispatch(DispatchQueue)
```

## Methods

### `execute(_:)`

``` swift
public func execute(_ block: @escaping () -> Void) 
```
