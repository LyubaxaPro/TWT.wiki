# ImageLoadingResult

Represents a success result of an image downloading progress.

``` swift
public struct ImageLoadingResult 
```

## Properties

### `image`

The downloaded image.

``` swift
public let image: KFCrossPlatformImage
```

### `url`

Original URL of the image request.

``` swift
public let url: URL?
```

### `originalData`

The raw data received from downloader.

``` swift
public let originalData: Data
```
