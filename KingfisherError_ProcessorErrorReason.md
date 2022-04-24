# KingfisherError.ProcessorErrorReason

Represents the error reason during image processing phase.

``` swift
public enum ProcessorErrorReason 
```

  - processingFailed: Image processing fails. There is no valid output image from the processor. Code 4001.

## Enumeration Cases

### `processingFailed`

Image processing fails. There is no valid output image from the processor. Code 4001.

``` swift
case processingFailed(processor: ImageProcessor, item: ImageProcessItem)
```

  - processor: The `ImageProcessor` used to process the image or its data in `item`.

  - item: The image or its data content.
