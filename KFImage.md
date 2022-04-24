# KFImage

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
@available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
public struct KFImage: KFImageProtocol 
```

</dd>
</dl>

## Inheritance

[`KFImageProtocol`](./KFImageProtocol)

## Initializers

### `init(context:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public init(context: Context<Image>) 
```

</dd>
</dl>

## Properties

### `context`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public var context: Context<Image>
```

</dd>
</dl>

## Methods

### `resizable(capInsets:resizingMode:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public func resizable(
        capInsets: EdgeInsets = EdgeInsets(),
        resizingMode: Image.ResizingMode = .stretch) -> KFImage
```

</dd>
</dl>

### `renderingMode(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public func renderingMode(_ renderingMode: Image.TemplateRenderingMode?) -> KFImage 
```

</dd>
</dl>

### `interpolation(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public func interpolation(_ interpolation: Image.Interpolation) -> KFImage 
```

</dd>
</dl>

### `antialiased(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
public func antialiased(_ isAntialiased: Bool) -> KFImage 
```

</dd>
</dl>

### `loadImmediately(_:)`

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

Starts the loading process of `self` immediately.

``` swift
@available(*, deprecated, message: "This is not necessary anymore since `@StateObject` is used. It does nothing now and please just remove it.")
    public func loadImmediately(_ start: Bool = true) -> KFImage 
```

By default, a `KFImage` will not load its source until the `onAppear` is called. This is a lazily loading
behavior and provides better performance. However, when you refresh the view, the lazy loading also causes a
flickering since the loading does not happen immediately. Call this method if you want to start the load at once
could help avoiding the flickering, with some performance trade-off.

  - Deprecated: This is not necessary anymore since `@StateObject` is used for holding the image data.
    It does nothing now and please just remove it.

#### Returns

The `Self` value with changes applied.

</dd>
</dl>
