# GIFAnimatedImage

Represents the decoding for a GIF image. This class extracts frames from an `imageSource`, then
hold the images for later use.

``` swift
public class GIFAnimatedImage 
```

## Methods

### `getFrameDuration(from:)`

Calculates frame duration for a gif frame out of the kCGImagePropertyGIFDictionary dictionary.

``` swift
public static func getFrameDuration(from gifInfo: [String: Any]?) -> TimeInterval 
```

### `getFrameDuration(from:at:)`

Calculates frame duration at a specific index for a gif from an `imageSource`.

``` swift
public static func getFrameDuration(from imageSource: CGImageSource, at index: Int) -> TimeInterval 
```
