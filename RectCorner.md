# RectCorner

Represents the rect corner setting when processing a round corner image.

``` swift
public struct RectCorner: OptionSet 
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

Creates a `RectCorner` option set with a given value.

``` swift
public init(rawValue: Int) 
```

#### Parameters

  - rawValue: The value represents a certain corner option.

## Properties

### `rawValue`

Raw value of the rect corner.

``` swift
public let rawValue: Int
```

### `topLeft`

Represents the top left corner.

``` swift
public static let topLeft 
```

### `topRight`

Represents the top right corner.

``` swift
public static let topRight 
```

### `bottomLeft`

Represents the bottom left corner.

``` swift
public static let bottomLeft 
```

### `bottomRight`

Represents the bottom right corner.

``` swift
public static let bottomRight 
```

### `all`

Represents all corners.

``` swift
public static let all: RectCorner = [.topLeft, .topRight, .bottomLeft, .bottomRight]
```
