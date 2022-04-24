# AnimatedImageViewDelegate

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Protocol of `AnimatedImageView`.

``` swift
public protocol AnimatedImageViewDelegate: AnyObject 
```

</dd>
</dl>

## Inheritance

`AnyObject`

## Default Implementations

### `animatedImageView(_:didPlayAnimationLoops:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
public func animatedImageView(_ imageView: AnimatedImageView, didPlayAnimationLoops count: UInt) 
```

</dd>
</dl>

### `animatedImageViewDidFinishAnimating(_:)`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
public func animatedImageViewDidFinishAnimating(_ imageView: AnimatedImageView) 
```

</dd>
</dl>

## Requirements

### animatedImageView(\_:​didPlayAnimationLoops:​)

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Called after the animatedImageView has finished each animation loop.

``` swift
func animatedImageView(_ imageView: AnimatedImageView, didPlayAnimationLoops count: UInt)
```

#### Parameters

  - imageView: The `AnimatedImageView` that is being animated.
  - count: The looped count.

</dd>
</dl>

### animatedImageViewDidFinishAnimating(\_:​)

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Called after the `AnimatedImageView` has reached the max repeat count.

``` swift
func animatedImageViewDidFinishAnimating(_ imageView: AnimatedImageView)
```

#### Parameters

  - imageView: The `AnimatedImageView` that is being animated.

</dd>
</dl>
