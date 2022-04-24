# ImageDownloader

Represents a downloading manager for requesting the image with a URL from server.

``` swift
open class ImageDownloader 
```

## Initializers

### `init(name:)`

Creates a downloader with name.

``` swift
public init(name: String) 
```

#### Parameters

  - name: The name for the downloader. It should not be empty.

## Properties

### `` `default` ``

The default downloader.

``` swift
public static let `default` 
```

### `downloadTimeout`

The duration before the downloading is timeout. Default is 15 seconds.

``` swift
open var downloadTimeout: TimeInterval = 15.0
```

### `trustedHosts`

A set of trusted hosts when receiving server trust challenges. A challenge with host name contained in this
set will be ignored. You can use this set to specify the self-signed site. It only will be used if you don't
specify the `authenticationChallengeResponder`.

``` swift
open var trustedHosts: Set<String>?
```

If `authenticationChallengeResponder` is set, this property will be ignored and the implementation of
`authenticationChallengeResponder` will be used instead.

### `sessionConfiguration`

Use this to set supply a configuration for the downloader. By default,
NSURLSessionConfiguration.ephemeralSessionConfiguration() will be used.

``` swift
open var sessionConfiguration = URLSessionConfiguration.ephemeral 
```

You could change the configuration before a downloading task starts.
A configuration without persistent storage for caches is requested for downloader working correctly.

### `sessionDelegate`

``` swift
open var sessionDelegate: SessionDelegate 
```

### `requestsUsePipelining`

Whether the download requests should use pipeline or not. Default is false.

``` swift
open var requestsUsePipelining = false
```

### `delegate`

Delegate of this `ImageDownloader` object. See `ImageDownloaderDelegate` protocol for more.

``` swift
open weak var delegate: ImageDownloaderDelegate?
```

### `authenticationChallengeResponder`

A responder for authentication challenge.
Downloader will forward the received authentication challenge for the downloading session to this responder.

``` swift
open weak var authenticationChallengeResponder: AuthenticationChallengeResponsible?
```

## Methods

### `downloadImage(with:options:completionHandler:)`

Downloads an image with a URL and option. Invoked internally by Kingfisher. Subclasses must invoke super.

``` swift
@discardableResult
    open func downloadImage(
        with url: URL,
        options: KingfisherParsedOptionsInfo,
        completionHandler: ((Result<ImageLoadingResult, KingfisherError>) -> Void)? = nil) -> DownloadTask?
```

#### Parameters

  - url: Target URL.
  - options: The options could control download behavior. See `KingfisherOptionsInfo`.
  - completionHandler: Called when the download progress finishes. This block will be called in the queue defined in `.callbackQueue` in `options` parameter.

#### Returns

A downloading task. You could call `cancel` on it to stop the download task.

### `downloadImage(with:options:progressBlock:completionHandler:)`

Downloads an image with a URL and option.

``` swift
@discardableResult
    open func downloadImage(
        with url: URL,
        options: KingfisherOptionsInfo? = nil,
        progressBlock: DownloadProgressBlock? = nil,
        completionHandler: ((Result<ImageLoadingResult, KingfisherError>) -> Void)? = nil) -> DownloadTask?
```

#### Parameters

  - url: Target URL.
  - options: The options could control download behavior. See `KingfisherOptionsInfo`.
  - progressBlock: Called when the download progress updated. This block will be always be called in main queue.
  - completionHandler: Called when the download progress finishes. This block will be called in the queue defined in `.callbackQueue` in `options` parameter.

#### Returns

A downloading task. You could call `cancel` on it to stop the download task.

### `downloadImage(with:options:completionHandler:)`

Downloads an image with a URL and option.

``` swift
@discardableResult
    open func downloadImage(
        with url: URL,
        options: KingfisherOptionsInfo? = nil,
        completionHandler: ((Result<ImageLoadingResult, KingfisherError>) -> Void)? = nil) -> DownloadTask?
```

#### Parameters

  - url: Target URL.
  - options: The options could control download behavior. See `KingfisherOptionsInfo`.
  - completionHandler: Called when the download progress finishes. This block will be called in the queue defined in `.callbackQueue` in `options` parameter.

#### Returns

A downloading task. You could call `cancel` on it to stop the download task.

### `cancelAll()`

Cancel all downloading tasks for this `ImageDownloader`. It will trigger the completion handlers
for all not-yet-finished downloading tasks.

``` swift
public func cancelAll() 
```

If you need to only cancel a certain task, call `cancel()` on the `DownloadTask`
returned by the downloading methods. If you need to cancel all `DownloadTask`s of a certain url,
use `ImageDownloader.cancel(url:)`.

### `cancel(url:)`

Cancel all downloading tasks for a given URL. It will trigger the completion handlers for
all not-yet-finished downloading tasks for the URL.

``` swift
public func cancel(url: URL) 
```

#### Parameters

  - url: The URL which you want to cancel downloading.
