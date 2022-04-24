# DownsamplingImageProcessor

Processor for downsampling an image. Compared to `ResizingImageProcessor`, this processor
does not render the images to resize. Instead, it downsamples the input data directly to an
image. It is a more efficient than `ResizingImageProcessor`. Prefer to use `DownsamplingImageProcessor` as possible
as you can than the `ResizingImageProcessor`.

``` swift
public struct DownsamplingImageProcessor: ImageProcessor 
```

Only CG-based images are supported. Animated images (like GIF) is not supported.

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(size:)`

Creates a `DownsamplingImageProcessor`.

``` swift
public init(size: CGSize) 
```

#### Parameters

  - size: The target size of the downsample operation.

## Properties

### `size`

Target size of output image should be. It should be smaller than the size of
input image. If it is larger, the result image will be the same size of input
data without downsampling.

``` swift
public let size: CGSize
```

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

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
