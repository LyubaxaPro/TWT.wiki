# Radius

Represents a radius specified in a `RoundCornerImageProcessor`.

``` swift
public enum Radius 
```

## Enumeration Cases

### `widthFraction`

The radius should be calculated as a fraction of the image width. Typically the associated value should be
between 0 and 0.5, where 0 represents no radius and 0.5 represents using half of the image width.

``` swift
case widthFraction(CGFloat)
```

### `heightFraction`

The radius should be calculated as a fraction of the image height. Typically the associated value should be
between 0 and 0.5, where 0 represents no radius and 0.5 represents using half of the image height.

``` swift
case heightFraction(CGFloat)
```

### `point`

Use a fixed point value as the round corner radius.

``` swift
case point(CGFloat)
```

## Methods

### `compute(with:)`

``` swift
public func compute(with size: CGSize) -> CGFloat 
```
