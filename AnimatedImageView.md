# AnimatedImageView

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Represents a subclass of `UIImageView` for displaying animated image.
Different from showing animated image in a normal `UIImageView` (which load all frames at one time),
`AnimatedImageView` only tries to load several frames (defined by `framePreloadCount`) to reduce memory usage.
It provides a tradeoff between memory usage and CPU time. If you have a memory issue when using a normal image
view to load GIF data, you could give this class a try.

``` swift
open class AnimatedImageView: UIImageView 
```

Kingfisher supports setting GIF animated data to either `UIImageView` and `AnimatedImageView` out of box. So
it would be fairly easy to switch between them.

</dd>
</dl>

## Inheritance

[`AnimatorDelegate`](./AnimatorDelegate), `UIImageView`

## Properties

### `autoPlayAnimatedImage`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Whether automatically play the animation when the view become visible. Default is `true`.

``` swift
public var autoPlayAnimatedImage = true
```

</dd>
</dl>

### `framePreloadCount`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The count of the frames should be preloaded before shown.

``` swift
public var framePreloadCount = 10
```

</dd>
</dl>

### `needsPrescaling`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Specifies whether the GIF frames should be pre-scaled to the image view's size or not.
If the downloaded image is larger than the image view's size, it will help to reduce some memory use.
Default is `true`.

``` swift
public var needsPrescaling = true
```

</dd>
</dl>

### `backgroundDecode`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Decode the GIF frames in background thread before using. It will decode frames data and do a off-screen
rendering to extract pixel information in background. This can reduce the main thread CPU usage.

``` swift
public var backgroundDecode = true
```

</dd>
</dl>

### `runLoopMode`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The animation timer's run loop mode. Default is `RunLoop.Mode.common`.
Set this property to `RunLoop.Mode.default` will make the animation pause during UIScrollView scrolling.

``` swift
public var runLoopMode = KFRunLoopModeCommon 
```

</dd>
</dl>

### `repeatCount`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The repeat count. The animated image will keep animate until it the loop count reaches this value.
Setting this value to another one will reset current animation.

``` swift
public var repeatCount = RepeatCount.infinite 
```

Default is `.infinite`, which means the animation will last forever.

</dd>
</dl>

### `delegate`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Delegate of this `AnimatedImageView` object. See `AnimatedImageViewDelegate` protocol for more.

``` swift
public weak var delegate: AnimatedImageViewDelegate?
```

</dd>
</dl>

### `animator`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The `Animator` instance that holds the frames of a specific image in memory.

``` swift
public private(set) var animator: Animator?
```

</dd>
</dl>

### `image`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
override open var image: KFCrossPlatformImage? 
```

</dd>
</dl>

### `isHighlighted`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
open override var isHighlighted: Bool 
```

</dd>
</dl>

### `isAnimating`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
override open var isAnimating: Bool 
```

</dd>
</dl>

## Methods

### `startAnimating()`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Starts the animation.

``` swift
override open func startAnimating() 
```

</dd>
</dl>

### `stopAnimating()`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Stops the animation.

``` swift
override open func stopAnimating() 
```

</dd>
</dl>

### `display(_:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
override open func display(_ layer: CALayer) 
```

</dd>
</dl>

### `didMoveToWindow()`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
override open func didMoveToWindow() 
```

</dd>
</dl>

### `didMoveToSuperview()`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
override open func didMoveToSuperview() 
```

</dd>
</dl>
