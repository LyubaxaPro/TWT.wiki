# BlendImageProcessor

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Processor for adding an blend mode to images. Only CG-based images are supported.

``` swift
public struct BlendImageProcessor: ImageProcessor 
```

</dd>
</dl>

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(blendMode:alpha:backgroundColor:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Creates a `BlendImageProcessor`.

``` swift
public init(blendMode: CGBlendMode, alpha: CGFloat = 1.0, backgroundColor: KFCrossPlatformColor? = nil) 
```

#### Parameters

  - blendMode: Blend Mode will be used to blend the input image.
  - alpha: Alpha will be used when blend image. From 0.0 to 1.0. 1.0 means solid image, 0.0 means transparent image (not visible at all). Default is 1.0.
  - backgroundColor: Background color to apply for the output image. Default is `nil`.

</dd>
</dl>

## Properties

### `identifier`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Identifier of the processor.

``` swift
public let identifier: String
```

> 

</dd>
</dl>

### `blendMode`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Blend Mode will be used to blend the input image.

``` swift
public let blendMode: CGBlendMode
```

</dd>
</dl>

### `alpha`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Alpha will be used when blend image.

``` swift
public let alpha: CGFloat
```

</dd>
</dl>

### `backgroundColor`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Background color of the output image. If `nil`, it will stay transparent.

``` swift
public let backgroundColor: KFCrossPlatformColor?
```

</dd>
</dl>

## Methods

### `process(item:options:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Processes the input `ImageProcessItem` with this processor.

``` swift
public func process(item: ImageProcessItem, options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage? 
```

> 

#### Parameters

  - item: Input item which will be processed by `self`.
  - options: Options when processing the item.

#### Returns

The processed image.

</dd>
</dl>
