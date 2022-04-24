# AnimatedImageView.Animator

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

An animator which used to drive the data behind `AnimatedImageView`.

``` swift
public class Animator 
```

</dd>
</dl>

## Properties

### `maxFrameCount`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The maximum count of image frames that needs preload.

``` swift
public let maxFrameCount: Int
```

</dd>
</dl>

### `currentFrameImage`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The image of the current frame.

``` swift
public var currentFrameImage: UIImage? 
```

</dd>
</dl>

### `currentFrameDuration`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The duration of the current active frame duration.

``` swift
public var currentFrameDuration: TimeInterval 
```

</dd>
</dl>

### `currentFrameIndex`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

The index of the current animation frame.

``` swift
public internal(set) var currentFrameIndex = 0 
```

</dd>
</dl>

### `isLastFrame`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Whether the current frame is the last frame or not in the animation sequence.

``` swift
public var isLastFrame: Bool 
```

</dd>
</dl>

## Methods

### `frame(at:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Gets the image frame of a given index.

``` swift
public func frame(at index: Int) -> KFCrossPlatformImage? 
```

#### Parameters

  - index: The index of desired image.

#### Returns

The decoded image at the frame. `nil` if the index is out of bound or the image is not yet loaded.

</dd>
</dl>

### `duration(at:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
public func duration(at index: Int) -> TimeInterval 
```

</dd>
</dl>
