# AnimatedImageView.RepeatCount

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

Enumeration that specifies repeat count of GIF

``` swift
public enum RepeatCount: Equatable 
```

</dd>
</dl>

## Inheritance

`Equatable`

## Enumeration Cases

### `once`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
case once
```

</dd>
</dl>

### `finite`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
case finite(count: UInt)
```

</dd>
</dl>

### `infinite`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
case infinite
```

</dd>
</dl>

## Operators

### `==`

<dl>
<dt><code>!os(watchOS), canImport(UIKit)</code></dt>
<dd>

``` swift
public static func ==(lhs: RepeatCount, rhs: RepeatCount) -> Bool 
```

</dd>
</dl>
