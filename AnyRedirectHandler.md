# AnyRedirectHandler

A wrapper for creating an `ImageDownloadRedirectHandler` easier.
This type conforms to `ImageDownloadRedirectHandler` and wraps a redirect request modify block.

``` swift
public struct AnyRedirectHandler: ImageDownloadRedirectHandler 
```

## Inheritance

[`ImageDownloadRedirectHandler`](./ImageDownloadRedirectHandler)

## Initializers

### `init(handle:)`

Creates a value of `ImageDownloadRedirectHandler` which runs `modify` block.

``` swift
public init(handle: @escaping (SessionDataTask, HTTPURLResponse, URLRequest, @escaping (URLRequest?) -> Void) -> Void) 
```

#### Parameters

  - modify: The request modifying block runs when a request modifying task comes.

## Methods

### `handleHTTPRedirection(for:response:newRequest:completionHandler:)`

``` swift
public func handleHTTPRedirection(
        for task: SessionDataTask,
        response: HTTPURLResponse,
        newRequest: URLRequest,
        completionHandler: @escaping (URLRequest?) -> Void)
```
