# VerticalAlign

Vertical alignment used with relative positioning methods:​ after(of relativeView:​, aligned:​), before(of relativeView:​, aligned:​), ...

``` swift
@objc public enum VerticalAlign: Int 
```

  - top: top aligned

  - center: center aligned

  - bottom: bottom aligned

## Inheritance

`Int`

## Enumeration Cases

### `top`

The view's top edge will be top-aligned with the relative view (or the top most view if a list of relative views is specified).

``` swift
case top
```

### `center`

The view's will be vertically centered with the relative view (or the average vCenter if a list of relative views is used).

``` swift
case center
```

### `bottom`

The view's bottom edge will be bottom-aligned with the relative view (or the bottom most view if a list of relative views is specified).

``` swift
case bottom
```

### `none`

No alignment will be applied.

``` swift
case none
```
