# PinLayout

``` swift
public class PinLayout<View: Layoutable> 
```

## Properties

### `safeArea`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
public var safeArea: PEdgeInsets 
```

</dd>
</dl>

### `readableMargins`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
public var readableMargins: PEdgeInsets 
```

</dd>
</dl>

### `layoutMargins`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
public var layoutMargins: PEdgeInsets 
```

</dd>
</dl>

### `keyboardArea`

<dl>
<dt><code>os(iOS) && compiler(>=5.5)</code></dt>
<dd>

``` swift
public var keyboardArea: CGRect 
```

</dd>
</dl>

## Methods

### `layout()`

The method will execute PinLayout commands immediately. This method is **required only if your
source codes should also work in Xcode Playgrounds**. Outside of playgrounds, PinLayout executes
this method implicitly, it is not necessary to call it.

``` swift
public func layout() 
```

Examples:

``` swift
view.pin.top(20).width(100).layout()
```

### `horizontallyBetween(_:and:aligned:)`

``` swift
@discardableResult
    public func horizontallyBetween(_ view1: View, and view2: View, aligned: VerticalAlign = .none) -> PinLayout 
```

### `verticallyBetween(_:and:aligned:)`

``` swift
@discardableResult
    public func verticallyBetween(_ view1: View, and view2: View, aligned: HorizontalAlign = .none) -> PinLayout 
```

### `above(of:aligned:)`

``` swift
@discardableResult
    public func above(of relativeView: View, aligned: HorizontalAlign = .none) -> PinLayout 
```

### `above(of:aligned:)`

``` swift
@discardableResult
    public func above(of relativeViews: [View], aligned: HorizontalAlign = .none) -> PinLayout 
```

### `below(of:aligned:)`

``` swift
@discardableResult
    public func below(of relativeView: View, aligned: HorizontalAlign = .none) -> PinLayout 
```

### `below(of:aligned:)`

``` swift
@discardableResult
    public func below(of relativeViews: [View], aligned: HorizontalAlign = .none) -> PinLayout 
```

### `left(of:aligned:)`

``` swift
@discardableResult
    public func left(of relativeView: View, aligned: VerticalAlign = .none) -> PinLayout 
```

### `left(of:aligned:)`

``` swift
@discardableResult
    public func left(of relativeViews: [View], aligned: VerticalAlign = .none) -> PinLayout 
```

### `right(of:aligned:)`

``` swift
@discardableResult
    public func right(of relativeView: View, aligned: VerticalAlign = .none) -> PinLayout 
```

### `right(of:aligned:)`

``` swift
@discardableResult
    public func right(of relativeViews: [View], aligned: VerticalAlign = .none) -> PinLayout 
```

### `before(of:aligned:)`

``` swift
@discardableResult
    public func before(of relativeView: View, aligned: VerticalAlign = .none) -> PinLayout 
```

### `before(of:aligned:)`

``` swift
@discardableResult
    public func before(of relativeViews: [View], aligned: VerticalAlign = .none) -> PinLayout 
```

### `after(of:aligned:)`

``` swift
@discardableResult
    public func after(of relativeView: View, aligned: VerticalAlign = .none) -> PinLayout 
```

### `after(of:aligned:)`

``` swift
@discardableResult
    public func after(of relativeViews: [View], aligned: VerticalAlign = .none) -> PinLayout 
```

### `size(_:)`

``` swift
@discardableResult
    public func size(_ size: CGSize) -> PinLayout 
```

### `size(_:)`

``` swift
@discardableResult
    public func size(_ sideLength: CGFloat) -> PinLayout 
```

### `size(_:)`

``` swift
@discardableResult
    public func size(_ percent: Percent) -> PinLayout 
```

### `size(of:)`

``` swift
@discardableResult
    public func size(of view: View) -> PinLayout 
```

### `aspectRatio(_:)`

Set the view aspect ratio.

``` swift
@discardableResult
    public func aspectRatio(_ ratio: CGFloat) -> PinLayout 
```

AspectRatio is applied only if a single dimension (either width or height) can be determined,
in that case the aspect ratio will be used to compute the other dimension.

  - AspectRatio is defined as the ratio between the width and the height (width / height).

  - An aspect ratio of 2 means the width is twice the size of the height.

  - AspectRatio respects the min (minWidth/minHeight) and the max (maxWidth/maxHeight)
    dimensions of an item.

### `aspectRatio(of:)`

Set the view aspect ratio using another UIView's aspect ratio.

``` swift
@discardableResult
    public func aspectRatio(of view: View) -> PinLayout 
```

AspectRatio is applied only if a single dimension (either width or height) can be determined,
in that case the aspect ratio will be used to compute the other dimension.

  - AspectRatio is defined as the ratio between the width and the height (width / height).

  - AspectRatio respects the min (minWidth/minHeight) and the max (maxWidth/maxHeight)
    dimensions of an item.

### `aspectRatio()`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
@discardableResult
    public func aspectRatio() -> PinLayout 
```

</dd>
</dl>

### `sizeToFit(_:)`

The method adjust the view's size based on the view's `sizeThatFits()` method result.
PinLayout will adjust either the view's width or height based on the `fitType` parameter value.

``` swift
@discardableResult
    public func sizeToFit(_ fitType: FitType = .content) -> PinLayout 
```

Notes:

  - If margin rules apply, margins will be applied when determining the reference dimension (width/height).

  - The resulting size will always respect `minWidth` / `maxWidth` / `minHeight` / `maxHeight`.

.width: The method adjust the view's size based on the **reference width**.

  - If properties related to the width have been pinned (e.g: width, left & right, margins, ...),
    the **reference width will be determined by these properties**, if not the **current view's width**
    will be used.

  - The resulting width will always **match the reference width**.

.height: The method adjust the view's size based on the **reference height**.

  - If properties related to the height have been pinned (e.g: height, top & bottom, margins, ...),
    the **reference height will be determined by these properties**, if not the **current view's height**
    will be used.

  - The resulting height will always **match the reference height**.

.widthFlexible: Similar to `.width`, except that PinLayout won't constrain the resulting width to
match the reference width. The resulting width may be smaller or bigger depending on the view's
sizeThatFits(..) method result. For example a single line UILabel may returns a smaller width if its
string is smaller than the reference width.

.heightFlexible: Similar to `.height`, except that PinLayout won't constrain the resulting height to
match the reference height. The resulting height may be smaller or bigger depending on the view's
sizeThatFits(..) method result.

Examples:

``` 
// Adjust the view's size based on a width of 100 pixels.
// The resulting width will always match the pinned property `width(100)`.
view.pin.width(100).sizeToFit(.width)

// Adjust the view's size based on view's current width.
// The resulting width will always match the view's original width.
// The resulting height will never be bigger than the specified `maxHeight`.
view.pin.sizeToFit(.width).maxHeight(100)

// Adjust the view's size based on 100% of the superview's height.
// The resulting height will always match the pinned property `height(100%)`.
view.pin.height(100%).sizeToFit(.height)

// Adjust the view's size based on view's current height.
// The resulting width will always match the view's original height.
view.pin.sizeToFit(.height)

// Since `.widthFlexible` has been specified, its possible that the resulting
// width will be smaller or bigger than 100 pixels, based of the label's sizeThatFits()
// method result.
label.pin.width(100).sizeToFit(.widthFlexible)
```

#### Parameters

  - fitType: Identify the reference dimension (width / height) that will be used to adjust the view's size:

### `wrapContent()`

Adjust the view's width & height to wrap all its subviews. The method also adjust subviews position to create a tight wrap.

``` swift
@discardableResult
    public func wrapContent() -> PinLayout 
```

### `wrapContent(padding:)`

Adjust the view's width & height to wrap all its subviews. The method also adds a padding around all subviews.

``` swift
@discardableResult
    public func wrapContent(padding: CGFloat) -> PinLayout 
```

#### Parameters

  - padding: Specify a padding value.

### `wrapContent(padding:)`

Adjust the view's width & height to wrap all its subviews. The method also adds a padding around all subviews.

``` swift
@discardableResult
    public func wrapContent(padding: PEdgeInsets) -> PinLayout 
```

#### Parameters

  - padding: Specify a padding using an UIEdgeInsets.

### `wrapContent(_:)`

Adjust the view's width AND/OR height to wrap all its subviews.

``` swift
@discardableResult
    public func wrapContent(_ type: WrapType) -> PinLayout 
```

#### Parameters

  - type: Specify the wrap type (.all, .horizontally, .vertically)

### `wrapContent(_:padding:)`

Adjust the view's width AND/OR height to wrap all its subviews. The method also adds a padding around all subviews.

``` swift
@discardableResult
    public func wrapContent(_ type: WrapType, padding: CGFloat) -> PinLayout 
```

#### Parameters

  - type: Specify the wrap type (.all, .horizontally, .vertically)
  - padding: Specify a padding value.

### `wrapContent(_:padding:)`

Adjust the view's width AND/OR height to wrap all its subviews. The method also adds a padding around all subviews.

``` swift
@discardableResult
    public func wrapContent(_ type: WrapType, padding: PEdgeInsets) -> PinLayout 
```

#### Parameters

  - type: Specify the wrap type (.all, .horizontally, .vertically)
  - padding: Specify a padding using an UIEdgeInsets.

### `top(_:)`

Position the view's top edge.

``` swift
@discardableResult
    public func top(_ offset: CGFloat = 0) -> PinLayout 
```

#### Parameters

  - offset: (Optional, default value is 0). Specifies a distance from the superview's top edge in pixels.

### `top(_:)`

Position the top edge.

``` swift
@discardableResult
    public func top(_ percent: Percent) -> PinLayout 
```

#### Parameters

  - percent: Specifies the top edge distance from the superview's top edge in percentage of its superview's height.

### `top(_:)`

Position the top edge.
The value

``` swift
@discardableResult
    public func top(_ insets: PEdgeInsets) -> PinLayout 
```

#### Parameters

  - insets: specifies the top edge distance from the superview's top edge in pixels using the `UIEdgeInsets.top` property. It is particularly useful with `UIView.pin.safeArea` or `UIView.safeAreaInsets`.

### `left(_:)`

Position the left edge.

``` swift
@discardableResult
    public func left(_ offset: CGFloat = 0) -> PinLayout 
```

#### Parameters

  - offset: (Optional, default value is 0). Specifies a distance from the superview's left edge in pixels

### `left(_:)`

Position the left edge.

``` swift
@discardableResult
    public func left(_ offset: Percent) -> PinLayout 
```

#### Parameters

  - offset: specifies the left edge distance from the superview's left edge in percentage of its superview's width.

### `left(_:)`

Position the left edge.

``` swift
@discardableResult
    public func left(_ insets: PEdgeInsets) -> PinLayout 
```

#### Parameters

  - insets: specifies the left edge distance from the superview's left edge in pixels using the `UIEdgeInsets.left` property. It is particularly useful with `UIView.pin.safeArea` or `UIView.safeAreaInsets`.

### `start(_:)`

Position the left edge In LTR direction.
Position the right edge In RTL direction.

``` swift
@discardableResult
    public func start(_ offset: CGFloat = 0) -> PinLayout 
```

#### Parameters

  - offset: (Optional, default value is 0) In LTR direction the value specifies the left edge distance from the superview's left edge in pixels. In RTL direction the value specifies the right edge distance from the superview's right edge in pixels.

### `start(_:)`

In LTR direction, position the left edge.
In RTL direction, position the right edge.

``` swift
@discardableResult
    public func start(_ offset: Percent) -> PinLayout 
```

#### Parameters

  - offset: (Optional, default value is 0) Specifies a distance from the superview's corresponding edge in percentage of its superview's width.

### `start(_:)`

``` swift
@discardableResult
    public func start(_ insets: PEdgeInsets) -> PinLayout 
```

### `bottom(_:)`

``` swift
@discardableResult
    public func bottom(_ offset: CGFloat = 0) -> PinLayout 
```

### `bottom(_:)`

``` swift
@discardableResult
    public func bottom(_ offset: Percent) -> PinLayout 
```

### `bottom(_:)`

``` swift
@discardableResult
    public func bottom(_ insets: PEdgeInsets) -> PinLayout 
```

### `right(_:)`

``` swift
@discardableResult
    public func right(_ offset: CGFloat = 0) -> PinLayout 
```

### `right(_:)`

``` swift
@discardableResult
    public func right(_ offset: Percent) -> PinLayout 
```

### `right(_:)`

``` swift
@discardableResult
    public func right(_ insets: PEdgeInsets) -> PinLayout 
```

### `end(_:)`

``` swift
@discardableResult
    public func end(_ margin: CGFloat = 0) -> PinLayout 
```

### `end(_:)`

``` swift
@discardableResult
    public func end(_ offset: Percent) -> PinLayout 
```

### `end(_:)`

``` swift
@discardableResult
    public func end(_ insets: PEdgeInsets) -> PinLayout 
```

### `hCenter(_:)`

``` swift
@discardableResult
    public func hCenter(_ margin: CGFloat = 0) -> PinLayout 
```

### `hCenter(_:)`

``` swift
@discardableResult
    public func hCenter(_ offset: Percent) -> PinLayout 
```

### `vCenter(_:)`

``` swift
@discardableResult
    public func vCenter(_ margin: CGFloat = 0) -> PinLayout 
```

### `vCenter(_:)`

``` swift
@discardableResult
    public func vCenter(_ offset: Percent) -> PinLayout 
```

### `all(_:)`

Pin all edges on its superview's corresponding edges (top, bottom, left, right).
The optionnal value specifies edges distance from the superview's corresponding edge in pixels.

``` swift
@discardableResult
    public func all(_ margin: CGFloat = 0) -> PinLayout 
```

Similar to calling `view.top(margin).bottom(margin).left(margin).right(margin)`

### `all(_:)`

Pin all edges on its superview's corresponding edges (top, bottom, left, right).

``` swift
@discardableResult
    public func all(_ insets: PEdgeInsets) -> PinLayout 
```

Similar to calling `view.top(insets).bottom(insets).left(insets).right(insets)`

### `horizontally(_:)`

Pin the left and right edges on its superview's corresponding edges.

``` swift
@discardableResult
    public func horizontally(_ margin: CGFloat = 0) -> PinLayout 
```

Similar to calling `view.left().right()`.

### `horizontally(_:)`

Pin the left and right edges on its superview's corresponding edges.

``` swift
@discardableResult
    public func horizontally(_ percent: Percent) -> PinLayout 
```

Similar to calling `view.left().right()`.

### `horizontally(_:)`

Pin the left and right edges on its superview's corresponding edges.

``` swift
@discardableResult
    public func horizontally(_ insets: PEdgeInsets) -> PinLayout 
```

Similar to calling `view.left().right()`.

### `vertically(_:)`

Pin the **top and bottom edges** on its superview's corresponding edges.

``` swift
@discardableResult
    public func vertically(_ margin: CGFloat = 0) -> PinLayout 
```

Similar to calling `view.top(margin).bottom(margin)`.

### `vertically(_:)`

Pin the **top and bottom edges** on its superview's corresponding edges.

``` swift
@discardableResult
    public func vertically(_ percent: Percent) -> PinLayout 
```

Similar to calling `view.top(percent).bottom(percent)`.

### `vertically(_:)`

Pin the **top and bottom edges** on its superview's corresponding edges.
The UIEdgeInsets.top is used to pin the top edge and the UIEdgeInsets.bottom
for the bottom edge.

``` swift
@discardableResult
    public func vertically(_ insets: PEdgeInsets) -> PinLayout 
```

### `top(to:)`

``` swift
@discardableResult
    public func top(to edge: VerticalEdge) -> PinLayout 
```

### `vCenter(to:)`

``` swift
@discardableResult
    public func vCenter(to edge: VerticalEdge) -> PinLayout 
```

### `bottom(to:)`

``` swift
@discardableResult
    public func bottom(to edge: VerticalEdge) -> PinLayout 
```

### `left(to:)`

``` swift
@discardableResult
    public func left(to edge: HorizontalEdge) -> PinLayout 
```

### `hCenter(to:)`

``` swift
@discardableResult
    public func hCenter(to edge: HorizontalEdge) -> PinLayout 
```

### `right(to:)`

``` swift
@discardableResult
    public func right(to edge: HorizontalEdge) -> PinLayout 
```

### `start(to:)`

``` swift
@discardableResult
    public func start(to edge: HorizontalEdge) -> PinLayout 
```

### `end(to:)`

``` swift
@discardableResult
    public func end(to edge: HorizontalEdge) -> PinLayout 
```

### `topLeft(to:)`

``` swift
@discardableResult
    public func topLeft(to anchor: Anchor) -> PinLayout 
```

### `topLeft(_:)`

Position the top and left edges.

``` swift
@discardableResult
    public func topLeft(_ margin: CGFloat = 0) -> PinLayout 
```

#### Parameters

  - margin: (Optional, default value is 0). Specifies a distance from their superview's

### `topStart(to:)`

``` swift
@discardableResult
    public func topStart(to anchor: Anchor) -> PinLayout 
```

### `topStart(_:)`

In LTR direction position the top and left edges.
In RTL direction position the top and right edges.

``` swift
@discardableResult
    public func topStart(_ margin: CGFloat = 0) -> PinLayout 
```

#### Parameters

  - margin: specifies the distance from their superview's corresponding edges in pixels.

### `topCenter(to:)`

``` swift
@discardableResult
    public func topCenter(to anchor: Anchor) -> PinLayout 
```

### `topCenter(_:)`

``` swift
@discardableResult
    public func topCenter(_ topMargin: CGFloat = 0) -> PinLayout 
```

### `topRight(to:)`

``` swift
@discardableResult
    public func topRight(to anchor: Anchor) -> PinLayout 
```

### `topRight(_:)`

``` swift
@discardableResult
    public func topRight(_ margin: CGFloat = 0) -> PinLayout 
```

### `topEnd(to:)`

``` swift
@discardableResult
    public func topEnd(to anchor: Anchor) -> PinLayout 
```

### `topEnd(_:)`

``` swift
@discardableResult
    public func topEnd(_ margin: CGFloat = 0) -> PinLayout 
```

### `centerLeft(to:)`

``` swift
@discardableResult
    public func centerLeft(to anchor: Anchor) -> PinLayout 
```

### `centerLeft(_:)`

``` swift
@discardableResult
    public func centerLeft(_ leftMargin: CGFloat = 0) -> PinLayout 
```

### `centerStart(to:)`

``` swift
@discardableResult
    public func centerStart(to anchor: Anchor) -> PinLayout 
```

### `centerStart(_:)`

``` swift
@discardableResult
    public func centerStart(_ startMargin: CGFloat = 0) -> PinLayout 
```

### `center(to:)`

``` swift
@discardableResult
    public func center(to anchor: Anchor) -> PinLayout 
```

### `center(_:)`

``` swift
@discardableResult
    public func center(_ margin: CGFloat = 0) -> PinLayout 
```

### `centerRight(to:)`

``` swift
@discardableResult
    public func centerRight(to anchor: Anchor) -> PinLayout 
```

### `centerRight(_:)`

``` swift
@discardableResult
    public func centerRight(_ rightMargin: CGFloat = 0) -> PinLayout 
```

### `centerEnd(to:)`

``` swift
@discardableResult
    public func centerEnd(to anchor: Anchor) -> PinLayout 
```

### `centerEnd(_:)`

``` swift
@discardableResult
    public func centerEnd(_ endMargin: CGFloat = 0) -> PinLayout 
```

### `bottomLeft(to:)`

``` swift
@discardableResult
    public func bottomLeft(to anchor: Anchor) -> PinLayout 
```

### `bottomLeft(_:)`

``` swift
@discardableResult
    public func bottomLeft(_ margin: CGFloat = 0) -> PinLayout 
```

### `bottomStart(to:)`

``` swift
@discardableResult
    public func bottomStart(to anchor: Anchor) -> PinLayout 
```

### `bottomStart(_:)`

``` swift
@discardableResult
    public func bottomStart(_ margin: CGFloat = 0) -> PinLayout 
```

### `bottomCenter(to:)`

``` swift
@discardableResult
    public func bottomCenter(to anchor: Anchor) -> PinLayout 
```

### `bottomCenter(_:)`

``` swift
@discardableResult
    public func bottomCenter(_ bottomMargin: CGFloat = 0) -> PinLayout 
```

### `bottomRight(to:)`

``` swift
@discardableResult
    public func bottomRight(to anchor: Anchor) -> PinLayout 
```

### `bottomRight(_:)`

``` swift
@discardableResult
    public func bottomRight(_ margin: CGFloat = 0) -> PinLayout 
```

### `bottomEnd(to:)`

``` swift
@discardableResult
    public func bottomEnd(to anchor: Anchor) -> PinLayout 
```

### `bottomEnd(_:)`

``` swift
@discardableResult
    public func bottomEnd(_ margin: CGFloat = 0) -> PinLayout 
```

### `width(_:)`

``` swift
@discardableResult
    public func width(_ width: CGFloat) -> PinLayout 
```

### `width(_:)`

``` swift
@discardableResult
    public func width(_ percent: Percent) -> PinLayout 
```

### `width(of:)`

``` swift
@discardableResult
    public func width(of view: View) -> PinLayout 
```

### `minWidth(_:)`

``` swift
@discardableResult
    public func minWidth(_ width: CGFloat) -> PinLayout 
```

### `minWidth(_:)`

``` swift
@discardableResult
    public func minWidth(_ percent: Percent) -> PinLayout 
```

### `maxWidth(_:)`

``` swift
@discardableResult
    public func maxWidth(_ width: CGFloat) -> PinLayout 
```

### `maxWidth(_:)`

``` swift
@discardableResult
    public func maxWidth(_ percent: Percent) -> PinLayout 
```

### `height(_:)`

``` swift
@discardableResult
    public func height(_ height: CGFloat) -> PinLayout 
```

### `height(_:)`

``` swift
@discardableResult
    public func height(_ percent: Percent) -> PinLayout 
```

### `height(of:)`

``` swift
@discardableResult
    public func height(of view: View) -> PinLayout 
```

### `minHeight(_:)`

``` swift
@discardableResult
    public func minHeight(_ height: CGFloat) -> PinLayout 
```

### `minHeight(_:)`

``` swift
@discardableResult
    public func minHeight(_ percent: Percent) -> PinLayout 
```

### `maxHeight(_:)`

``` swift
@discardableResult
    public func maxHeight(_ height: CGFloat) -> PinLayout 
```

### `maxHeight(_:)`

``` swift
@discardableResult
    public func maxHeight(_ percent: Percent) -> PinLayout 
```

### `justify(_:)`

``` swift
@discardableResult
    public func justify(_ value: HorizontalAlign) -> PinLayout 
```

### `align(_:)`

``` swift
@discardableResult
    public func align(_ value: VerticalAlign) -> PinLayout 
```

### `marginTop(_:)`

Set the top margin.

``` swift
@discardableResult
    public func marginTop(_ margin: CGFloat) -> PinLayout 
```

### `marginTop(_:)`

Set the top margin.

``` swift
@discardableResult
    public func marginTop(_ percent: Percent) -> PinLayout 
```

### `marginLeft(_:)`

Set the left margin.

``` swift
@discardableResult
    public func marginLeft(_ margin: CGFloat) -> PinLayout 
```

### `marginLeft(_:)`

Set the left margin.

``` swift
@discardableResult
    public func marginLeft(_ percent: Percent) -> PinLayout 
```

### `marginBottom(_:)`

Set the bottom margin.

``` swift
@discardableResult
    public func marginBottom(_ margin: CGFloat) -> PinLayout 
```

### `marginBottom(_:)`

Set the bottom margin.

``` swift
@discardableResult
    public func marginBottom(_ percent: Percent) -> PinLayout 
```

### `marginRight(_:)`

Set the right margin.

``` swift
@discardableResult
    public func marginRight(_ margin: CGFloat) -> PinLayout 
```

### `marginRight(_:)`

Set the right margin.

``` swift
@discardableResult
    public func marginRight(_ percent: Percent) -> PinLayout 
```

### `marginStart(_:)`

Set the start margin.

``` swift
@discardableResult
    public func marginStart(_ margin: CGFloat) -> PinLayout 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, start margin specify the **left** margin.

  - In RTL direction, start margin specify the **right** margin.

### `marginStart(_:)`

Set the start margin.

``` swift
@discardableResult
    public func marginStart(_ percent: Percent) -> PinLayout 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, start margin specify the **left** margin.

  - In RTL direction, start margin specify the **right** margin.

### `marginEnd(_:)`

Set the end margin.

``` swift
@discardableResult
    public func marginEnd(_ margin: CGFloat) -> PinLayout 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, end margin specify the **right** margin.

  - In RTL direction, end margin specify the **left** margin.

### `marginEnd(_:)`

Set the end margin.

``` swift
@discardableResult
    public func marginEnd(_ percent: Percent) -> PinLayout 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, end margin specify the **right** margin.

  - In RTL direction, end margin specify the **left** margin.

### `marginHorizontal(_:)`

Set the left, right, start and end margins to the specified value.

``` swift
@discardableResult
    public func marginHorizontal(_ margin: CGFloat) -> PinLayout 
```

### `marginHorizontal(_:)`

Set the left, right, start and end margins to the specified value.

``` swift
@discardableResult
    public func marginHorizontal(_ percent: Percent) -> PinLayout 
```

### `marginVertical(_:)`

Set the top and bottom margins to the specified value.

``` swift
@discardableResult
    public func marginVertical(_ margin: CGFloat) -> PinLayout 
```

### `marginVertical(_:)`

Set the top and bottom margins to the specified value.

``` swift
@discardableResult
    public func marginVertical(_ percent: Percent) -> PinLayout 
```

### `margin(_:)`

Set all margins using UIEdgeInsets.
This method is particularly useful to set all margins using iOS 11 `UIView.safeAreaInsets`.

``` swift
@discardableResult
    public func margin(_ insets: PEdgeInsets) -> PinLayout 
```

### `margin(_:)`

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
@available(tvOS 11.0, iOS 11.0, *)
    @discardableResult
    public func margin(_ directionalInsets: NSDirectionalEdgeInsets) -> PinLayout 
```

</dd>
</dl>

### `margin(_:)`

Set all margins to the specified value.

``` swift
@discardableResult
    public func margin(_ margin: CGFloat) -> PinLayout 
```

### `margin(_:)`

Set all margins to the specified value.

``` swift
@discardableResult
    public func margin(_ percent: Percent) -> PinLayout 
```

### `margin(_:_:_:_:)`

Set individually top, horizontal margins and bottom margin.

``` swift
@discardableResult
    public func margin(_ top: CGFloat, _ left: CGFloat, _ bottom: CGFloat, _ right: CGFloat) -> PinLayout 
```

### `margin(_:_:_:_:)`

Set individually top, horizontal margins and bottom margin.

``` swift
@discardableResult
    public func margin(_ top: Percent, _ left: Percent, _ bottom: Percent, _ right: Percent) -> PinLayout 
```

### `margin(_:_:)`

Set individually vertical margins (top, bottom) and horizontal margins (left, right, start, end).

``` swift
@discardableResult
    public func margin(_ vertical: CGFloat, _ horizontal: CGFloat) -> PinLayout 
```

### `margin(_:_:)`

Set individually vertical margins (top, bottom) and horizontal margins (left, right, start, end).

``` swift
@discardableResult
    public func margin(_ vertical: Percent, _ horizontal: Percent) -> PinLayout 
```

### `margin(_:_:_:)`

Set individually top, horizontal margins and bottom margin.

``` swift
@discardableResult
    public func margin(_ top: CGFloat, _ horizontal: CGFloat, _ bottom: CGFloat) -> PinLayout 
```

### `margin(_:_:_:)`

Set individually top, horizontal margins and bottom margin.

``` swift
@discardableResult
    public func margin(_ top: Percent, _ horizontal: Percent, _ bottom: Percent) -> PinLayout 
```

### `pinEdges()`

Normally if only either left or right has been specified, PinLayout will MOVE the view to apply left or right margins.
This is also true even if the width has been set.
Calling pinEdges() will force PinLayout to pin the four edges and then apply left and/or right margins, and this without
moving the view.

``` swift
@discardableResult
    public func pinEdges() -> PinLayout 
```
