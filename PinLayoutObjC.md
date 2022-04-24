# PinLayoutObjC

We must have a different interface for objective-c. The PinLayout's Swift interface use some
feature not available to objective-c, including overloading.

``` swift
@objc public protocol PinLayoutObjC 
```

## Requirements

### safeArea

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
var safeArea: PEdgeInsets 
```

</dd>
</dl>

### POVoid

``` swift
typealias POVoid = () -> PinLayoutObjC?
```

### POValue

``` swift
typealias POValue = (_ value: CGFloat) -> PinLayoutObjC?
```

### POEdgeInsets

``` swift
typealias POEdgeInsets = (_ insets: PEdgeInsets) -> PinLayoutObjC?
```

### POVEdge

``` swift
typealias POVEdge = (_ edge: VerticalEdge) -> PinLayoutObjC?
```

### POHEdge

``` swift
typealias POHEdge = (_ edge: HorizontalEdge) -> PinLayoutObjC?
```

### POAnchor

``` swift
typealias POAnchor = (_ anchor: Anchor) -> PinLayoutObjC?
```

### POSize

``` swift
typealias POSize = (_ size: CGSize) -> PinLayoutObjC?
```

### POHAlign

``` swift
typealias POHAlign = (_ hAlign: HorizontalAlign) -> PinLayoutObjC?
```

### POVAlign

``` swift
typealias POVAlign = (_ hAlign: VerticalAlign) -> PinLayoutObjC?
```

### POWrapType

``` swift
typealias POWrapType = (_ type: WrapType) -> PinLayoutObjC?
```

### POWrapTypePadding

``` swift
typealias POWrapTypePadding = (_ type: WrapType, _ padding: CGFloat) -> PinLayoutObjC?
```

### POWrapTypeInsets

``` swift
typealias POWrapTypeInsets = (_ type: WrapType, _ insets: PEdgeInsets) -> PinLayoutObjC?
```

### POFitType

``` swift
typealias POFitType = (_ type: Fit) -> PinLayoutObjC?
```

### layout

With the Objective-C interface, you must call the "layout" method to ensure the view is layouted correctly.
Ex:​
textLabel.pinObjc.top().left().layout()

``` swift
var layout: POVoid 
```

### top

``` swift
var top: POVoid 
```

### topValue

``` swift
var topValue: POValue 
```

### topPercent

``` swift
var topPercent: POValue 
```

### topInsets

``` swift
var topInsets: POEdgeInsets 
```

### left

``` swift
var left: POVoid 
```

### leftValue

``` swift
var leftValue: POValue 
```

### leftPercent

``` swift
var leftPercent: POValue 
```

### leftInsets

``` swift
var leftInsets: POEdgeInsets 
```

### bottom

``` swift
var bottom: POVoid 
```

### bottomValue

``` swift
var bottomValue: POValue 
```

### bottomPercent

``` swift
var bottomPercent: POValue 
```

### bottomInsets

``` swift
var bottomInsets: POEdgeInsets 
```

### right

``` swift
var right: POVoid 
```

### rightValue

``` swift
var rightValue: POValue 
```

### rightPercent

``` swift
var rightPercent: POValue 
```

### rightInsets

``` swift
var rightInsets: POEdgeInsets 
```

### hCenter

``` swift
var hCenter: POVoid 
```

### hCenterValue

``` swift
var hCenterValue: POValue 
```

### hCenterPercent

``` swift
var hCenterPercent: POValue 
```

### vCenter

``` swift
var vCenter: POVoid 
```

### vCenterValue

``` swift
var vCenterValue: POValue 
```

### vCenterPercent

``` swift
var vCenterPercent: POValue 
```

### start

``` swift
var start: POVoid 
```

### startValue

``` swift
var startValue: POValue 
```

### startPercent

``` swift
var startPercent: POValue 
```

### startInsets

``` swift
var startInsets: POEdgeInsets 
```

### end

``` swift
var end: POVoid 
```

### endValue

``` swift
var endValue: POValue 
```

### endPercent

``` swift
var endPercent: POValue 
```

### endInsets

``` swift
var endInsets: POEdgeInsets 
```

### all

``` swift
var all: POVoid 
```

### horizontally

``` swift
var horizontally: POVoid 
```

### vertically

``` swift
var vertically: POVoid 
```

### topToEdge

``` swift
var topToEdge: POVEdge 
```

### vCenterToEdge

``` swift
var vCenterToEdge: POVEdge 
```

### bottomToEdge

``` swift
var bottomToEdge: POVEdge 
```

### leftToEdge

``` swift
var leftToEdge: POHEdge 
```

### hCenterToEdge

``` swift
var hCenterToEdge: POHEdge 
```

### rightToEdge

``` swift
var rightToEdge: POHEdge 
```

### startToEdge

``` swift
var startToEdge: POHEdge 
```

### endToEdge

``` swift
var endToEdge: POHEdge 
```

### topLeftToAnchor

``` swift
var topLeftToAnchor: POAnchor 
```

### topLeft

``` swift
var topLeft: POVoid 
```

### topStartToAnchor

``` swift
var topStartToAnchor: POAnchor 
```

### topStart

``` swift
var topStart: POVoid 
```

### topCenterToAnchor

``` swift
var topCenterToAnchor: POAnchor 
```

### topCenter

``` swift
var topCenter: POVoid 
```

### topRightToAnchor

``` swift
var topRightToAnchor: POAnchor 
```

### topRight

``` swift
var topRight: POVoid 
```

### topEndToAnchor

``` swift
var topEndToAnchor: POAnchor 
```

### topEnd

``` swift
var topEnd: POVoid 
```

### centerLeftToAnchor

``` swift
var centerLeftToAnchor: POAnchor 
```

### centerLeft

``` swift
var centerLeft: POVoid 
```

### centerStartToAnchor

``` swift
var centerStartToAnchor: POAnchor 
```

### centerStart

``` swift
var centerStart: POVoid 
```

### centerToAnchor

``` swift
var centerToAnchor: POAnchor 
```

### center

``` swift
var center: POVoid 
```

### centerRightToAnchor

``` swift
var centerRightToAnchor: POAnchor 
```

### centerRight

``` swift
var centerRight: POVoid 
```

### centerEndToAnchor

``` swift
var centerEndToAnchor: POAnchor 
```

### centerEnd

``` swift
var centerEnd: POVoid 
```

### bottomLeftToAnchor

``` swift
var bottomLeftToAnchor: POAnchor 
```

### bottomLeft

``` swift
var bottomLeft: POVoid 
```

### bottomStartToAnchor

``` swift
var bottomStartToAnchor: POAnchor 
```

### bottomStart

``` swift
var bottomStart: POVoid 
```

### bottomCenterToAnchor

``` swift
var bottomCenterToAnchor: POAnchor 
```

### bottomCenter

``` swift
var bottomCenter: POVoid 
```

### bottomRightToAnchor

``` swift
var bottomRightToAnchor: POAnchor 
```

### bottomRight

``` swift
var bottomRight: POVoid 
```

### bottomEndToAnchor

``` swift
var bottomEndToAnchor: POAnchor 
```

### bottomEnd

``` swift
var bottomEnd: POVoid 
```

### POView

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POView = (_ view: UIView) -> PinLayoutObjC?
```

</dd>
</dl>

### POViews

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POViews = (_ views: [UIView]) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewHAligned

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POViewHAligned = (_ view: UIView, _ aligned: HorizontalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewsHAligned

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POViewsHAligned = (_ views: [UIView], _ aligned: HorizontalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewVAligned

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POViewVAligned = (_ view: UIView, _ aligned: VerticalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewsVAligned

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
typealias POViewsVAligned = (_ views: [UIView], _ aligned: VerticalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POView

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POView = (_ view: NSView) -> PinLayoutObjC?
```

</dd>
</dl>

### POViews

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POViews = (_ views: [NSView]) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewHAligned

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POViewHAligned = (_ view: NSView, _ aligned: HorizontalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewsHAligned

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POViewsHAligned = (_ views: [NSView], _ aligned: HorizontalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewVAligned

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POViewVAligned = (_ view: NSView, _ aligned: VerticalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### POViewsVAligned

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
typealias POViewsVAligned = (_ views: [NSView], _ aligned: VerticalAlign) -> PinLayoutObjC?
```

</dd>
</dl>

### aboveOf

``` swift
var aboveOf: POView 
```

### aboveOfViews

``` swift
var aboveOfViews: POViews 
```

### aboveOfAligned

``` swift
var aboveOfAligned: POViewHAligned 
```

### aboveOfViewsAligned

``` swift
var aboveOfViewsAligned: POViewsHAligned 
```

### belowOf

``` swift
var belowOf: POView 
```

### belowOfViews

``` swift
var belowOfViews: POViews 
```

### belowOfAligned

``` swift
var belowOfAligned: POViewHAligned 
```

### belowOfViewsAligned

``` swift
var belowOfViewsAligned: POViewsHAligned 
```

### leftOf

``` swift
var leftOf: POView 
```

### leftOfViews

``` swift
var leftOfViews: POViews 
```

### leftOfAligned

``` swift
var leftOfAligned: POViewVAligned 
```

### leftOfViewsAligned

``` swift
var leftOfViewsAligned: POViewsVAligned 
```

### rightOf

``` swift
var rightOf: POView 
```

### rightOfViews

``` swift
var rightOfViews: POViews 
```

### rightOfAligned

``` swift
var rightOfAligned: POViewVAligned 
```

### rightOfViewsAligned

``` swift
var rightOfViewsAligned: POViewsVAligned 
```

### beforeOf

``` swift
var beforeOf: POView 
```

### beforeOfViews

``` swift
var beforeOfViews: POViews 
```

### beforeOfAligned

``` swift
var beforeOfAligned: POViewVAligned 
```

### beforeOfViewsAligned

``` swift
var beforeOfViewsAligned: POViewsVAligned 
```

### afterOf

``` swift
var afterOf: POView 
```

### afterOfViews

``` swift
var afterOfViews: POViews 
```

### afterOfAligned

``` swift
var afterOfAligned: POViewVAligned 
```

### afterOfViewsAligned

``` swift
var afterOfViewsAligned: POViewsVAligned 
```

### justify

``` swift
var justify: POHAlign 
```

### align

``` swift
var align: POVAlign 
```

### width

``` swift
var width: POValue 
```

### widthPercent

``` swift
var widthPercent: POValue 
```

### widthOf

``` swift
var widthOf: POView 
```

### minWidth

``` swift
var minWidth: POValue 
```

### minWidthPercent

``` swift
var minWidthPercent: POValue 
```

### maxWidth

``` swift
var maxWidth: POValue 
```

### maxWidthPercent

``` swift
var maxWidthPercent: POValue 
```

### height

``` swift
var height: POValue 
```

### heightPercent

``` swift
var heightPercent: POValue 
```

### heightOf

``` swift
var heightOf: POView 
```

### minHeight

``` swift
var minHeight: POValue 
```

### minHeightPercent

``` swift
var minHeightPercent: POValue 
```

### maxHeight

``` swift
var maxHeight: POValue 
```

### maxHeightPercent

``` swift
var maxHeightPercent: POValue 
```

### size

``` swift
var size: POSize 
```

### sizeLength

``` swift
var sizeLength: POValue 
```

### sizePercent

``` swift
var sizePercent: POValue 
```

### sizeOf

``` swift
var sizeOf: POView
```

### wrapContent

``` swift
var wrapContent: POVoid 
```

### wrapContentPadding

``` swift
var wrapContentPadding: POValue 
```

### wrapContentInsets

``` swift
var wrapContentInsets: POEdgeInsets 
```

### wrapContentType

``` swift
var wrapContentType: POWrapType 
```

### wrapContentTypePadding

``` swift
var wrapContentTypePadding: POWrapTypePadding 
```

### wrapContentTypeInsets

``` swift
var wrapContentTypeInsets: POWrapTypeInsets 
```

### aspectRatioValue

Set the view aspect ratio.

``` swift
var aspectRatioValue: POValue 
```

AspectRatio is applied only if a single dimension (either width or height) can be determined,
in that case the aspect ratio will be used to compute the other dimension.

  - AspectRatio is defined as the ratio between the width and the height (width / height).

  - An aspect ratio of 2 means the width is twice the size of the height.

  - AspectRatio respects the min (minWidth/minHeight) and the max (maxWidth/maxHeight)
    dimensions of an item.

### aspectRatioOf

Set the view aspect ratio using another UIView's aspect ratio.

``` swift
var aspectRatioOf: POView 
```

AspectRatio is applied only if a single dimension (either width or height) can be determined,
in that case the aspect ratio will be used to compute the other dimension.

  - AspectRatio is defined as the ratio between the width and the height (width / height).

  - AspectRatio respects the min (minWidth/minHeight) and the max (maxWidth/maxHeight)
    dimensions of an item.

### aspectRatio

<dl>
<dt><code>os(iOS) || os(tvOS)</code></dt>
<dd>

``` swift
var aspectRatio: POVoid 
```

</dd>
</dl>

### sizeToFit

``` swift
var sizeToFit: POVoid 
```

### sizeToFitType

``` swift
var sizeToFitType: POFitType 
```

### marginTop

Set the top margin.

``` swift
var marginTop: POValue 
```

### marginLeft

Set the left margin.

``` swift
var marginLeft: POValue 
```

### marginBottom

Set the bottom margin.

``` swift
var marginBottom: POValue 
```

### marginRight

Set the right margin.

``` swift
var marginRight: POValue 
```

### marginStart

Set the start margin.

``` swift
var marginStart: POValue 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, start margin specify the **left** margin.

  - In RTL direction, start margin specify the **right** margin.

### marginEnd

Set the end margin.

``` swift
var marginEnd: POValue 
```

Depends on the value of `Pin.layoutDirection(...)`:

  - In LTR direction, end margin specify the **right** margin.

  - In RTL direction, end margin specify the **left** margin.

### marginHorizontal

Set the left, right, start and end margins to the specified value.

``` swift
var marginHorizontal: POValue 
```

### marginVertical

Set the top and bottom margins to the specified value.

``` swift
var marginVertical: POValue 
```

### marginInsets

Set all margins using UIEdgeInsets.
This method is particularly useful to set all margins using iOS 11 `UIView.safeAreaInsets`.

``` swift
var marginInsets: POEdgeInsets 
```

### margin

Set margins using NSDirectionalEdgeInsets.
This method is particularly to set all margins using iOS 11 `UIView.directionalLayoutMargins`.

``` swift
var margin: POValue 
```

Available only on iOS 11 and higher.

Set all margins to the specified value.

### marginVH

Set individually vertical margins (top, bottom) and horizontal margins (left, right, start, end).

``` swift
var marginVH: (_ vertical: CGFloat, _ horizontal: CGFloat) -> PinLayoutObjC? 
```

### marginTHB

Set individually top, horizontal margins and bottom margin.

``` swift
var marginTHB: (_ top: CGFloat, _ horizontal: CGFloat, _ bottom: CGFloat) -> PinLayoutObjC? 
```

### marginTLBR

Set individually top, left, bottom and right margins.

``` swift
var marginTLBR: (_ top: CGFloat, _ left: CGFloat, _ bottom: CGFloat, _ right: CGFloat) -> PinLayoutObjC? 
```

### pinEdges

Normally if only either left or right has been specified, PinLayout will MOVE the view to apply left or right margins.
This is also true even if the width has been set.
Calling pinEdges() will force PinLayout to pin the four edges and then apply left and/or right margins, and this without
moving the view.

``` swift
var pinEdges: POVoid 
```

#### Returns

PinLayout
