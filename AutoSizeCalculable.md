# AutoSizeCalculable

``` swift
public protocol AutoSizeCalculable 
```

## Requirements

### setAutoSizingRect(\_:​margins:​)

``` swift
func setAutoSizingRect(_ rect: CGRect, margins: PEdgeInsets)
```

### autoSizeThatFits(\_:​layoutClosure:​)

``` swift
func autoSizeThatFits(_ size: CGSize, layoutClosure: () -> Void) -> CGSize
```
