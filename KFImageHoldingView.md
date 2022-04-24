# KFImageHoldingView

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
@available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
public protocol KFImageHoldingView: View 
```

</dd>
</dl>

## Inheritance

`View`

## Requirements

### RenderingView

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
associatedtype RenderingView
```

</dd>
</dl>

### created(from:​context:​)

<dl>
<dt><code>canImport(SwiftUI) && canImport(Combine)</code></dt>
<dd>

``` swift
static func created(from image: KFCrossPlatformImage?, context: KFImage.Context<Self>) -> Self
```

</dd>
</dl>
