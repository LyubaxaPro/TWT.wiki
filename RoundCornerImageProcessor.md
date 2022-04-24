# RoundCornerImageProcessor

Processor for making round corner images. Only CG-based images are supported in macOS,
if a non-CG image passed in, the processor will do nothing.

``` swift
public struct RoundCornerImageProcessor: ImageProcessor 
```

> 

You could use `FormatIndicatedCacheSerializer.png` to force Kingfisher to serialize the image to PNG format in this
case.

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(cornerRadius:targetSize:roundingCorners:backgroundColor:)`

Creates a `RoundCornerImageProcessor`.

``` swift
public init(
        cornerRadius: CGFloat,
        targetSize: CGSize? = nil,
        roundingCorners corners: RectCorner = .all,
        backgroundColor: KFCrossPlatformColor? = nil
    )
```

> 

This initializer accepts a concrete point value for `cornerRadius`. If you do not know the image size, but still
want to apply a full round-corner (making the final image a round one), or specify the corner radius as a
fraction of one dimension of the target image, use the `Radius` version instead.

#### Parameters

  - cornerRadius: Corner radius in point will be applied in processing.
  - targetSize: Target size of output image should be. If `nil`, the image will keep its original size after processing. Default is `nil`.
  - corners: The target corners which will be applied rounding. Default is `.all`.
  - backgroundColor: Background color to apply for the output image. Default is `nil`.

### `init(radius:targetSize:roundingCorners:backgroundColor:)`

Creates a `RoundCornerImageProcessor`.

``` swift
public init(
        radius: Radius,
        targetSize: CGSize? = nil,
        roundingCorners corners: RectCorner = .all,
        backgroundColor: KFCrossPlatformColor? = nil
    )
```

#### Parameters

  - radius: The radius will be applied in processing.
  - targetSize: Target size of output image should be. If `nil`, the image will keep its original size after processing. Default is `nil`.
  - corners: The target corners which will be applied rounding. Default is `.all`.
  - backgroundColor: Background color to apply for the output image. Default is `nil`.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `radius`

The radius will be applied in processing. Specify a certain point value with `.point`, or a fraction of the
target image with `.widthFraction`. or `.heightFraction`. For example, given a square image with width and
height equals,  `.widthFraction(0.5)` means use half of the length of size and makes the final image a round one.

``` swift
public let radius: Radius
```

### `roundingCorners`

The target corners which will be applied rounding.

``` swift
public let roundingCorners: RectCorner
```

### `targetSize`

Target size of output image should be. If `nil`, the image will keep its original size after processing.

``` swift
public let targetSize: CGSize?
```

### `backgroundColor`

Background color of the output image. If `nil`, it will use a transparent background.

``` swift
public let backgroundColor: KFCrossPlatformColor?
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
