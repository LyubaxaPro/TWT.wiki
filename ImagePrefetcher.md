# ImagePrefetcher

`ImagePrefetcher` represents a downloading manager for requesting many images via URLs, then caching them.
This is useful when you know a list of image resources and want to download them before showing. It also works with
some Cocoa prefetching mechanism like table view or collection view `prefetchDataSource`, to start image downloading
and caching before they display on screen.

``` swift
public class ImagePrefetcher: CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(urls:options:progressBlock:completionHandler:)`

Creates an image prefetcher with an array of URLs.

``` swift
public convenience init(
        urls: [URL],
        options: KingfisherOptionsInfo? = nil,
        progressBlock: PrefetcherProgressBlock? = nil,
        completionHandler: PrefetcherCompletionHandler? = nil)
```

The prefetcher should be initiated with a list of prefetching targets. The URLs list is immutable.
After you get a valid `ImagePrefetcher` object, you call `start()` on it to begin the prefetching process.
The images which are already cached will be skipped without downloading again.

> 

#### Parameters

  - urls: The URLs which should be prefetched.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - progressBlock: Called every time an resource is downloaded, skipped or cancelled.
  - completionHandler: Called when the whole prefetching process finished.

### `init(urls:options:completionHandler:)`

Creates an image prefetcher with an array of URLs.

``` swift
public convenience init(
        urls: [URL],
        options: KingfisherOptionsInfo? = nil,
        completionHandler: PrefetcherCompletionHandler? = nil)
```

The prefetcher should be initiated with a list of prefetching targets. The URLs list is immutable.
After you get a valid `ImagePrefetcher` object, you call `start()` on it to begin the prefetching process.
The images which are already cached will be skipped without downloading again.

> 

#### Parameters

  - urls: The URLs which should be prefetched.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - completionHandler: Called when the whole prefetching process finished.

### `init(resources:options:progressBlock:completionHandler:)`

Creates an image prefetcher with an array of resources.

``` swift
public convenience init(
        resources: [Resource],
        options: KingfisherOptionsInfo? = nil,
        progressBlock: PrefetcherProgressBlock? = nil,
        completionHandler: PrefetcherCompletionHandler? = nil)
```

> 

#### Parameters

  - resources: The resources which should be prefetched. See `Resource` type for more.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - progressBlock: Called every time an resource is downloaded, skipped or cancelled.
  - completionHandler: Called when the whole prefetching process finished.

### `init(resources:options:completionHandler:)`

Creates an image prefetcher with an array of resources.

``` swift
public convenience init(
        resources: [Resource],
        options: KingfisherOptionsInfo? = nil,
        completionHandler: PrefetcherCompletionHandler? = nil)
```

> 

#### Parameters

  - resources: The resources which should be prefetched. See `Resource` type for more.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - completionHandler: Called when the whole prefetching process finished.

### `init(sources:options:progressBlock:completionHandler:)`

Creates an image prefetcher with an array of sources.

``` swift
public convenience init(sources: [Source],
        options: KingfisherOptionsInfo? = nil,
        progressBlock: PrefetcherSourceProgressBlock? = nil,
        completionHandler: PrefetcherSourceCompletionHandler? = nil)
```

> 

#### Parameters

  - sources: The sources which should be prefetched. See `Source` type for more.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - progressBlock: Called every time an source fetching successes, fails, is skipped.
  - completionHandler: Called when the whole prefetching process finished.

### `init(sources:options:completionHandler:)`

Creates an image prefetcher with an array of sources.

``` swift
public convenience init(sources: [Source],
        options: KingfisherOptionsInfo? = nil,
        completionHandler: PrefetcherSourceCompletionHandler? = nil)
```

> 

#### Parameters

  - sources: The sources which should be prefetched. See `Source` type for more.
  - options: Options could control some behaviors. See `KingfisherOptionsInfo` for more.
  - completionHandler: Called when the whole prefetching process finished.

## Properties

### `description`

``` swift
public var description: String 
```

### `maxConcurrentDownloads`

The maximum concurrent downloads to use when prefetching images. Default is 5.

``` swift
public var maxConcurrentDownloads = 5
```

## Methods

### `start()`

Starts to download the resources and cache them. This can be useful for background downloading
of assets that are required for later use in an app. This code will not try and update any UI
with the results of the process.

``` swift
public func start() 
```

### `stop()`

Stops current downloading progress, and cancel any future prefetching activity that might be occuring.

``` swift
public func stop() 
```
