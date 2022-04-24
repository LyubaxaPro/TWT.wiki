# ImageCreatingOptions

Represents a set of image creating options used in Kingfisher.

``` swift
public struct ImageCreatingOptions 
```

## Initializers

### `init(scale:duration:preloadAll:onlyFirstFrame:)`

Creates an `ImageCreatingOptions` object.

``` swift
public init(
        scale: CGFloat = 1.0,
        duration: TimeInterval = 0.0,
        preloadAll: Bool = false,
        onlyFirstFrame: Bool = false)
```

#### Parameters

  - scale: The target scale of image needs to be created. Default is `1.0`.
  - duration: The expected animation duration if an animated image being created. A value less or equal to `0.0` means the animated image duration will be determined by the frame data. Default is `0.0`.
  - preloadAll: For an animated image, whether or not all frames should be loaded before displaying. Default is `false`.
  - onlyFirstFrame: For an animated image, whether or not only the first image should be loaded as a static image. It is useful for preview purpose of an animated image. Default is `false`.

## Properties

### `scale`

The target scale of image needs to be created.

``` swift
public let scale: CGFloat
```

### `duration`

The expected animation duration if an animated image being created.

``` swift
public let duration: TimeInterval
```

### `preloadAll`

For an animated image, whether or not all frames should be loaded before displaying.

``` swift
public let preloadAll: Bool
```

### `onlyFirstFrame`

For an animated image, whether or not only the first image should be
loaded as a static image. It is useful for preview purpose of an animated image.

``` swift
public let onlyFirstFrame: Bool
```
