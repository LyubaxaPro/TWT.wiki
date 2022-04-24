# Border

``` swift
public struct Border 
```

## Initializers

### `init(color:lineWidth:radius:roundingCorners:)`

``` swift
public init(
        color: KFCrossPlatformColor = .black,
        lineWidth: CGFloat = 4,
        radius: Radius = .point(0),
        roundingCorners: RectCorner = .all
    ) 
```

## Properties

### `color`

``` swift
public var color: KFCrossPlatformColor
```

### `lineWidth`

``` swift
public var lineWidth: CGFloat
```

### `radius`

The radius will be applied in processing. Specify a certain point value with `.point`, or a fraction of the
target image with `.widthFraction`. or `.heightFraction`. For example, given a square image with width and
height equals,  `.widthFraction(0.5)` means use half of the length of size and makes the final image a round one.

``` swift
public var radius: Radius
```

### `roundingCorners`

The target corners which will be applied rounding.

``` swift
public var roundingCorners: RectCorner
```
