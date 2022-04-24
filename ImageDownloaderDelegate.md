# ImageDownloaderDelegate

Protocol of `ImageDownloader`. This protocol provides a set of methods which are related to image downloader
working stages and rules.

``` swift
public protocol ImageDownloaderDelegate: AnyObject 
```

## Inheritance

`AnyObject`

## Default Implementations

### `imageDownloader(_:willDownloadImageForURL:with:)`

``` swift
public func imageDownloader(
        _ downloader: ImageDownloader,
        willDownloadImageForURL url: URL,
        with request: URLRequest?) 
```

### `imageDownloader(_:didFinishDownloadingImageForURL:with:error:)`

``` swift
public func imageDownloader(
        _ downloader: ImageDownloader,
        didFinishDownloadingImageForURL url: URL,
        with response: URLResponse?,
        error: Error?) 
```

### `imageDownloader(_:didDownload:for:with:)`

``` swift
public func imageDownloader(
        _ downloader: ImageDownloader,
        didDownload image: KFCrossPlatformImage,
        for url: URL,
        with response: URLResponse?) 
```

### `isValidStatusCode(_:for:)`

``` swift
public func isValidStatusCode(_ code: Int, for downloader: ImageDownloader) -> Bool 
```

### `imageDownloader(_:didDownload:with:)`

``` swift
public func imageDownloader(_ downloader: ImageDownloader, didDownload data: Data, with task: SessionDataTask) -> Data? 
```

### `imageDownloader(_:didDownload:for:)`

``` swift
public func imageDownloader(_ downloader: ImageDownloader, didDownload data: Data, for url: URL) -> Data? 
```

## Requirements

### imageDownloader(\_:​willDownloadImageForURL:​with:​)

Called when the `ImageDownloader` object will start downloading an image from a specified URL.

``` swift
func imageDownloader(_ downloader: ImageDownloader, willDownloadImageForURL url: URL, with request: URLRequest?)
```

#### Parameters

  - downloader: The `ImageDownloader` object which is used for the downloading operation.
  - url: URL of the starting request.
  - request: The request object for the download process.

### imageDownloader(\_:​didFinishDownloadingImageForURL:​with:​error:​)

Called when the `ImageDownloader` completes a downloading request with success or failure.

``` swift
func imageDownloader(
        _ downloader: ImageDownloader,
        didFinishDownloadingImageForURL url: URL,
        with response: URLResponse?,
        error: Error?)
```

#### Parameters

  - downloader: The `ImageDownloader` object which is used for the downloading operation.
  - url: URL of the original request URL.
  - response: The response object of the downloading process.
  - error: The error in case of failure.

### imageDownloader(\_:​didDownload:​with:​)

Called when the `ImageDownloader` object successfully downloaded image data from specified URL. This is
your last chance to verify or modify the downloaded data before Kingfisher tries to perform addition
processing on the image data.

``` swift
func imageDownloader(_ downloader: ImageDownloader, didDownload data: Data, with dataTask: SessionDataTask) -> Data?
```

> 

If this method is implemented, `imageDownloader(_:didDownload:for:)` will not be called anymore.

#### Parameters

  - downloader: The `ImageDownloader` object which is used for the downloading operation.
  - data: The original downloaded data.
  - dataTask: The data task contains request and response information of the download.

### imageDownloader(\_:​didDownload:​for:​)

Called when the `ImageDownloader` object successfully downloaded image data from specified URL. This is
your last chance to verify or modify the downloaded data before Kingfisher tries to perform addition
processing on the image data.

``` swift
func imageDownloader(_ downloader: ImageDownloader, didDownload data: Data, for url: URL) -> Data?
```

> 

#### Parameters

  - downloader: The `ImageDownloader` object which is used for the downloading operation.
  - data: The original downloaded data.
  - url: The URL of the original request URL.

#### Returns

The data from which Kingfisher should use to create an image. You need to provide valid data which content is one of the supported image file format. Kingfisher will perform process on this data and try to convert it to an image object.

### imageDownloader(\_:​didDownload:​for:​with:​)

Called when the `ImageDownloader` object successfully downloads and processes an image from specified URL.

``` swift
func imageDownloader(
        _ downloader: ImageDownloader,
        didDownload image: KFCrossPlatformImage,
        for url: URL,
        with response: URLResponse?)
```

#### Parameters

  - downloader: The `ImageDownloader` object which is used for the downloading operation.
  - image: The downloaded and processed image.
  - url: URL of the original request URL.
  - response: The original response object of the downloading process.

### isValidStatusCode(\_:​for:​)

Checks if a received HTTP status code is valid or not.
By default, a status code in range 200..\<400 is considered as valid.
If an invalid code is received, the downloader will raise an `KingfisherError` with
`ResponseErrorReason.invalidHTTPStatusCode` as its reason.

``` swift
func isValidStatusCode(_ code: Int, for downloader: ImageDownloader) -> Bool
```

> 

#### Parameters

  - code: The received HTTP status code.
  - downloader: The `ImageDownloader` object asks for validate status code.

#### Returns

Returns a value to indicate whether this HTTP status code is valid or not.
