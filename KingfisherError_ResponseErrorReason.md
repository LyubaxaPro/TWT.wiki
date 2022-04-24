# KingfisherError.ResponseErrorReason

Represents the error reason during networking response phase.

``` swift
public enum ResponseErrorReason 
```

  - invalidURLResponse: The response is not a valid URL response. Code 2001.

  - invalidHTTPStatusCode: The response contains an invalid HTTP status code. Code 2002.

  - URLSessionError: An error happens in the system URL session. Code 2003.

  - dataModifyingFailed: Data modifying fails on returning a valid data. Code 2004.

  - noURLResponse: The task is done but no URL response found. Code 2005.

## Enumeration Cases

### `invalidURLResponse`

The response is not a valid URL response. Code 2001.

``` swift
case invalidURLResponse(response: URLResponse)
```

  - response: The received invalid URL response.
    The response is expected to be an HTTP response, but it is not.

### `invalidHTTPStatusCode`

The response contains an invalid HTTP status code. Code 2002.

``` swift
case invalidHTTPStatusCode(response: HTTPURLResponse)
```

> 

  - response: The received response.

### `URLSessionError`

An error happens in the system URL session. Code 2003.

``` swift
case URLSessionError(error: Error)
```

  - error: The underlying URLSession error object.

### `dataModifyingFailed`

Data modifying fails on returning a valid data. Code 2004.

``` swift
case dataModifyingFailed(task: SessionDataTask)
```

  - task: The failed task.

### `noURLResponse`

The task is done but no URL response found. Code 2005.

``` swift
case noURLResponse(task: SessionDataTask)
```

  - task: The failed task.
