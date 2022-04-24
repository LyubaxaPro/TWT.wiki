# ImageProcessItem

Represents an item which could be processed by an `ImageProcessor`.

``` swift
public enum ImageProcessItem 
```

  - image: Input image. The processor should provide a way to apply
    processing on this `image` and return the result image.

  - data:  Input data. The processor should provide a way to apply
    processing on this `data` and return the result image.

## Enumeration Cases

### `image`

Input image. The processor should provide a way to apply
processing on this `image` and return the result image.

``` swift
case image(KFCrossPlatformImage)
```

### `data`

Input data. The processor should provide a way to apply
processing on this `data` and return the result image.

``` swift
case data(Data)
```
