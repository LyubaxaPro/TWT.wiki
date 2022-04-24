# Indicator

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

An indicator type which can be used to show the download task is in progress.

``` swift
public protocol Indicator 
```

</dd>
</dl>

## Default Implementations

### `centerOffset`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Default implementation of `centerOffset` of `Indicator`. The default value is `.zero`, means that there is
no offset for the indicator view.

``` swift
public var centerOffset: CGPoint 
```

</dd>
</dl>

### `sizeStrategy(in:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Default implementation of `centerOffset` of `Indicator`. The default value is `.full`, means that the indicator
will pin to the same height and width as the image view.

``` swift
public func sizeStrategy(in imageView: KFCrossPlatformImageView) -> IndicatorSizeStrategy 
```

</dd>
</dl>

## Requirements

### startAnimatingView()

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Called when the indicator should start animating.

``` swift
func startAnimatingView()
```

</dd>
</dl>

### stopAnimatingView()

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Called when the indicator should stop animating.

``` swift
func stopAnimatingView()
```

</dd>
</dl>

### centerOffset

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Center offset of the indicator. Kingfisher will use this value to determine the position of
indicator in the super view.

``` swift
var centerOffset: CGPoint 
```

</dd>
</dl>

### view

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The indicator view which would be added to the super view.

``` swift
var view: IndicatorView 
```

</dd>
</dl>

### sizeStrategy(in:​)

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The size strategy used when adding the indicator to image view.

``` swift
func sizeStrategy(in imageView: KFCrossPlatformImageView) -> IndicatorSizeStrategy
```

#### Parameters

  - imageView: The super view of indicator.

</dd>
</dl>
