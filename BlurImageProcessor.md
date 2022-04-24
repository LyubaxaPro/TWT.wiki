# BlurImageProcessor

Processor for adding blur effect to images. `Accelerate.framework` is used underhood for
a better performance. A simulated Gaussian blur with specified blur radius will be applied.

``` swift
public struct BlurImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(blurRadius:)`

Creates a `BlurImageProcessor`

``` swift
public init(blurRadius: CGFloat) 
```

#### Parameters

  - blurRadius: Blur radius for the simulated Gaussian blur.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `blurRadius`

Blur radius for the simulated Gaussian blur.

``` swift
public let blurRadius: CGFloat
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
