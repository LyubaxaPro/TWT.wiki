# TintImageProcessor

Processor for tint images with color. Only CG-based images are supported.

``` swift
public struct TintImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(tint:)`

Creates a `TintImageProcessor`

``` swift
public init(tint: KFCrossPlatformColor) 
```

#### Parameters

  - tint: Tint color will be used to tint the input image.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `tint`

Tint color will be used to tint the input image.

``` swift
public let tint: KFCrossPlatformColor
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
