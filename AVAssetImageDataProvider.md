# AVAssetImageDataProvider

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

A data provider to provide thumbnail data from a given AVKit asset.

``` swift
public struct AVAssetImageDataProvider: ImageDataProvider 
```

</dd>
</dl>

## Inheritance

[`ImageDataProvider`](./ImageDataProvider)

## Initializers

### `init(assetImageGenerator:time:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Creates an asset image data provider.

``` swift
public init(assetImageGenerator: AVAssetImageGenerator, time: CMTime) 
```

#### Parameters

  - assetImageGenerator: The asset image generator controls data providing behaviors.
  - time: At which time in the asset the image should be generated.

</dd>
</dl>

### `init(assetURL:time:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Creates an asset image data provider.

``` swift
public init(assetURL: URL, time: CMTime) 
```

This method uses `assetURL` to create an `AVAssetImageGenerator` object and calls
the `init(assetImageGenerator:time:)` initializer.

#### Parameters

  - assetURL: The URL of asset for providing image data.
  - time: At which time in the asset the image should be generated.

</dd>
</dl>

### `init(assetURL:seconds:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Creates an asset image data provider.

``` swift
public init(assetURL: URL, seconds: TimeInterval) 
```

This method uses `assetURL` to create an `AVAssetImageGenerator` object, uses `seconds` to create a `CMTime`,
and calls the `init(assetImageGenerator:time:)` initializer.

#### Parameters

  - assetURL: The URL of asset for providing image data.
  - seconds: At which time in seconds in the asset the image should be generated.

</dd>
</dl>

## Properties

### `assetImageGenerator`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The asset image generator bound to `self`.

``` swift
public let assetImageGenerator: AVAssetImageGenerator
```

</dd>
</dl>

### `time`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The time at which the image should be generate in the asset.

``` swift
public let time: CMTime
```

</dd>
</dl>

### `cacheKey`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The cache key used by `self`.

``` swift
public var cacheKey: String 
```

</dd>
</dl>

## Methods

### `data(handler:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

``` swift
public func data(handler: @escaping (Result<Data, Error>) -> Void) 
```

</dd>
</dl>
