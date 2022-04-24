# CroppingImageProcessor

Processor for cropping an image. Only CG-based images are supported.
watchOS is not supported.

``` swift
public struct CroppingImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(size:anchor:)`

Creates a `CroppingImageProcessor`.

``` swift
public init(size: CGSize, anchor: CGPoint = CGPoint(x: 0.5, y: 0.5)) 
```

> 

#### Parameters

  - size: Target size of output image should be.
  - anchor: The anchor point from which the size should be calculated. Default is `CGPoint(x: 0.5, y: 0.5)`, which means the center of input image.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `size`

Target size of output image should be.

``` swift
public let size: CGSize
```

### `anchor`

Anchor point from which the output size should be calculate.
The anchor point is consisted by two values between 0.0 and 1.0.
It indicates a related point in current image.
See `CroppingImageProcessor.init(size:​anchor:​)` for more.

``` swift
public let anchor: CGPoint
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
