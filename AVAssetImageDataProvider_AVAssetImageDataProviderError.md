# AVAssetImageDataProvider.AVAssetImageDataProviderError

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

The possible error might be caused by the `AVAssetImageDataProvider`.

``` swift
public enum AVAssetImageDataProviderError: Error 
```

  - userCancelled: The data provider process is cancelled.

  - invalidImage: The retrieved image is invalid.

</dd>
</dl>

## Inheritance

`Error`

## Enumeration Cases

### `userCancelled`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

``` swift
case userCancelled
```

</dd>
</dl>

### `invalidImage`

<dl>
<dt><code>!os(watchOS)</code></dt>
<dd>

``` swift
case invalidImage(_ image: CGImage?)
```

</dd>
</dl>
