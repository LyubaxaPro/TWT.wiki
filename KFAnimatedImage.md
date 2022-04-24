# KFAnimatedImage

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
@available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
public struct KFAnimatedImage: KFImageProtocol 
```

</dd>
</dl>

## Inheritance

[`KFImageProtocol`](./KFImageProtocol)

## Nested Type Aliases

### `Context`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine), canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public typealias Context = KFImage.Context
```

</dd>
</dl>

### `HoldingView`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public typealias HoldingView = KFAnimatedImageViewRepresenter
```

</dd>
</dl>

## Initializers

### `init(context:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public init(context: KFImage.Context<HoldingView>) 
```

</dd>
</dl>

## Properties

### `context`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

``` swift
public var context: Context<HoldingView>
```

</dd>
</dl>

## Methods

### `configure(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine) && canImport(UIKit) && !os(watchOS)</code></dt>
<dd>

Configures current rendering view with a `block`. This block will be applied when the under-hood
`AnimatedImageView` is created in `UIViewRepresentable.makeUIView(context:​)`

``` swift
public func configure(_ block: @escaping (HoldingView.RenderingView) -> Void) -> Self 
```

#### Parameters

  - block: The block applies to the animated image view.

#### Returns

A `KFAnimatedImage` view that being configured by the `block`.

</dd>
</dl>
