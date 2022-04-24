# SessionDataTask

Represents a session data task in `ImageDownloader`. It consists of an underlying `URLSessionDataTask` and
an array of `TaskCallback`. Multiple `TaskCallback`s could be added for a single downloading data task.

``` swift
public class SessionDataTask 
```

## Nested Type Aliases

### `CancelToken`

Represents the type of token which used for cancelling a task.

``` swift
public typealias CancelToken = Int
```

## Properties

### `mutableData`

Downloaded raw data of current task.

``` swift
public private(set) var mutableData: Data
```

### `originalURL`

``` swift
public let originalURL: URL?
```

### `task`

The underlying download task. It is only for debugging purpose when you encountered an error. You should not
modify the content of this task or start it yourself.

``` swift
public let task: URLSessionDataTask
```
