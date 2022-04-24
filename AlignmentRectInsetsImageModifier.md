# AlignmentRectInsetsImageModifier

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Modifier for setting the `alignmentRectInsets` property of images.

``` swift
public struct AlignmentRectInsetsImageModifier: ImageModifier 
```

</dd>
</dl>

## Inheritance

[`ImageModifier`](./ImageModifier)

## Initializers

### `init(alignmentInsets:)`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

Creates an `AlignmentRectInsetsImageModifier`.

``` swift
public init(alignmentInsets: UIEdgeInsets) 
```

</dd>
</dl>

## Properties

### `alignmentInsets`

<dl>
<dt><code>os(iOS) || os(tvOS) || os(watchOS)</code></dt>
<dd>

The alignment insets to apply to the image

``` swift
public let alignmentInsets: UIEdgeInsets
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
