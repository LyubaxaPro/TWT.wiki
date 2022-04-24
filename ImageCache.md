# ImageCache

Represents a hybrid caching system which is composed by a `MemoryStorage.Backend` and a `DiskStorage.Backend`.
`ImageCache` is a high level abstract for storing an image as well as its data to disk memory and disk, and
retrieving them back.

``` swift
open class ImageCache 
```

While a default image cache object will be used if you prefer the extension methods of Kingfisher, you can create
your own cache object and configure its storages as your need. This class also provide an interface for you to set
the memory and disk storage config.

## Nested Type Aliases

### `DiskCachePathClosure`

Closure that defines the disk cache path from a given path and cacheName.

``` swift
public typealias DiskCachePathClosure = (URL, String) -> URL
```

## Initializers

### `init(memoryStorage:diskStorage:)`

Creates an `ImageCache` from a customized `MemoryStorage` and `DiskStorage`.

``` swift
public init(
        memoryStorage: MemoryStorage.Backend<KFCrossPlatformImage>,
        diskStorage: DiskStorage.Backend<Data>)
```

#### Parameters

  - memoryStorage: The `MemoryStorage.Backend` object to use in the image cache.
  - diskStorage: The `DiskStorage.Backend` object to use in the image cache.

### `init(name:)`

Creates an `ImageCache` with a given `name`. Both `MemoryStorage` and `DiskStorage` will be created
with a default config based on the `name`.

``` swift
public convenience init(name: String) 
```

#### Parameters

  - name: The name of cache object. It is used to setup disk cache directories and IO queue. You should not use the same `name` for different caches, otherwise, the disk storage would be conflicting to each other. The `name` should not be an empty string.

### `init(name:cacheDirectoryURL:diskCachePathClosure:)`

Creates an `ImageCache` with a given `name`, cache directory `path`
and a closure to modify the cache directory.

``` swift
public convenience init(
        name: String,
        cacheDirectoryURL: URL?,
        diskCachePathClosure: DiskCachePathClosure? = nil
    ) throws
```

#### Parameters

  - name: The name of cache object. It is used to setup disk cache directories and IO queue. You should not use the same `name` for different caches, otherwise, the disk storage would be conflicting to each other.
  - cacheDirectoryURL: Location of cache directory URL on disk. It will be internally pass to the initializer of `DiskStorage` as the disk cache directory. If `nil`, the cache directory under user domain mask will be used.
  - diskCachePathClosure: Closure that takes in an optional initial path string and generates the final disk cache path. You could use it to fully customize your cache path.

#### Throws

An error that happens during image cache creating, such as unable to create a directory at the given path.

## Properties

### `` `default` ``

The default `ImageCache` object. Kingfisher will use this cache for its related methods if there is no
other cache specified. The `name` of this default cache is "default", and you should not use this name
for any of your customize cache.

``` swift
public static let `default` 
```

### `memoryStorage`

The `MemoryStorage.Backend` object used in this cache. This storage holds loaded images in memory with a
reasonable expire duration and a maximum memory usage. To modify the configuration of a storage, just set
the storage `config` and its properties.

``` swift
public let memoryStorage: MemoryStorage.Backend<KFCrossPlatformImage>
```

### `diskStorage`

The `DiskStorage.Backend` object used in this cache. This storage stores loaded images in disk with a
reasonable expire duration and a maximum disk usage. To modify the configuration of a storage, just set
the storage `config` and its properties.

``` swift
public let diskStorage: DiskStorage.Backend<Data>
```

## Methods

### `store(_:original:forKey:options:toDisk:completionHandler:)`

``` swift
open func store(_ image: KFCrossPlatformImage,
                    original: Data? = nil,
                    forKey key: String,
                    options: KingfisherParsedOptionsInfo,
                    toDisk: Bool = true,
                    completionHandler: ((CacheStoreResult) -> Void)? = nil)
```

### `store(_:original:forKey:processorIdentifier:cacheSerializer:toDisk:callbackQueue:completionHandler:)`

Stores an image to the cache.

``` swift
open func store(_ image: KFCrossPlatformImage,
                      original: Data? = nil,
                      forKey key: String,
                      processorIdentifier identifier: String = "",
                      cacheSerializer serializer: CacheSerializer = DefaultCacheSerializer.default,
                      toDisk: Bool = true,
                      callbackQueue: CallbackQueue = .untouch,
                      completionHandler: ((CacheStoreResult) -> Void)? = nil)
```

#### Parameters

  - image: The image to be stored.
  - original: The original data of the image. This value will be forwarded to the provided `serializer` for further use. By default, Kingfisher uses a `DefaultCacheSerializer` to serialize the image to data for caching in disk, it checks the image format based on `original` data to determine in which image format should be used. For other types of `serializer`, it depends on their implementation detail on how to use this original data.
  - key: The key used for caching the image.
  - identifier: The identifier of processor being used for caching. If you are using a processor for the image, pass the identifier of processor to this parameter.
  - serializer: The `CacheSerializer`
  - toDisk: Whether this image should be cached to disk or not. If `false`, the image is only cached in memory. Otherwise, it is cached in both memory storage and disk storage. Default is `true`.
  - callbackQueue: The callback queue on which `completionHandler` is invoked. Default is `.untouch`. For case that `toDisk` is `false`, a `.untouch` queue means `callbackQueue` will be invoked from the caller queue of this method. If `toDisk` is `true`, the `completionHandler` will be called from an internal file IO queue. To change this behavior, specify another `CallbackQueue` value.
  - completionHandler: A closure which is invoked when the cache operation finishes.

### `storeToDisk(_:forKey:processorIdentifier:expiration:callbackQueue:completionHandler:)`

``` swift
open func storeToDisk(
        _ data: Data,
        forKey key: String,
        processorIdentifier identifier: String = "",
        expiration: StorageExpiration? = nil,
        callbackQueue: CallbackQueue = .untouch,
        completionHandler: ((CacheStoreResult) -> Void)? = nil)
```

### `removeImage(forKey:processorIdentifier:fromMemory:fromDisk:callbackQueue:completionHandler:)`

Removes the image for the given key from the cache.

``` swift
open func removeImage(forKey key: String,
                          processorIdentifier identifier: String = "",
                          fromMemory: Bool = true,
                          fromDisk: Bool = true,
                          callbackQueue: CallbackQueue = .untouch,
                          completionHandler: (() -> Void)? = nil)
```

#### Parameters

  - key: The key used for caching the image.
  - identifier: The identifier of processor being used for caching. If you are using a processor for the image, pass the identifier of processor to this parameter.
  - fromMemory: Whether this image should be removed from memory storage or not. If `false`, the image won't be removed from the memory storage. Default is `true`.
  - fromDisk: Whether this image should be removed from disk storage or not. If `false`, the image won't be removed from the disk storage. Default is `true`.
  - callbackQueue: The callback queue on which `completionHandler` is invoked. Default is `.untouch`.
  - completionHandler: A closure which is invoked when the cache removing operation finishes.

### `retrieveImage(forKey:options:callbackQueue:completionHandler:)`

Gets an image for a given key from the cache, either from memory storage or disk storage.

``` swift
open func retrieveImage(
        forKey key: String,
        options: KingfisherParsedOptionsInfo,
        callbackQueue: CallbackQueue = .mainCurrentOrAsync,
        completionHandler: ((Result<ImageCacheResult, KingfisherError>) -> Void)?)
```

#### Parameters

  - key: The key used for caching the image.
  - options: The `KingfisherParsedOptionsInfo` options setting used for retrieving the image.
  - callbackQueue: The callback queue on which `completionHandler` is invoked. Default is `.mainCurrentOrAsync`.
  - completionHandler: A closure which is invoked when the image getting operation finishes. If the image retrieving operation finishes without problem, an `ImageCacheResult` value will be sent to this closure as result. Otherwise, a `KingfisherError` result with detail failing reason will be sent.

### `retrieveImage(forKey:options:callbackQueue:completionHandler:)`

Gets an image for a given key from the cache, either from memory storage or disk storage.

``` swift
open func retrieveImage(forKey key: String,
                               options: KingfisherOptionsInfo? = nil,
                        callbackQueue: CallbackQueue = .mainCurrentOrAsync,
                     completionHandler: ((Result<ImageCacheResult, KingfisherError>) -> Void)?)
```

Note: This method is marked as `open` for only compatible purpose. Do not overide this method. Instead, override
the version receives `KingfisherParsedOptionsInfo` instead.

#### Parameters

  - key: The key used for caching the image.
  - options: The `KingfisherOptionsInfo` options setting used for retrieving the image.
  - callbackQueue: The callback queue on which `completionHandler` is invoked. Default is `.mainCurrentOrAsync`.
  - completionHandler: A closure which is invoked when the image getting operation finishes. If the image retrieving operation finishes without problem, an `ImageCacheResult` value will be sent to this closure as result. Otherwise, a `KingfisherError` result with detail failing reason will be sent.

### `retrieveImageInMemoryCache(forKey:options:)`

Gets an image for a given key from the memory storage.

``` swift
open func retrieveImageInMemoryCache(
        forKey key: String,
        options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage?
```

#### Parameters

  - key: The key used for caching the image.
  - options: The `KingfisherParsedOptionsInfo` options setting used for retrieving the image.

#### Returns

The image stored in memory cache, if exists and valid. Otherwise, if the image does not exist or has already expired, `nil` is returned.

### `retrieveImageInMemoryCache(forKey:options:)`

Gets an image for a given key from the memory storage.

``` swift
open func retrieveImageInMemoryCache(
        forKey key: String,
        options: KingfisherOptionsInfo? = nil) -> KFCrossPlatformImage?
```

Note: This method is marked as `open` for only compatible purpose. Do not overide this method. Instead, override
the version receives `KingfisherParsedOptionsInfo` instead.

#### Parameters

  - key: The key used for caching the image.
  - options: The `KingfisherOptionsInfo` options setting used for retrieving the image.

#### Returns

The image stored in memory cache, if exists and valid. Otherwise, if the image does not exist or has already expired, `nil` is returned.

### `retrieveImageInDiskCache(forKey:options:callbackQueue:completionHandler:)`

Gets an image for a given key from the disk storage.

``` swift
open func retrieveImageInDiskCache(
        forKey key: String,
        options: KingfisherOptionsInfo? = nil,
        callbackQueue: CallbackQueue = .untouch,
        completionHandler: @escaping (Result<KFCrossPlatformImage?, KingfisherError>) -> Void)
```

#### Parameters

  - key: The key used for caching the image.
  - options: The `KingfisherOptionsInfo` options setting used for retrieving the image.
  - callbackQueue: The callback queue on which `completionHandler` is invoked. Default is `.untouch`.
  - completionHandler: A closure which is invoked when the operation finishes.

### `clearCache(completion:)`

Clears the memory & disk storage of this cache. This is an async operation.

``` swift
public func clearCache(completion handler: (() -> Void)? = nil) 
```

#### Parameters

  - handler: A closure which is invoked when the cache clearing operation finishes. This `handler` will be called from the main queue.

### `clearMemoryCache()`

Clears the memory storage of this cache.

``` swift
@objc public func clearMemoryCache() 
```

### `clearDiskCache(completion:)`

Clears the disk storage of this cache. This is an async operation.

``` swift
open func clearDiskCache(completion handler: (() -> Void)? = nil) 
```

#### Parameters

  - handler: A closure which is invoked when the cache clearing operation finishes. This `handler` will be called from the main queue.

### `cleanExpiredCache(completion:)`

Clears the expired images from memory & disk storage. This is an async operation.

``` swift
open func cleanExpiredCache(completion handler: (() -> Void)? = nil) 
```

### `cleanExpiredMemoryCache()`

Clears the expired images from disk storage.

``` swift
open func cleanExpiredMemoryCache() 
```

### `cleanExpiredDiskCache(completion:)`

Clears the expired images from disk storage. This is an async operation.

``` swift
open func cleanExpiredDiskCache(completion handler: (() -> Void)? = nil) 
```

#### Parameters

  - handler: A closure which is invoked when the cache clearing operation finishes. This `handler` will be called from the main queue.

### `backgroundCleanExpiredDiskCache()`

<dl>
<dt><code>!os(macOS) && !os(watchOS)</code></dt>
<dd>

Clears the expired images from disk storage when app is in background. This is an async operation.
In most cases, you should not call this method explicitly.
It will be called automatically when `UIApplicationDidEnterBackgroundNotification` received.

``` swift
@objc public func backgroundCleanExpiredDiskCache() 
```

</dd>
</dl>

### `imageCachedType(forKey:processorIdentifier:)`

Returns the cache type for a given `key` and `identifier` combination.
This method is used for checking whether an image is cached in current cache.
It also provides information on which kind of cache can it be found in the return value.

``` swift
open func imageCachedType(
        forKey key: String,
        processorIdentifier identifier: String = DefaultImageProcessor.default.identifier) -> CacheType
```

#### Parameters

  - key: The key used for caching the image.
  - identifier: Processor identifier which used for this image. Default is the `identifier` of `DefaultImageProcessor.default`.

#### Returns

A `CacheType` instance which indicates the cache status. `.none` means the image is not in cache or it is already expired.

### `isCached(forKey:processorIdentifier:)`

Returns whether the file exists in cache for a given `key` and `identifier` combination.

``` swift
public func isCached(
        forKey key: String,
        processorIdentifier identifier: String = DefaultImageProcessor.default.identifier) -> Bool
```

> 

#### Parameters

  - key: The key used for caching the image.
  - identifier: Processor identifier which used for this image. Default is the `identifier` of `DefaultImageProcessor.default`.

#### Returns

A `Bool` which indicates whether a cache could match the given `key` and `identifier` combination.

### `hash(forKey:processorIdentifier:)`

Gets the hash used as cache file name for the key.

``` swift
open func hash(
        forKey key: String,
        processorIdentifier identifier: String = DefaultImageProcessor.default.identifier) -> String
```

> 

#### Parameters

  - key: The key used for caching the image.
  - identifier: Processor identifier which used for this image. Default is the `identifier` of `DefaultImageProcessor.default`.

#### Returns

The hash which is used as the cache file name.

### `calculateDiskStorageSize(completion:)`

Calculates the size taken by the disk storage.
It is the total file size of all cached files in the `diskStorage` on disk in bytes.

``` swift
open func calculateDiskStorageSize(completion handler: @escaping ((Result<UInt, KingfisherError>) -> Void)) 
```

#### Parameters

  - handler: Called with the size calculating finishes. This closure is invoked from the main queue.

### `cachePath(forKey:processorIdentifier:)`

Gets the cache path for the key.
It is useful for projects with web view or anyone that needs access to the local file path.

``` swift
open func cachePath(
        forKey key: String,
        processorIdentifier identifier: String = DefaultImageProcessor.default.identifier) -> String
```

i.e. Replacing the `<img src='path_for_key'>` tag in your HTML.

> 

You could use `isCached(forKey:)` method to check whether the image is cached under that key in disk.

#### Parameters

  - key: The key used for caching the image.
  - identifier: Processor identifier which used for this image. Default is the `identifier` of `DefaultImageProcessor.default`.

#### Returns

The disk path of cached image under the given `key` and `identifier`.
