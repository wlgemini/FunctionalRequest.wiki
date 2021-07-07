#### Module
all modification will take effect within there module

#### Session create:
create only once, before Request start
```swift
// URLSessionConfiguration只有在req开始之前，修改才生效。req之后再就改不了，但可以访问。
@Modify.Session(\.configuration)
let configuration: URLSessionConfiguration

@Modify.Session(\.delegate)
let delegate: SessionDelegate

@Modify.Session(\.serverTrustManager)
let serverTrustManager: ServerTrustManager?
```


#### Config Request
```swift
// Request
@Modify.Request(\.base)
var base = "httpbin.com"

@Modify.Request(\.encoding)
var encoding = URLEncoding.default


// DataRequest
@Modify.DataRequest(\.base)
var base = "httpin.com"

@Modify.DataRequest(\.encoding)
var encoding = URLEncoding.default


// DataStreamRequest
@Modify.DataStreamRequest(\.base)
var base = "httpin.com"

@Modify.DataStreamRequest(\.encoding)
var encoding = URLEncoding.default


// DownloadRequest
@Modify.DownloadRequest(\.base)
var base = "httpin.com"

@Modify.DownloadRequest(\.encoding)
var encoding = URLEncoding.default


// UploadRequest
@Modify.UploadRequest(\.base)
var base = "httpbin.com"

@Modify.UploadRequest(\.encoding)
var encoding = URLEncoding.default
```


#### Config Response
```swift
@Modify.DataResponse(\.queue)
let queue = .main
```


#### Define Req
```swift
let dataReq = GET<T, U>("httpbin.com")
let dataUpload = POST<T, U>("httpbin.com")
```


#### Modify & Make Req 
```swift
dataReq
    .redirect(using: redirector)
    .mock(using: "mock.com")
    .req()

dataUpload
    .redirect(using: redirector)
    .mock(using: "mock.com")
    .upload()
```


#### `@Task`
```swift
@Task(API.dataReq)
let dataReq

$dataReq.isAutoCancel = false
$dataReq.cancel()
```