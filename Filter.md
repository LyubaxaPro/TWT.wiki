# Filter

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

A wrapper struct for a `Transformer` of CIImage filters. A `Filter`
value could be used to create a `CIImage` processor.

``` swift
public struct Filter 
```

</dd>
</dl>

## Nested Type Aliases

### `ColorElement`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Represents color control elements. It is a tuple of
`(brightness, contrast, saturation, inputEV)`

``` swift
public typealias ColorElement = (CGFloat, CGFloat, CGFloat, CGFloat)
```

</dd>
</dl>

## Initializers

### `init(transform:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

``` swift
public init(transform: @escaping Transformer) 
```

</dd>
</dl>

## Properties

### `tint`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Tint filter which will apply a tint color to images.

``` swift
public static var tint: (KFCrossPlatformColor) -> Filter 
```

</dd>
</dl>

### `colorControl`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Color control filter which will apply color control change to images.

``` swift
public static var colorControl: (ColorElement) -> Filter 
```

</dd>
</dl>
