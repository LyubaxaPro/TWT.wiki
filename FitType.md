# FitType

``` swift
public enum FitType 
```

## Enumeration Cases

### `width`

**Adjust the view's height** based on the reference width.

``` swift
case width
```

  - If properties related to the width have been pinned (e.g: width, left & right, margins),
    the **reference width will be determined by these properties**, else the **current view's width**
    will be used.

  - The resulting width will always **match the reference width**.

### `height`

**Adjust the view's width** based on the reference height.

``` swift
case height
```

  - If properties related to the height have been pinned (e.g: height, top & bottom, margins),
    the reference height will be determined by these properties, else the **current view's height**
    will be used.

  - The resulting height will always \**match the reference height*.

### `widthFlexible`

Similar to `.width`, except that PinLayout won't constrain the resulting width to
match the reference width. The resulting width may be smaller of bigger depending on the view's
sizeThatFits(..) method result. For example a single line UILabel may returns a smaller width if its
string is smaller than the reference width.

``` swift
case widthFlexible
```

### `heightFlexible`

Similar to `.height`, except that PinLayout won't constrain the resulting height to
match the reference height. The resulting height may be smaller of bigger depending on the view's
sizeThatFits(..) method result.

``` swift
case heightFlexible
```

### `content`

Adjust the view's size based on it's content size requirements so that it uses the
most appropriate amount of space. This fit type has the same effect as calling **sizeToFit()** on a view.
The resulting size come from sizeThatFits(..) being called with the current view bounds.

``` swift
case content
```
