# KF.RedirectPayload

Represents the detail information when a task redirect happens. It is wrapping necessary information for a
`ImageDownloadRedirectHandler`. See that protocol for more information.

``` swift
public struct RedirectPayload 
```

## Properties

### `task`

The related session data task when the redirect happens. It is
the current `SessionDataTask` which triggers this redirect.

``` swift
public let task: SessionDataTask
```

### `response`

The response received during redirection.

``` swift
public let response: HTTPURLResponse
```

### `newRequest`

The request for redirection which can be modified.

``` swift
public let newRequest: URLRequest
```

### `completionHandler`

A closure for being called with modified request.

``` swift
public let completionHandler: (URLRequest?) -> Void
```
