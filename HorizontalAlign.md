# HorizontalAlign

Horizontal alignment used with relative positioning methods:​ above(of relativeView:​, aligned:​), below(of relativeView:​, aligned:​), ...

``` swift
@objc public enum HorizontalAlign: Int 
```

  - left: left aligned

  - center: center aligned

  - right: right aligned

## Inheritance

`Int`

## Enumeration Cases

### `left`

The view's left edge will be left-aligned with the relative view (or the left most view if a list of relative views is specified).

``` swift
case left
```

### `center`

The view's will be horizontally centered with the relative view (or the average hCenter if a list of relative views is used).

``` swift
case center
```

### `right`

The view's right edge will be right-aligned with the relative view (or the right most view if a list of relative views is specified).

``` swift
case right
```

### `none`

No alignment will be applied.

``` swift
case none
```

### `start`

In LTR direction, similar to using HorizontalAlignment.left.
In RTL direction, similar to using HorizontalAlignment.right.

``` swift
case start
```

### `end`

In LTR direction, similar to using HorizontalAlignment.right.
In RTL direction, similar to using HorizontalAlignment.left.

``` swift
case end
```
