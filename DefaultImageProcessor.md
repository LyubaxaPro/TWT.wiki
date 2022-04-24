# DefaultImageProcessor

The default processor. It converts the input data to a valid image.
Images of .PNG, .JPEG and .GIF format are supported.
If an image item is given as `.image` case, `DefaultImageProcessor` will
do nothing on it and return the associated image.

``` swift
public struct DefaultImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init()`

Creates a `DefaultImageProcessor`. Use `DefaultImageProcessor.default` to get an instance,
if you do not have a good reason to create your own `DefaultImageProcessor`.

``` swift
public init() 
```

## Properties

### `` `default` ``

A default `DefaultImageProcessor` could be used across.

``` swift
public static let `default` 
```

### `identifier`

Identifier of the processor.

``` swift
public let identifier = ""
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
