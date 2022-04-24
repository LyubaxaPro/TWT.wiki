# ImageProcessor

An `ImageProcessor` would be used to convert some downloaded data to an image.

``` swift
public protocol ImageProcessor 
```

## Default Implementations

### `append(another:)`

Appends an `ImageProcessor` to another. The identifier of the new `ImageProcessor`
will be "(self.identifier)|\>(another.identifier)".

``` swift
public func append(another: ImageProcessor) -> ImageProcessor 
```

#### Parameters

  - another: An `ImageProcessor` you want to append to `self`.

#### Returns

The new `ImageProcessor` will process the image in the order of the two processors concatenated.

## Requirements

### identifier

Identifier of the processor. It will be used to identify the processor when
caching and retrieving an image. You might want to make sure that processors with
same properties/functionality have the same identifiers, so correct processed images
could be retrieved with proper key.

``` swift
var identifier: String 
```

> 

### process(item:​options:​)

Processes the input `ImageProcessItem` with this processor.

``` swift
func process(item: ImageProcessItem, options: KingfisherParsedOptionsInfo) -> KFCrossPlatformImage?
```

> 

> 

#### Parameters

  - item: Input item which will be processed by `self`.
  - options: The parsed options when processing the item.

#### Returns

The processed image.
