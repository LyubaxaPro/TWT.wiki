# DownloadTask

Represents a task of an image downloading process.

``` swift
public struct DownloadTask 
```

## Properties

### `sessionTask`

The `SessionDataTask` object bounded to this download task. Multiple `DownloadTask`s could refer
to a same `sessionTask`. This is an optimization in Kingfisher to prevent multiple downloading task
for the same URL resource at the same time.

``` swift
public let sessionTask: SessionDataTask
```

When you `cancel` a `DownloadTask`, this `SessionDataTask` and its cancel token will be pass through.
You can use them to identify the cancelled task.

### `cancelToken`

The cancel token which is used to cancel the task. This is only for identify the task when it is cancelled.
To cancel a `DownloadTask`, use `cancel` instead.

``` swift
public let cancelToken: SessionDataTask.CancelToken
```

## Methods

### `cancel()`

Cancel this task if it is running. It will do nothing if this task is not running.

``` swift
public func cancel() 
```

> 

If you need to cancel all `DownloadTask`s of a url, use `ImageDownloader.cancel(url:)`. If you need to cancel
all downloading tasks of an `ImageDownloader`, use `ImageDownloader.cancelAll()`.
