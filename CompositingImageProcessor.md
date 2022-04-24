# CompositingImageProcessor

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Processor for adding an compositing operation to images. Only CG-based images are supported in macOS.

``` swift
public struct CompositingImageProcessor: ImageProcessor 
```

</dd>
</dl>

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(compositingOperation:alpha:backgroundColor:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Creates a `CompositingImageProcessor`

``` swift
public init(compositingOperation: NSCompositingOperation,
                alpha: CGFloat = 1.0,
                backgroundColor: KFCrossPlatformColor? = nil)
```

#### Parameters

  - compositingOperation: Compositing operation will be used to the input image.
  - alpha: Alpha will be used when compositing image. From 0.0 to 1.0. 1.0 means solid image, 0.0 means transparent image. Default is 1.0.
  - backgroundColor: Background color to apply for the output image. Default is `nil`.

</dd>
</dl>

## Properties

### `identifier`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Identifier of the processor.

``` swift
public let identifier: String
```

> 

</dd>
</dl>

### `compositingOperation`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Compositing operation will be used to the input image.

``` swift
public let compositingOperation: NSCompositingOperation
```

</dd>
</dl>

### `alpha`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Alpha will be used when compositing image.

``` swift
public let alpha: CGFloat
```

</dd>
</dl>

### `backgroundColor`

<dl>
<dt><code>os(macOS)</code></dt>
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
<dt><code>os(macOS)</code></dt>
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
