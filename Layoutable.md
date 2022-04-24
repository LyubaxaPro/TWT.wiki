# Layoutable

``` swift
public protocol Layoutable: AnyObject, Equatable, CustomDebugStringConvertible 
```

## Inheritance

`AnyObject`, `CustomDebugStringConvertible`, `Equatable`

## Default Implementations

### `anchor`

``` swift
public var anchor: AnchorList 
```

### `edge`

``` swift
public var edge: EdgeList 
```

## Requirements

### View

``` swift
associatedtype View: Layoutable
```

### superview

``` swift
var superview: View? 
```

### subviews

``` swift
var subviews: [View] 
```

### getRect(keepTransform:​)

``` swift
func getRect(keepTransform: Bool) -> CGRect
```

### setRect(\_:​keepTransform:​)

``` swift
func setRect(_ rect: CGRect, keepTransform: Bool)
```

### convert(\_:​to:​)

``` swift
func convert(_ point: CGPoint, to view: View?) -> CGPoint
```

### isLTR()

``` swift
func isLTR() -> Bool
```
