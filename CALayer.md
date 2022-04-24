# Extensions on CALayer

## Nested Type Aliases

### `View`

``` swift
public typealias View = CALayer
```

## Properties

### `superview`

``` swift
public var superview: CALayer? 
```

### `subviews`

``` swift
public var subviews: [CALayer] 
```

### `pin`

``` swift
public var pin: PinLayout<CALayer> 
```

### `pinFrame`

``` swift
public var pinFrame: PinLayout<CALayer> 
```

## Methods

### `getRect(keepTransform:)`

``` swift
public func getRect(keepTransform: Bool) -> CGRect 
```

### `setRect(_:keepTransform:)`

``` swift
public func setRect(_ rect: CGRect, keepTransform: Bool) 
```

### `isLTR()`

``` swift
public func isLTR() -> Bool 
```
