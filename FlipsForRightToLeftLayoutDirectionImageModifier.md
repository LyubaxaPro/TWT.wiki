# FlipsForRightToLeftLayoutDirectionImageModifier

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Modifier for setting the `flipsForRightToLeftLayoutDirection` property of images.

``` swift
public struct FlipsForRightToLeftLayoutDirectionImageModifier: ImageModifier 
```

</dd>
</dl>

## Inheritance

[`ImageModifier`](./ImageModifier)

## Initializers

### `init()`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Creates a `FlipsForRightToLeftLayoutDirectionImageModifier`.

``` swift
public init() 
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
