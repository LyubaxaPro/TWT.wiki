# ColorControlsProcessor

Processor for applying some color control to images. Only CG-based images are supported.
watchOS is not supported.

``` swift
public struct ColorControlsProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(brightness:contrast:saturation:inputEV:)`

Creates a `ColorControlsProcessor`

``` swift
public init(brightness: CGFloat, contrast: CGFloat, saturation: CGFloat, inputEV: CGFloat) 
```

#### Parameters

  - brightness: Brightness changing to image.
  - contrast: Contrast changing to image.
  - saturation: Saturation changing to image.
  - inputEV: InputEV changing to image.

## Properties

### `identifier`

Identifier of the processor.

``` swift
public let identifier: String
```

> 

### `brightness`

Brightness changing to image.

``` swift
public let brightness: CGFloat
```

### `contrast`

Contrast changing to image.

``` swift
public let contrast: CGFloat
```

### `saturation`

Saturation changing to image.

``` swift
public let saturation: CGFloat
```

### `inputEV`

InputEV changing to image.

``` swift
public let inputEV: CGFloat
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
