# Placeholder

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

Represents a placeholder type which could be set while loading as well as
loading finished without getting an image.

``` swift
public protocol Placeholder 
```

</dd>
</dl>

## Default Implementations

### `add(to:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

How the placeholder should be added to a given image view.

``` swift
public func add(to imageView: KFCrossPlatformImageView) 
```

</dd>
</dl>

### `remove(from:)`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

How the placeholder should be removed from a given image view.

``` swift
public func remove(from imageView: KFCrossPlatformImageView) 
```

</dd>
</dl>

## Requirements

### add(to:​)

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

How the placeholder should be added to a given image view.

``` swift
func add(to imageView: KFCrossPlatformImageView)
```

</dd>
</dl>

### remove(from:​)

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

How the placeholder should be removed from a given image view.

``` swift
func remove(from imageView: KFCrossPlatformImageView)
```

</dd>
</dl>
