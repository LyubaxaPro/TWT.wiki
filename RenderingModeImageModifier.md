# RenderingModeImageModifier

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Modifier for setting the rendering mode of images.

``` swift
public struct RenderingModeImageModifier: ImageModifier 
```

</dd>
</dl>

## Inheritance

[`ImageModifier`](./ImageModifier)

## Initializers

### `init(renderingMode:)`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Creates a `RenderingModeImageModifier`.

``` swift
public init(renderingMode: UIImage.RenderingMode = .automatic) 
```

#### Parameters

  - renderingMode: The rendering mode to apply to the image. Default is `.automatic`.

</dd>
</dl>

## Properties

### `renderingMode`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

The rendering mode to apply to the image.

``` swift
public let renderingMode: UIImage.RenderingMode
```

</dd>
</dl>

## Methods

### `modify(_:)`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Modify an input `Image`. See `ImageModifier` protocol for more.

``` swift
public func modify(_ image: KFCrossPlatformImage) -> KFCrossPlatformImage 
```

</dd>
</dl>
