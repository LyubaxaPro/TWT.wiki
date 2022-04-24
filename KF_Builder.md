# KF.Builder

A builder class to configure an image retrieving task and set it to a holder view or component.

``` swift
public class Builder 
```

## Inheritance

[`KFOptionSetter`](./KFOptionSetter)

## Properties

### `options`

``` swift
public var options 
```

### `onFailureDelegate`

``` swift
public let onFailureDelegate 
```

### `onSuccessDelegate`

``` swift
public let onSuccessDelegate 
```

### `onProgressDelegate`

``` swift
public let onProgressDelegate 
```

### `delegateObserver`

``` swift
public var delegateObserver: AnyObject 
```

## Methods

### `set(to:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Builds the image task request and sets it to an image view.

``` swift
@discardableResult
    public func set(to imageView: KFCrossPlatformImageView) -> DownloadTask? 
```

#### Parameters

  - imageView: The image view which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:attributedView:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Builds the image task request and sets it to an `NSTextAttachment` object.

``` swift
@discardableResult
    public func set(to attachment: NSTextAttachment, attributedView: @autoclosure @escaping () -> KFCrossPlatformView) -> DownloadTask? 
```

#### Parameters

  - attachment: The text attachment object which loads the task and should be set with the image.
  - attributedView: The owner of the attributed string which this `NSTextAttachment` is added.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:for:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Builds the image task request and sets it to a button.

``` swift
@discardableResult
    public func set(to button: UIButton, for state: UIControl.State) -> DownloadTask? 
```

#### Parameters

  - button: The button which loads the task and should be set with the image.
  - state: The button state to which the image should be set.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `setBackground(to:for:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Builds the image task request and sets it to the background image for a button.

``` swift
@discardableResult
    public func setBackground(to button: UIButton, for state: UIControl.State) -> DownloadTask? 
```

#### Parameters

  - button: The button which loads the task and should be set with the image.
  - state: The button state to which the image should be set.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:)`

<dl>
<dt><code>!os(watchOS), canImport(CarPlay) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Builds the image task request and sets it to the image for a list item.

``` swift
@available(iOS 14.0, *)
    @discardableResult
    public func set(to listItem: CPListItem) -> DownloadTask? 
```

#### Parameters

  - listItem: The list item which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:)`

<dl>
<dt><code>!os(watchOS), canImport(AppKit) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Builds the image task request and sets it to a button.

``` swift
@discardableResult
    public func set(to button: NSButton) -> DownloadTask? 
```

#### Parameters

  - button: The button which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `setAlternative(to:)`

<dl>
<dt><code>!os(watchOS), canImport(AppKit) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Builds the image task request and sets it to the alternative image for a button.

``` swift
@discardableResult
    public func setAlternative(to button: NSButton) -> DownloadTask? 
```

#### Parameters

  - button: The button which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:)`

<dl>
<dt><code>canImport(WatchKit)</code></dt>
<dd>

Builds the image task request and sets it to a `WKInterfaceImage` object.

``` swift
@discardableResult
    public func set(to interfaceImage: WKInterfaceImage) -> DownloadTask? 
```

#### Parameters

  - interfaceImage: The watch interface image which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `set(to:)`

<dl>
<dt><code>canImport(TVUIKit)</code></dt>
<dd>

Builds the image task request and sets it to a TV monogram view.

``` swift
@available(tvOS 12.0, *)
    @discardableResult
    public func set(to monogramView: TVMonogramView) -> DownloadTask? 
```

#### Parameters

  - monogramView: The monogram view which loads the task and should be set with the image.

#### Returns

A task represents the image downloading, if initialized. This value is `nil` if the image is being loaded from cache.

</dd>
</dl>

### `placeholder(_:)`

<dl>
<dt><code>!os(watchOS), os(iOS) || os(tvOS)</code></dt>
<dd>

Sets a placeholder which is used while retrieving the image.

``` swift
public func placeholder(_ placeholder: Placeholder?) -> Self 
```

#### Parameters

  - placeholder: A placeholder to show while retrieving the image from its source.

#### Returns

A `KF.Builder` with changes applied.

</dd>
</dl>

### `placeholder(_:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Sets a placeholder image which is used while retrieving the image.

``` swift
public func placeholder(_ image: KFCrossPlatformImage?) -> Self 
```

#### Parameters

  - placeholder: An image to show while retrieving the image from its source.

#### Returns

A `KF.Builder` with changes applied.

</dd>
</dl>

### `transition(_:)`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Sets the transition for the image task.

``` swift
public func transition(_ transition: ImageTransition) -> Self 
```

Kingfisher will use the `transition` to animate the image in if it is downloaded from web.
The transition will not happen when the
image is retrieved from either memory or disk cache by default. If you need to do the transition even when
the image being retrieved from cache, also call `forceRefresh()` on the returned `KF.Builder`.

#### Parameters

  - transition: The desired transition effect when setting the image to image view.

#### Returns

A `KF.Builder` with changes applied.

</dd>
</dl>

### `fade(duration:)`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Sets a fade transition for the image task.

``` swift
public func fade(duration: TimeInterval) -> Self 
```

Kingfisher will use the fade transition to animate the image in if it is downloaded from web.
The transition will not happen when the
image is retrieved from either memory or disk cache by default. If you need to do the transition even when
the image being retrieved from cache, also call `forceRefresh()` on the returned `KF.Builder`.

#### Parameters

  - duration: The duration of the fade transition.

#### Returns

A `KF.Builder` with changes applied.

</dd>
</dl>

### `keepCurrentImageWhileLoading(_:)`

Sets whether keeping the existing image of image view while setting another image to it.

``` swift
public func keepCurrentImageWhileLoading(_ enabled: Bool = true) -> Self 
```

By setting this option, the placeholder image parameter of image view extension method
will be ignored and the current image will be kept while loading or downloading the new image.

#### Parameters

  - enabled: Whether the existing image should be kept.

#### Returns

A `KF.Builder` with changes applied.

### `onlyLoadFirstFrame(_:)`

Sets whether only the first frame from an animated image file should be loaded as a single image.

``` swift
public func onlyLoadFirstFrame(_ enabled: Bool = true) -> Self 
```

Loading an animated images may take too much memory. It will be useful when you want to display a
static preview of the first frame from an animated image.

This option will be ignored if the target image is not animated image data.

#### Parameters

  - enabled: Whether the only the first frame should be loaded.

#### Returns

A `KF.Builder` with changes applied.

### `progressiveJPEG(_:)`

Enables progressive image loading with a specified `ImageProgressive` setting to process the
progressive JPEG data and display it in a progressive way.

``` swift
public func progressiveJPEG(_ progressive: ImageProgressive? = .default) -> Self 
```

#### Parameters

  - progressive: The progressive settings which is used while loading.

#### Returns

A `KF.Builder` with changes applied.

### `loadImmediately(_:)`

Starts the loading process of `self` immediately.

``` swift
@available(*, deprecated, message: "This is not necessary anymore since `@StateObject` is used. It does nothing now and please just remove it.")
    public func loadImmediately(_ start: Bool = true) -> Self 
```

By default, a `KFImage` will not load its source until the `onAppear` is called. This is a lazily loading
behavior and provides better performance. However, when you refresh the view, the lazy loading also causes a
flickering since the loading does not happen immediately. Call this method if you want to start the load at once
could help avoiding the flickering, with some performance trade-off.

  - Deprecated: This is not necessary anymore since `@StateObject` is used for holding the image data.
    It does nothing now and please just remove it.

#### Returns

The `Self` value with changes applied.
