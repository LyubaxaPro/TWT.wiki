# ActiveWarnings

``` swift
@objc public class ActiveWarnings: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `noSpaceAvailableBetweenViews`

When set to true, a warning is displayed if there is no space available between views
specified in a call to `horizontallyBetween(...)` or `verticallyBetween(...)`.

``` swift
public var noSpaceAvailableBetweenViews = true
```

### `aspectRatioImageNotSet`

When set to true, a warning is displayed if 'aspectRatio()' is called on a UIImageView without a valid UIImage.

``` swift
public var aspectRatioImageNotSet = true
```
