# KingfisherError.RequestErrorReason

Represents the error reason during networking request phase.

``` swift
public enum RequestErrorReason 
```

  - emptyRequest: The request is empty. Code 1001.

  - invalidURL: The URL of request is invalid. Code 1002.

  - taskCancelled: The downloading task is cancelled by user. Code 1003.

## Enumeration Cases

### `emptyRequest`

The request is empty. Code 1001.

``` swift
case emptyRequest
```

### `invalidURL`

The URL of request is invalid. Code 1002.

``` swift
case invalidURL(request: URLRequest)
```

  - request: The request is tend to be sent but its URL is invalid.

### `taskCancelled`

The downloading task is cancelled by user. Code 1003.

``` swift
case taskCancelled(task: SessionDataTask, token: SessionDataTask.CancelToken)
```

  - task: The session data task which is cancelled.

  - token: The cancel token which is used for cancelling the task.
