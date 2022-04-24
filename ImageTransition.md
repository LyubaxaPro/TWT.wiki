# ImageTransition

<dl>
<dt><code>!((os(iOS) || os(tvOS)))</code></dt>
<dd>

``` swift
public enum ImageTransition 
```

</dd>
</dl>

## Enumeration Cases

### `none`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

No animation transition.

``` swift
case none
```

</dd>
</dl>

### `fade`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Fade in the loaded image in a given duration.

``` swift
case fade(TimeInterval)
```

</dd>
</dl>

### `flipFromLeft`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Flip from left transition.

``` swift
case flipFromLeft(TimeInterval)
```

</dd>
</dl>

### `flipFromRight`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Flip from right transition.

``` swift
case flipFromRight(TimeInterval)
```

</dd>
</dl>

### `flipFromTop`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Flip from top transition.

``` swift
case flipFromTop(TimeInterval)
```

</dd>
</dl>

### `flipFromBottom`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Flip from bottom transition.

``` swift
case flipFromBottom(TimeInterval)
```

</dd>
</dl>

### `custom`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Custom transition defined by a general animation block.

``` swift
case custom(duration: TimeInterval,
                 options: UIView.AnimationOptions,
              animations: ((UIImageView, UIImage) -> Void)?,
              completion: ((Bool) -> Void)?)
```

  - duration: The time duration of this custom transition.

  - options: `UIView.AnimationOptions` should be used in the transition.

  - animations: The animation block will be applied when setting image.

  - completion: A block called when the transition animation finishes.

</dd>
</dl>

### `none`

<dl>
<dt><code>!((os(iOS) || os(tvOS)))</code></dt>
<dd>

``` swift
case none
```

</dd>
</dl>

### `fade`

<dl>
<dt><code>!((os(iOS) || os(tvOS)))</code></dt>
<dd>

This is a placeholder on macOS now. It is for SwiftUI (KFImage) to identify the fade option only.

``` swift
case fade(TimeInterval)
```

</dd>
</dl>
