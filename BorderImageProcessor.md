# BorderImageProcessor

``` swift
public struct BorderImageProcessor: ImageProcessor 
```

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Initializers

### `init(border:)`

``` swift
public init(border: Border) 
```

## Properties

### `identifier`

``` swift
public var identifier: String 
```

### `border`

``` swift
public let border: Border
```

## Methods

### `process(item:options:)`

``` swift
public func process(item: ImageProcessItem, options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage? 
```
