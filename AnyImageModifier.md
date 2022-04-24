# AnyImageModifier

A wrapper for creating an `ImageModifier` easier.
This type conforms to `ImageModifier` and wraps an image modify block.
If the `block` throws an error, the original image will be used.

``` swift
public struct AnyImageModifier: ImageModifier 
```

## Inheritance

[`ImageModifier`](./ImageModifier)

## Initializers

### `init(modify:)`

Creates an `AnyImageModifier` with a given `modify` block.

``` swift
public init(modify: @escaping (KFCrossPlatformImage) throws -> KFCrossPlatformImage) 
```

## Methods

### `modify(_:)`

Modify an input `Image`. See `ImageModifier` protocol for more.

``` swift
public func modify(_ image: KFCrossPlatformImage) -> KFCrossPlatformImage 
```
