# KFImageProtocol

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
@available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
public protocol KFImageProtocol: View, KFOptionSetter 
```

</dd>
</dl>

## Inheritance

[`KFOptionSetter`](./KFOptionSetter), `View`

## Default Implementations

### `source(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a `KFImage` for a given `Source`.

``` swift
public static func source(
        _ source: Source?
    ) -> Self
```

#### Parameters

  - source: The `Source` object defines data information from network or a data provider.

#### Returns

A `KFImage` for future configuration or embedding to a `SwiftUI.View`.

</dd>
</dl>

### `resource(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a `KFImage` for a given `Resource`.

``` swift
public static func resource(
        _ resource: Resource?
    ) -> Self
```

#### Parameters

  - source: The `Resource` object defines data information like key or URL.

#### Returns

A `KFImage` for future configuration or embedding to a `SwiftUI.View`.

</dd>
</dl>

### `url(_:cacheKey:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a `KFImage` for a given `URL`.

``` swift
public static func url(
        _ url: URL?, cacheKey: String? = nil
    ) -> Self
```

#### Parameters

  - url: The URL where the image should be downloaded.
  - cacheKey: The key used to store the downloaded image in cache. If `nil`, the `absoluteString` of `url` is used as the cache key.

#### Returns

A `KFImage` for future configuration or embedding to a `SwiftUI.View`.

</dd>
</dl>

### `dataProvider(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a `KFImage` for a given `ImageDataProvider`.

``` swift
public static func dataProvider(
        _ provider: ImageDataProvider?
    ) -> Self
```

#### Parameters

  - provider: The `ImageDataProvider` object contains information about the data.

#### Returns

A `KFImage` for future configuration or embedding to a `SwiftUI.View`.

</dd>
</dl>

### `data(_:cacheKey:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a builder for some given raw data and a cache key.

``` swift
public static func data(
        _ data: Data?, cacheKey: String
    ) -> Self
```

#### Parameters

  - data: The data object from which the image should be created.
  - cacheKey: The key used to store the downloaded image in cache.

#### Returns

A `KFImage` for future configuration or embedding to a `SwiftUI.View`.

</dd>
</dl>

### `placeholder(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Sets a placeholder `View` which shows when loading the image, with a progress parameter as input.

``` swift
public func placeholder<P: View>(@ViewBuilder _ content: @escaping (Progress) -> P) -> Self 
```

#### Parameters

  - content: A view that describes the placeholder.

#### Returns

A `KFImage` view that contains `content` as its placeholder.

</dd>
</dl>

### `placeholder(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Sets a placeholder `View` which shows when loading the image.

``` swift
public func placeholder<P: View>(@ViewBuilder _ content: @escaping () -> P) -> Self 
```

#### Parameters

  - content: A view that describes the placeholder.

#### Returns

A `KFImage` view that contains `content` as its placeholder.

</dd>
</dl>

### `cancelOnDisappear(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Sets cancelling the download task bound to `self` when the view disappearing.

``` swift
public func cancelOnDisappear(_ flag: Bool) -> Self 
```

#### Parameters

  - flag: Whether cancel the task or not.

#### Returns

A `KFImage` view that cancels downloading task when disappears.

</dd>
</dl>

### `fade(duration:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Sets a fade transition for the image task.

``` swift
public func fade(duration: TimeInterval) -> Self 
```

Kingfisher will use the fade transition to animate the image in if it is downloaded from web.
The transition will not happen when the
image is retrieved from either memory or disk cache by default. If you need to do the transition even when
the image being retrieved from cache, also call `forceRefresh()` on the returned `KFImage`.

#### Parameters

  - duration: The duration of the fade transition.

#### Returns

A `KFImage` with changes applied.

</dd>
</dl>

### `body`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var body: some View 
```

</dd>
</dl>

### `init(source:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a Kingfisher compatible image view to load image from the given `Source`.

``` swift
public init(source: Source?) 
```

#### Parameters

  - source: The image `Source` defining where to load the target image.

</dd>
</dl>

### `init(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Creates a Kingfisher compatible image view to load image from the given `URL`.

``` swift
public init(_ url: URL?) 
```

#### Parameters

  - source: The image `Source` defining where to load the target image.

</dd>
</dl>

### `configure(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Configures current image with a `block`. This block will be lazily applied when creating the final `Image`.

``` swift
public func configure(_ block: @escaping (HoldingView) -> HoldingView) -> Self 
```

#### Parameters

  - block: The block applies to loaded image.

#### Returns

A `KFImage` view that configures internal `Image` with `block`.

</dd>
</dl>

### `options`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var options: KingfisherParsedOptionsInfo 
```

</dd>
</dl>

### `onFailureDelegate`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var onFailureDelegate: Delegate<KingfisherError, Void> 
```

</dd>
</dl>

### `onSuccessDelegate`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var onSuccessDelegate: Delegate<RetrieveImageResult, Void> 
```

</dd>
</dl>

### `onProgressDelegate`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var onProgressDelegate: Delegate<(Int64, Int64), Void> 
```

</dd>
</dl>

### `delegateObserver`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var delegateObserver: AnyObject 
```

</dd>
</dl>

## Requirements

### HoldingView

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
associatedtype HoldingView: KFImageHoldingView
```

</dd>
</dl>

### context

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
var context: KFImage.Context<HoldingView> 
```

</dd>
</dl>

### init(context:​)

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
init(context: KFImage.Context<HoldingView>)
```

</dd>
</dl>
