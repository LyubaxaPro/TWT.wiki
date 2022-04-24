# IndicatorType

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Represents the activity indicator type which should be added to
an image view when an image is being downloaded.

``` swift
public enum IndicatorType 
```

  - none: No indicator.

  - activity: Uses the system activity indicator.

  - image: Uses an image as indicator. GIF is supported.

  - custom: Uses a custom indicator. The type of associated value should conform to the `Indicator` protocol.

</dd>
</dl>

## Enumeration Cases

### `none`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

No indicator.

``` swift
case none
```

</dd>
</dl>

### `activity`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Uses the system activity indicator.

``` swift
case activity
```

</dd>
</dl>

### `image`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Uses an image as indicator. GIF is supported.

``` swift
case image(imageData: Data)
```

</dd>
</dl>

### `custom`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Uses a custom indicator. The type of associated value should conform to the `Indicator` protocol.

``` swift
case custom(indicator: Indicator)
```

</dd>
</dl>
