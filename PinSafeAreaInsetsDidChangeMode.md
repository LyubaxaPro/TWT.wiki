# PinSafeAreaInsetsDidChangeMode

Control how PinLayout will calls `UIView.safeAreaInsetsDidChange` when the `UIView.pin.safeArea` change.
This support is usefull only on iOS 8/9/10. On iOS 11 `UIView.safeAreaInsetsDidChange` is supported
natively so this settings have no impact.

``` swift
@objc public enum PinSafeAreaInsetsDidChangeMode: Int 
```

## Inheritance

`Int`

## Enumeration Cases

### `disable`

PinLayout won't call `UIView.safeAreaInsetsDidChange` on iOS 8/9/10.

``` swift
case disable
```

### `optIn`

PinLayout will call `UIView.safeAreaInsetsDidChange` only if the UIView implement the PinSafeAreaInsetsUpdate protocol.

``` swift
case optIn
```

### `always`

PinLayout will automatically calls `UIView.safeAreaInsetsDidChange` if the view has implemented this method.

``` swift
case always
```
