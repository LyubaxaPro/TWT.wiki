# KingfisherError

Represents all the errors which can happen in Kingfisher framework.
Kingfisher related methods always throw a `KingfisherError` or invoke the callback with `KingfisherError`
as its error type. To handle errors from Kingfisher, you switch over the error to get a reason catalog,
then switch over the reason to know error detail.

``` swift
public enum KingfisherError: Error 
```

## Inheritance

`CustomNSError`, `Error`, `LocalizedError`

## Enumeration Cases

### `requestError`

Represents the error reason during networking request phase.

``` swift
case requestError(reason: RequestErrorReason)
```

### `responseError`

Represents the error reason during networking response phase.

``` swift
case responseError(reason: ResponseErrorReason)
```

### `cacheError`

Represents the error reason during Kingfisher caching system.

``` swift
case cacheError(reason: CacheErrorReason)
```

### `processorError`

Represents the error reason during image processing phase.

``` swift
case processorError(reason: ProcessorErrorReason)
```

### `imageSettingError`

Represents the error reason during image setting in a view related class.

``` swift
case imageSettingError(reason: ImageSettingErrorReason)
```

## Properties

### `isTaskCancelled`

Helper property to check whether this error is a `RequestErrorReason.taskCancelled` or not.

``` swift
public var isTaskCancelled: Bool 
```

### `isInvalidResponseStatusCode`

``` swift
public var isInvalidResponseStatusCode: Bool 
```

### `isNotCurrentTask`

Helper property to check whether this error is a `ImageSettingErrorReason.notCurrentSourceTask` or not.
When a new image setting task starts while the old one is still running, the new task identifier will be
set and the old one is overwritten. A `.notCurrentSourceTask` error will be raised when the old task finishes
to let you know the setting process finishes with a certain result, but the image view or button is not set.

``` swift
public var isNotCurrentTask: Bool 
```

### `errorDescription`

A localized message describing what error occurred.

``` swift
public var errorDescription: String? 
```

### `domain`

The error domain of `KingfisherError`. All errors from Kingfisher is under this domain.

``` swift
public static let domain = "com.onevcat.Kingfisher.Error"
```

### `errorCode`

The error code within the given domain.

``` swift
public var errorCode: Int 
```

## Methods

### `isInvalidResponseStatusCode(_:)`

Helper method to check whether this error is a `ResponseErrorReason.invalidHTTPStatusCode` and the
associated value is a given status code.

``` swift
public func isInvalidResponseStatusCode(_ code: Int) -> Bool 
```

#### Parameters

  - code: The given status code.

#### Returns

If `self` is a `ResponseErrorReason.invalidHTTPStatusCode` error and its status code equals to `code`, `true` is returned. Otherwise, `false`.
