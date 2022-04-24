# Types

  - [DiskStorage.Backend](./DiskStorage_Backend):
    Represents a storage back-end for the `DiskStorage`. The value is serialized to data
    and stored as file in the file system under a specified location.
  - [ImageCache](./ImageCache):
    Represents a hybrid caching system which is composed by a `MemoryStorage.Backend` and a `DiskStorage.Backend`.
    `ImageCache` is a high level abstract for storing an image as well as its data to disk memory and disk, and
    retrieving them back.
  - [MemoryStorage.Backend](./MemoryStorage_Backend):
    Represents a storage which stores a certain type of value in memory. It provides fast access,
    but limited storing size. The stored value type needs to conform to `CacheCostCalculable`,
    and its `cacheCost` will be used to determine the cost of size for the cache item.
  - [KF.Builder](./KF_Builder):
    A builder class to configure an image retrieving task and set it to a holder view or component.
  - [KingfisherManager](./KingfisherManager):
    Main manager class of Kingfisher. It connects Kingfisher downloader and cache,
    to provide a set of convenience methods to use Kingfisher for tasks.
    You can use this class to retrieve an image via a specified URL from web or cache.
  - [GIFAnimatedImage](./GIFAnimatedImage):
    Represents the decoding for a GIF image. This class extracts frames from an `imageSource`, then
    hold the images for later use.
  - [ImageDownloader](./ImageDownloader):
    Represents a downloading manager for requesting the image with a URL from server.
  - [ImagePrefetcher](./ImagePrefetcher):
    `ImagePrefetcher` represents a downloading manager for requesting many images via URLs, then caching them.
    This is useful when you know a list of image resources and want to download them before showing. It also works with
    some Cocoa prefetching mechanism like table view or collection view `prefetchDataSource`, to start image downloading
    and caching before they display on screen.
  - [RetryContext](./RetryContext):
    Represents a retry context which could be used to determine the current retry status.
  - [SessionDataTask](./SessionDataTask):
    Represents a session data task in `ImageDownloader`. It consists of an underlying `URLSessionDataTask` and
    an array of `TaskCallback`. Multiple `TaskCallback`s could be added for a single downloading data task.
  - [SessionDelegate](./SessionDelegate)
  - [KFImage.Context](./KFImage_Context)
  - [Delegate](./Delegate):
    A class that keeps a weakly reference for `self` when implementing `onXXX` behaviors.
    Instead of remembering to keep `self` as weak in a stored closure:
  - [AnimatedImageView](./AnimatedImageView):
    Represents a subclass of `UIImageView` for displaying animated image.
    Different from showing animated image in a normal `UIImageView` (which load all frames at one time),
    `AnimatedImageView` only tries to load several frames (defined by `framePreloadCount`) to reduce memory usage.
    It provides a tradeoff between memory usage and CPU time. If you have a memory issue when using a normal image
    view to load GIF data, you could give this class a try.
  - [AnimatedImageView.Animator](./AnimatedImageView_Animator):
    An animator which used to drive the data behind `AnimatedImageView`.
  - [Pin](./Pin)
  - [ActiveWarnings](./ActiveWarnings)
  - [PinLayout](./PinLayout)
  - [DiskStorage](./DiskStorage):
    Represents a set of conception related to storage which stores a certain type of value in disk.
    This is a namespace for the disk storage types. A `Backend` with a certain `Config` will be used to describe the
    storage. See these composed types for more information.
  - [CacheType](./CacheType):
    Cache type of a cached image.
  - [ImageCacheResult](./ImageCacheResult):
    Represents the getting image operation from the cache.
  - [MemoryStorage](./MemoryStorage):
    Represents a set of conception related to storage which stores a certain type of value in memory.
    This is a namespace for the memory storage types. A `Backend` with a certain `Config` will be used to describe the
    storage. See these composed types for more information.
  - [StorageExpiration](./StorageExpiration):
    Represents the expiration strategy used in storage.
  - [ExpirationExtending](./ExpirationExtending):
    Represents the expiration extending strategy used in storage to after access.
  - [AVAssetImageDataProvider.AVAssetImageDataProviderError](./AVAssetImageDataProvider_AVAssetImageDataProviderError):
    The possible error might be caused by the `AVAssetImageDataProvider`.
  - [Source](./Source):
    Represents an image setting source for Kingfisher methods.
  - [Source.Identifier](./Source_Identifier):
    Represents the source task identifier when setting an image to a view with extension methods.
  - [KF](./KF):
    A helper type to create image setting tasks in a builder pattern.
    Use methods in this type to create a `KF.Builder` instance and configure image tasks there.
  - [KingfisherError](./KingfisherError):
    Represents all the errors which can happen in Kingfisher framework.
    Kingfisher related methods always throw a `KingfisherError` or invoke the callback with `KingfisherError`
    as its error type. To handle errors from Kingfisher, you switch over the error to get a reason catalog,
    then switch over the reason to know error detail.
  - [KingfisherError.RequestErrorReason](./KingfisherError_RequestErrorReason):
    Represents the error reason during networking request phase.
  - [KingfisherError.ResponseErrorReason](./KingfisherError_ResponseErrorReason):
    Represents the error reason during networking response phase.
  - [KingfisherError.CacheErrorReason](./KingfisherError_CacheErrorReason):
    Represents the error reason during Kingfisher caching system.
  - [KingfisherError.ProcessorErrorReason](./KingfisherError_ProcessorErrorReason):
    Represents the error reason during image processing phase.
  - [KingfisherError.ImageSettingErrorReason](./KingfisherError_ImageSettingErrorReason):
    Represents the error reason during image setting in a view related class.
  - [KingfisherOptionsInfoItem](./KingfisherOptionsInfoItem):
    Represents the available option items could be used in `KingfisherOptionsInfo`.
  - [ImageFormat](./ImageFormat):
    Represents image format.
  - [ImageFormat.JPEGMarker](./ImageFormat_JPEGMarker):
    https://en.wikipedia.org/wiki/JPEG
  - [ImageProcessItem](./ImageProcessItem):
    Represents an item which could be processed by an `ImageProcessor`.
  - [Radius](./Radius):
    Represents a radius specified in a `RoundCornerImageProcessor`.
  - [ContentMode](./ContentMode):
    Represents how a size adjusts itself to fit a target size.
  - [ImageTransition](./ImageTransition):
    Transition effect which will be used when an image downloaded and set by `UIImageView`
    extension API in Kingfisher. You can assign an enum value with transition duration as
    an item in `KingfisherOptionsInfo` to enable the animation transition.
  - [ImageTransition](./ImageTransition)
  - [RetryDecision](./RetryDecision):
    Represents decision of behavior on the current retry.
  - [DelayRetryStrategy.Interval](./DelayRetryStrategy_Interval):
    Represents the interval mechanism which used in a `DelayRetryStrategy`.
  - [CallbackQueue](./CallbackQueue):
    Represents callback queue behaviors when an calling of closure be dispatched.
  - [AnimatedImageView.RepeatCount](./AnimatedImageView_RepeatCount):
    Enumeration that specifies repeat count of GIF
  - [IndicatorType](./IndicatorType):
    Represents the activity indicator type which should be added to
    an image view when an image is being downloaded.
  - [IndicatorSizeStrategy](./IndicatorSizeStrategy)
  - [Fit](./Fit)
  - [HorizontalAlign](./HorizontalAlign):
    Horizontal alignment used with relative positioning methods: above(of relativeView:, aligned:), below(of relativeView:, aligned:), ...
  - [VerticalAlign](./VerticalAlign):
    Vertical alignment used with relative positioning methods: after(of relativeView:, aligned:), before(of relativeView:, aligned:), ...
  - [FitType](./FitType)
  - [WrapType](./WrapType)
  - [LayoutDirection](./LayoutDirection)
  - [PinSafeAreaInsetsDidChangeMode](./PinSafeAreaInsetsDidChangeMode):
    Control how PinLayout will calls `UIView.safeAreaInsetsDidChange` when the `UIView.pin.safeArea` change.
    This support is usefull only on iOS 8/9/10. On iOS 11 `UIView.safeAreaInsetsDidChange` is supported
    natively so this settings have no impact.
  - [DefaultCacheSerializer](./DefaultCacheSerializer):
    Represents a basic and default `CacheSerializer` used in Kingfisher disk cache system.
    It could serialize and deserialize images in PNG, JPEG and GIF format. For
    image other than these formats, a normalized `pngRepresentation` will be used.
  - [DiskStorage.Config](./DiskStorage_Config):
    Represents the config used in a `DiskStorage`.
  - [FormatIndicatedCacheSerializer](./FormatIndicatedCacheSerializer):
    `FormatIndicatedCacheSerializer` lets you indicate an image format for serialized caches.
  - [CacheStoreResult](./CacheStoreResult):
    Represents the caching operation result.
  - [MemoryStorage.Config](./MemoryStorage_Config):
    Represents the config used in a `MemoryStorage`.
  - [AVAssetImageDataProvider](./AVAssetImageDataProvider):
    A data provider to provide thumbnail data from a given AVKit asset.
  - [LocalFileImageDataProvider](./LocalFileImageDataProvider):
    Represents an image data provider for loading from a local file URL on disk.
    Uses this type for adding a disk image to Kingfisher. Compared to loading it
    directly, you can get benefit of using Kingfisher's extension methods, as well
    as applying `ImageProcessor`s and storing the image to `ImageCache` of Kingfisher.
  - [Base64ImageDataProvider](./Base64ImageDataProvider):
    Represents an image data provider for loading image from a given Base64 encoded string.
  - [RawImageDataProvider](./RawImageDataProvider):
    Represents an image data provider for a raw data object.
  - [ImageResource](./ImageResource):
    ImageResource is a simple combination of `downloadURL` and `cacheKey`.
    When passed to image view set methods, Kingfisher will try to download the target
    image from the `downloadURL`, and then store it with the `cacheKey` as the key in cache.
  - [KF.RedirectPayload](./KF_RedirectPayload):
    Represents the detail information when a task redirect happens. It is wrapping necessary information for a
    `ImageDownloadRedirectHandler`. See that protocol for more information.
  - [KingfisherWrapper](./KingfisherWrapper):
    Wrapper for Kingfisher compatible types. This type provides an extension point for
    convenience methods in Kingfisher.
  - [RetrieveImageResult](./RetrieveImageResult):
    Represents the result of a Kingfisher retrieving image task.
  - [PropagationError](./PropagationError):
    A struct that stores some related information of an `KingfisherError`. It provides some context information for
    a pure error so you can identify the error easier.
  - [KingfisherParsedOptionsInfo](./KingfisherParsedOptionsInfo):
    The parsed options info used across Kingfisher methods. Each property in this type corresponds a case member
    in `KingfisherOptionsInfoItem`. When a `KingfisherOptionsInfo` sent to Kingfisher related methods, it will be
    parsed and converted to a `KingfisherParsedOptionsInfo` first, and pass through the internal methods.
  - [Filter](./Filter):
    A wrapper struct for a `Transformer` of CIImage filters. A `Filter`
    value could be used to create a `CIImage` processor.
  - [ImageCreatingOptions](./ImageCreatingOptions):
    Represents a set of image creating options used in Kingfisher.
  - [DefaultImageProcessor](./DefaultImageProcessor):
    The default processor. It converts the input data to a valid image.
    Images of .PNG, .JPEG and .GIF format are supported.
    If an image item is given as `.image` case, `DefaultImageProcessor` will
    do nothing on it and return the associated image.
  - [RectCorner](./RectCorner):
    Represents the rect corner setting when processing a round corner image.
  - [BlendImageProcessor](./BlendImageProcessor):
    Processor for adding an blend mode to images. Only CG-based images are supported.
  - [CompositingImageProcessor](./CompositingImageProcessor):
    Processor for adding an compositing operation to images. Only CG-based images are supported in macOS.
  - [RoundCornerImageProcessor](./RoundCornerImageProcessor):
    Processor for making round corner images. Only CG-based images are supported in macOS,
    if a non-CG image passed in, the processor will do nothing.
  - [Border](./Border)
  - [BorderImageProcessor](./BorderImageProcessor)
  - [ResizingImageProcessor](./ResizingImageProcessor):
    Processor for resizing images.
    If you need to resize a data represented image to a smaller size, use `DownsamplingImageProcessor`
    instead, which is more efficient and uses less memory.
  - [BlurImageProcessor](./BlurImageProcessor):
    Processor for adding blur effect to images. `Accelerate.framework` is used underhood for
    a better performance. A simulated Gaussian blur with specified blur radius will be applied.
  - [OverlayImageProcessor](./OverlayImageProcessor):
    Processor for adding an overlay to images. Only CG-based images are supported in macOS.
  - [TintImageProcessor](./TintImageProcessor):
    Processor for tint images with color. Only CG-based images are supported.
  - [ColorControlsProcessor](./ColorControlsProcessor):
    Processor for applying some color control to images. Only CG-based images are supported.
    watchOS is not supported.
  - [BlackWhiteProcessor](./BlackWhiteProcessor):
    Processor for applying black and white effect to images. Only CG-based images are supported.
    watchOS is not supported.
  - [CroppingImageProcessor](./CroppingImageProcessor):
    Processor for cropping an image. Only CG-based images are supported.
    watchOS is not supported.
  - [DownsamplingImageProcessor](./DownsamplingImageProcessor):
    Processor for downsampling an image. Compared to `ResizingImageProcessor`, this processor
    does not render the images to resize. Instead, it downsamples the input data directly to an
    image. It is a more efficient than `ResizingImageProcessor`. Prefer to use `DownsamplingImageProcessor` as possible
    as you can than the `ResizingImageProcessor`.
  - [ImageProgressive](./ImageProgressive)
  - [ImageLoadingResult](./ImageLoadingResult):
    Represents a success result of an image downloading progress.
  - [DownloadTask](./DownloadTask):
    Represents a task of an image downloading process.
  - [AnyImageModifier](./AnyImageModifier):
    A wrapper for creating an `ImageModifier` easier.
    This type conforms to `ImageModifier` and wraps an image modify block.
    If the `block` throws an error, the original image will be used.
  - [RenderingModeImageModifier](./RenderingModeImageModifier):
    Modifier for setting the rendering mode of images.
  - [FlipsForRightToLeftLayoutDirectionImageModifier](./FlipsForRightToLeftLayoutDirectionImageModifier):
    Modifier for setting the `flipsForRightToLeftLayoutDirection` property of images.
  - [AlignmentRectInsetsImageModifier](./AlignmentRectInsetsImageModifier):
    Modifier for setting the `alignmentRectInsets` property of images.
  - [AnyRedirectHandler](./AnyRedirectHandler):
    A wrapper for creating an `ImageDownloadRedirectHandler` easier.
    This type conforms to `ImageDownloadRedirectHandler` and wraps a redirect request modify block.
  - [AnyModifier](./AnyModifier):
    A wrapper for creating an `ImageDownloadRequestModifier` easier.
    This type conforms to `ImageDownloadRequestModifier` and wraps an image modify block.
  - [DelayRetryStrategy](./DelayRetryStrategy):
    A retry strategy that guides Kingfisher to retry when a `.responseError` happens, with a specified max retry count
    and a certain interval mechanism.
  - [KFAnimatedImage](./KFAnimatedImage)
  - [KFAnimatedImageViewRepresenter](./KFAnimatedImageViewRepresenter):
    A wrapped `UIViewRepresentable` of `AnimatedImageView`
  - [KFImage](./KFImage)
  - [Percent](./Percent)

# Protocols

  - [CacheSerializer](./CacheSerializer):
    An `CacheSerializer` is used to convert some data to an image object after
    retrieving it from disk storage, and vice versa, to convert an image to data object
    for storing to the disk storage.
  - [CacheCostCalculable](./CacheCostCalculable):
    Represents types which cost in memory can be calculated.
  - [DataTransformable](./DataTransformable):
    Represents types which can be converted to and from data.
  - [ImageDataProvider](./ImageDataProvider):
    Represents a data provider to provide image data to Kingfisher when setting with
    `Source.provider` source. Compared to `Source.network` member, it gives a chance
    to load some image data in your own way, as long as you can provide the data
    representation for the image.
  - [Resource](./Resource):
    Represents an image resource at a certain url and a given cache key.
    Kingfisher will use a `Resource` to download a resource from network and cache it with the cache key when
    using `Source.network` as its image setting source.
  - [KFOptionSetter](./KFOptionSetter)
  - [KingfisherCompatible](./KingfisherCompatible):
    Represents an object type that is compatible with Kingfisher. You can use `kf` property to get a
    value in the namespace of Kingfisher.
  - [KingfisherCompatibleValue](./KingfisherCompatibleValue):
    Represents a value type that is compatible with Kingfisher. You can use `kf` property to get a
    value in the namespace of Kingfisher.
  - [CIImageProcessor](./CIImageProcessor):
    Represents a processor based on a `CIImage` `Filter`.
    It requires a filter to create an `ImageProcessor`.
  - [ImageProcessor](./ImageProcessor):
    An `ImageProcessor` would be used to convert some downloaded data to an image.
  - [Placeholder](./Placeholder):
    Represents a placeholder type which could be set while loading as well as
    loading finished without getting an image.
  - [AuthenticationChallengeResponsible](./AuthenticationChallengeResponsible):
    Protocol indicates that an authentication challenge could be handled.
  - [ImageDownloaderDelegate](./ImageDownloaderDelegate):
    Protocol of `ImageDownloader`. This protocol provides a set of methods which are related to image downloader
    working stages and rules.
  - [ImageModifier](./ImageModifier):
    An `ImageModifier` can be used to change properties on an image between cache serialization and the actual use of
    the image. The `modify(_:)` method will be called after the image retrieved from its source and before it returned
    to the caller. This modified image is expected to be only used for rendering purpose, any changes applied by the
    `ImageModifier` will not be serialized or cached.
  - [ImageDownloadRedirectHandler](./ImageDownloadRedirectHandler):
    Represents and wraps a method for modifying request during an image download request redirection.
  - [AsyncImageDownloadRequestModifier](./AsyncImageDownloadRequestModifier):
    Represents and wraps a method for modifying request before an image download request starts in an asynchronous way.
  - [ImageDownloadRequestModifier](./ImageDownloadRequestModifier):
    Represents and wraps a method for modifying request before an image download request starts.
  - [RetryStrategy](./RetryStrategy):
    Defines a retry strategy can be applied to a `.retryStrategy` option.
  - [KFImageProtocol](./KFImageProtocol)
  - [KFImageHoldingView](./KFImageHoldingView)
  - [OptionalProtocol](./OptionalProtocol)
  - [AnimatedImageViewDelegate](./AnimatedImageViewDelegate):
    Protocol of `AnimatedImageView`.
  - [Indicator](./Indicator):
    An indicator type which can be used to show the download task is in progress.
  - [AutoSizeCalculable](./AutoSizeCalculable)
  - [PinSafeAreaInsetsUpdate](./PinSafeAreaInsetsUpdate)
  - [Layoutable](./Layoutable)
  - [PinLayoutObjC](./PinLayoutObjC):
    We must have a different interface for objective-c. The PinLayout's Swift interface use some
    feature not available to objective-c, including overloading.
  - [SizeCalculable](./SizeCalculable)
  - [Anchor](./Anchor):
    UIViews's anchor definition
  - [AnchorList](./AnchorList):
    UIViews's list of anchors.
  - [EdgeList](./EdgeList):
    UIViews's list of edges
  - [HorizontalEdge](./HorizontalEdge):
    UIView's horizontal edges (left/right) definition
  - [VerticalEdge](./VerticalEdge):
    UIView's vertical edges (top/bottom) definition

# Global Typealiases

  - [KFCrossPlatformImage](./KFCrossPlatformImage)
  - [KFCrossPlatformView](./KFCrossPlatformView)
  - [KFCrossPlatformColor](./KFCrossPlatformColor)
  - [KFCrossPlatformImageView](./KFCrossPlatformImageView)
  - [KFCrossPlatformButton](./KFCrossPlatformButton)
  - [KFCrossPlatformImage](./KFCrossPlatformImage)
  - [KFCrossPlatformColor](./KFCrossPlatformColor)
  - [KFCrossPlatformImageView](./KFCrossPlatformImageView)
  - [KFCrossPlatformView](./KFCrossPlatformView)
  - [KFCrossPlatformButton](./KFCrossPlatformButton)
  - [DownloadProgressBlock](./DownloadProgressBlock):
    The downloading progress block type.
    The parameter value is the `receivedSize` of current response.
    The second parameter is the total expected data length from response's "Content-Length" header.
    If the expected length is not available, this block will not be called.
  - [DownloadTaskUpdatedBlock](./DownloadTaskUpdatedBlock):
    The downloading task updated block type. The parameter `newTask` is the updated new task of image setting process.
    It is a `nil` if the image loading does not require an image downloading process. If an image downloading is issued,
    this value will contain the actual `DownloadTask` for you to keep and cancel it later if you need.
  - [KingfisherOptionsInfo](./KingfisherOptionsInfo):
    KingfisherOptionsInfo is a typealias for \[KingfisherOptionsInfoItem\].
    You can use the enum of option item with value to control some behaviors of Kingfisher.
  - [Transformer](./Transformer):
    Represents the type of transformer method, which will be used in to provide a `Filter`.
  - [AuthenticationChallengeResponsable](./AuthenticationChallengeResponsable)
  - [PrefetcherProgressBlock](./PrefetcherProgressBlock):
    Progress update block of prefetcher when initialized with a list of resources.
  - [PrefetcherSourceProgressBlock](./PrefetcherSourceProgressBlock):
    Progress update block of prefetcher when initialized with a list of resources.
  - [PrefetcherCompletionHandler](./PrefetcherCompletionHandler):
    Completion block of prefetcher when initialized with a list of sources.
  - [PrefetcherSourceCompletionHandler](./PrefetcherSourceCompletionHandler):
    Completion block of prefetcher when initialized with a list of sources.
  - [ExecutionQueue](./ExecutionQueue)
  - [IndicatorView](./IndicatorView)
  - [IndicatorView](./IndicatorView)
  - [PEdgeInsets](./PEdgeInsets)
  - [PEdgeInsets](./PEdgeInsets)

# Global Functions

  - [visible(\_:​)](./visible\(__\))
  - [\_pinlayoutSetUnitTest(scale:​)](./_pinlayoutSetUnitTest\(scale_\))

# Global Variables

  - [KingfisherDiskCacheCleanedHashKey](./KingfisherDiskCacheCleanedHashKey):
    Key for array of cleaned hashes in `userInfo` of `KingfisherDidCleanDiskCacheNotification`.

# Operators

  - [|\>](./__)
  - [-](./-)
  - [%](./%25)

# Extensions

  - [CALayer](./CALayer)
  - [Data](./Data)
  - [KFCrossPlatformImage](./KFCrossPlatformImage)
  - [Notification.Name](./Notification_Name)
  - [Optional](./Optional)
  - [PEdgeInsets](./PEdgeInsets)
  - [URL](./URL)
