# CIImageProcessor

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Represents a processor based on a `CIImage` `Filter`.
It requires a filter to create an `ImageProcessor`.

``` swift
public protocol CIImageProcessor: ImageProcessor 
```

</dd>
</dl>

## Inheritance

[`ImageProcessor`](./ImageProcessor)

## Default Implementations

### `process(item:options:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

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

</dd>
</dl>

## Requirements

### filter

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

``` swift
var filter: Filter 
```

</dd>
</dl>
