# DataTransformable

Represents types which can be converted to and from data.

``` swift
public protocol DataTransformable 
```

## Requirements

### toData()

``` swift
func toData() throws -> Data
```

### fromData(\_:​)

``` swift
static func fromData(_ data: Data) throws -> Self
```

### empty

``` swift
static var empty: Self 
```
