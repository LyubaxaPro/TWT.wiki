# BlackWhiteProcessor

Processor for applying black and white effect to images. Only CG-based images are supported.
watchOS is not supported.

``` swift
public struct BlackWhiteProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init()`

Creates a `BlackWhiteProcessor`

``` swift
public init() 
```

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier = "com.onevcat.Kingfisher.BlackWhiteProcessor"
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
