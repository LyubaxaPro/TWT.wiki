# ResizingImageProcessor

Processor for resizing images.
If you need to resize a data represented image to a smaller size, use `DownsamplingImageProcessor`
instead, which is more efficient and uses less memory.

``` swift
public struct ResizingImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(referenceSize:mode:)`

Creates a `ResizingImageProcessor`.

``` swift
public init(referenceSize: CGSize, mode: ContentMode = .none) 
```

> 

#### Parameters

  - referenceSize: The reference size for resizing operation in point.
  - mode: Target content mode of output image should be.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `referenceSize`

The reference size for resizing operation in point.

``` swift
public let referenceSize: CGSize
```

### `targetContentMode`

Target content mode of output image should be.
Default is `.none`.

``` swift
public let targetContentMode: ContentMode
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
