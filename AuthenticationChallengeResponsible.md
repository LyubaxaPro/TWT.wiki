# AuthenticationChallengeResponsible

Protocol indicates that an authentication challenge could be handled.

``` swift
public protocol AuthenticationChallengeResponsible: AnyObject 
```

## Inheritance

`AnyObject`

## Default Implementations

### `downloader(_:didReceive:completionHandler:)`

``` swift
public func downloader(
        _ downloader: ImageDownloader,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

### `downloader(_:task:didReceive:completionHandler:)`

``` swift
public func downloader(
        _ downloader: ImageDownloader,
        task: URLSessionTask,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

## Requirements

### downloader(\_:​didReceive:​completionHandler:​)

Called when a session level authentication challenge is received.
This method provide a chance to handle and response to the authentication
challenge before downloading could start.

``` swift
func downloader(
        _ downloader: ImageDownloader,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

> 

#### Parameters

  - downloader: The downloader which receives this challenge.
  - challenge: An object that contains the request for authentication.
  - completionHandler: A handler that your delegate method must call.

### downloader(\_:​task:​didReceive:​completionHandler:​)

Called when a task level authentication challenge is received.
This method provide a chance to handle and response to the authentication
challenge before downloading could start.

``` swift
func downloader(
        _ downloader: ImageDownloader,
        task: URLSessionTask,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

#### Parameters

  - downloader: The downloader which receives this challenge.
  - task: The task whose request requires authentication.
  - challenge: An object that contains the request for authentication.
  - completionHandler: A handler that your delegate method must call.
