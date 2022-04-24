# SessionDelegate

``` swift
@objc(KFSessionDelegate) // Fix for ObjC header name conflicting. https://github.com/onevcat/Kingfisher/issues/1530
open class SessionDelegate: NSObject 
```

## Inheritance

`NSObject`, `URLSessionDataDelegate`

## Methods

### `urlSession(_:dataTask:didReceive:completionHandler:)`

``` swift
open func urlSession(
        _ session: URLSession,
        dataTask: URLSessionDataTask,
        didReceive response: URLResponse,
        completionHandler: @escaping (URLSession.ResponseDisposition) -> Void)
```

### `urlSession(_:dataTask:didReceive:)`

``` swift
open func urlSession(_ session: URLSession, dataTask: URLSessionDataTask, didReceive data: Data) 
```

### `urlSession(_:task:didCompleteWithError:)`

``` swift
open func urlSession(_ session: URLSession, task: URLSessionTask, didCompleteWithError error: Error?) 
```

### `urlSession(_:didReceive:completionHandler:)`

``` swift
open func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

### `urlSession(_:task:didReceive:completionHandler:)`

``` swift
open func urlSession(
        _ session: URLSession,
        task: URLSessionTask,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

### `urlSession(_:task:willPerformHTTPRedirection:newRequest:completionHandler:)`

``` swift
open func urlSession(
        _ session: URLSession,
        task: URLSessionTask,
        willPerformHTTPRedirection response: HTTPURLResponse,
        newRequest request: URLRequest,
        completionHandler: @escaping (URLRequest?) -> Void)
```
