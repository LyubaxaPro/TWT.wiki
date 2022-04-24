# ImageModifier

An `ImageModifier` can be used to change properties on an image between cache serialization and the actual use of
the image. The `modify(_:​)` method will be called after the image retrieved from its source and before it returned
to the caller. This modified image is expected to be only used for rendering purpose, any changes applied by the
`ImageModifier` will not be serialized or cached.

``` swift
public protocol ImageModifier 
```

## Requirements

### modify(\_:​)

Modify an input `Image`.

``` swift
func modify(_ image: KFCrossPlatformImage) -> KFCrossPlatformImage
```

> 

> 

#### Parameters

  - image: Image which will be modified by `self`

#### Returns

The modified image.
