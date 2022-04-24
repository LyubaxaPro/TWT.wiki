# OverlayImageProcessor

Processor for adding an overlay to images. Only CG-based images are supported in macOS.

``` swift
public struct OverlayImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(overlay:fraction:)`

Creates an `OverlayImageProcessor`

``` swift
public init(overlay: KFCrossPlatformColor, fraction: CGFloat = 0.5) 
```

#### Parameters

  - overlay: Overlay color will be used to overlay the input image.
  - fraction: Fraction will be used when overlay the color to image. From 0.0 to 1.0. 0.0 means solid color, 1.0 means transparent overlay.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `overlay`

Overlay color will be used to overlay the input image.

``` swift
public let overlay: KFCrossPlatformColor
```

### `fraction`

Fraction will be used when overlay the color to image.

``` swift
public let fraction: CGFloat
```

## Methods

### `process(item:options:)`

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
