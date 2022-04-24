# KingfisherCompatible

Represents an object type that is compatible with Kingfisher. You can use `kf` property to get a
value in the namespace of Kingfisher.

``` swift
public protocol KingfisherCompatible: AnyObject 
```

## Inheritance

`AnyObject`

## Default Implementations

### `kf`

Gets a namespace holder for Kingfisher compatible types.

``` swift
public var kf: KingfisherWrapper<Self> 
```
