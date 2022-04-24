# KingfisherParsedOptionsInfo

The parsed options info used across Kingfisher methods. Each property in this type corresponds a case member
in `KingfisherOptionsInfoItem`. When a `KingfisherOptionsInfo` sent to Kingfisher related methods, it will be
parsed and converted to a `KingfisherParsedOptionsInfo` first, and pass through the internal methods.

``` swift
public struct KingfisherParsedOptionsInfo 
```

## Initializers

### `init(_:)`

``` swift
public init(_ info: KingfisherOptionsInfo?) 
```

## Properties

### `targetCache`

``` swift
public var targetCache: ImageCache? = nil
```

### `originalCache`

``` swift
public var originalCache: ImageCache? = nil
```

### `downloader`

``` swift
public var downloader: ImageDownloader? = nil
```

### `transition`

``` swift
public var transition: ImageTransition = .none
```

### `downloadPriority`

``` swift
public var downloadPriority: Float = URLSessionTask.defaultPriority
```

### `forceRefresh`

``` swift
public var forceRefresh = false
```

### `fromMemoryCacheOrRefresh`

``` swift
public var fromMemoryCacheOrRefresh = false
```

### `forceTransition`

``` swift
public var forceTransition = false
```

### `cacheMemoryOnly`

``` swift
public var cacheMemoryOnly = false
```

### `waitForCache`

``` swift
public var waitForCache = false
```

### `onlyFromCache`

``` swift
public var onlyFromCache = false
```

### `backgroundDecode`

``` swift
public var backgroundDecode = false
```

### `preloadAllAnimationData`

``` swift
public var preloadAllAnimationData = false
```

### `callbackQueue`

``` swift
public var callbackQueue: CallbackQueue = .mainCurrentOrAsync
```

### `scaleFactor`

``` swift
public var scaleFactor: CGFloat = 1.0
```

### `requestModifier`

``` swift
public var requestModifier: AsyncImageDownloadRequestModifier? = nil
```

### `redirectHandler`

``` swift
public var redirectHandler: ImageDownloadRedirectHandler? = nil
```

### `processor`

``` swift
public var processor: ImageProcessor = DefaultImageProcessor.default
```

### `imageModifier`

``` swift
public var imageModifier: ImageModifier? = nil
```

### `cacheSerializer`

``` swift
public var cacheSerializer: CacheSerializer = DefaultCacheSerializer.default
```

### `keepCurrentImageWhileLoading`

``` swift
public var keepCurrentImageWhileLoading = false
```

### `onlyLoadFirstFrame`

``` swift
public var onlyLoadFirstFrame = false
```

### `cacheOriginalImage`

``` swift
public var cacheOriginalImage = false
```

### `onFailureImage`

``` swift
public var onFailureImage: Optional<KFCrossPlatformImage?> = .none
```

### `alsoPrefetchToMemory`

``` swift
public var alsoPrefetchToMemory = false
```

### `loadDiskFileSynchronously`

``` swift
public var loadDiskFileSynchronously = false
```

### `diskStoreWriteOptions`

``` swift
public var diskStoreWriteOptions: Data.WritingOptions = []
```

### `memoryCacheExpiration`

``` swift
public var memoryCacheExpiration: StorageExpiration? = nil
```

### `memoryCacheAccessExtendingExpiration`

``` swift
public var memoryCacheAccessExtendingExpiration: ExpirationExtending = .cacheTime
```

### `diskCacheExpiration`

``` swift
public var diskCacheExpiration: StorageExpiration? = nil
```

### `diskCacheAccessExtendingExpiration`

``` swift
public var diskCacheAccessExtendingExpiration: ExpirationExtending = .cacheTime
```

### `processingQueue`

``` swift
public var processingQueue: CallbackQueue? = nil
```

### `progressiveJPEG`

``` swift
public var progressiveJPEG: ImageProgressive? = nil
```

### `alternativeSources`

``` swift
public var alternativeSources: [Source]? = nil
```

### `retryStrategy`

``` swift
public var retryStrategy: RetryStrategy? = nil
```

### `lowDataModeSource`

``` swift
public var lowDataModeSource: Source? = nil
```
