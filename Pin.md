# Pin

``` swift
@objc public class Pin: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `layoutDirection`

``` swift
@objc public static var layoutDirection = LayoutDirection.ltr
```

### `safeAreaInsetsDidChangeMode`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

Controls how PinLayout will calls `UIView.safeAreaInsetsDidChange` when the `UIView.pin.safeArea` change.

``` swift
@objc public static var safeAreaInsetsDidChangeMode: PinSafeAreaInsetsDidChangeMode = .optIn 
```

</dd>
</dl>

### `logWarnings`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
@objc public static var logWarnings = true
```

</dd>
</dl>

### `logWarnings`

<dl>
<dt><code>!((DEBUG))</code></dt>
<dd>

``` swift
@objc public static var logWarnings = false
```

</dd>
</dl>

### `activeWarnings`

``` swift
@objc public static var activeWarnings 
```

### `logMissingLayoutCalls`

If your codes need to work in Xcode playgrounds, you may set to `true` the property
`Pin.logMissingLayoutCalls`, this way any missing call to `layout()` will generate
a warning in the Xcode console..

``` swift
@objc public static var logMissingLayoutCalls = false
```

### `lastWarningText`

``` swift
@objc public static var lastWarningText: String?
```

## Methods

### `initPinLayout()`

``` swift
@objc public static func initPinLayout() 
```

### `layoutDirection(_:)`

``` swift
@objc public static func layoutDirection(_ direction: LayoutDirection) 
```

### `resetWarnings()`

``` swift
public static func resetWarnings() 
```
