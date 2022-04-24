# KFAnimatedImageViewRepresenter

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

A wrapped `UIViewRepresentable` of `AnimatedImageView`

``` swift
@available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
public struct KFAnimatedImageViewRepresenter: UIViewRepresentable, KFImageHoldingView 
```

</dd>
</dl>

## Inheritance

[`KFImageHoldingView`](./KFImageHoldingView), `UIViewRepresentable`

## Nested Type Aliases

### `RenderingView`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public typealias RenderingView = AnimatedImageView
```

</dd>
</dl>

## Methods

### `created(from:context:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public static func created(from image: KFCrossPlatformImage?, context: KFImage.Context<Self>) -> KFAnimatedImageViewRepresenter 
```

</dd>
</dl>

### `makeUIView(context:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public func makeUIView(context: Context) -> AnimatedImageView 
```

</dd>
</dl>

### `updateUIView(_:context:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public func updateUIView(_ uiView: AnimatedImageView, context: Context) 
```

</dd>
</dl>
