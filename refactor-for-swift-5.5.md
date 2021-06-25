#### Session create:
create only once, before Request start
```swift
@Modify.Session(\.configuration)
let configuration: URLSessionConfiguration

@Modify.Session(\.delegate)
let delegate: SessionDelegate

@Modify.Session(\.serverTrustManager)
let serverTrustManager: ServerTrustManager?

@Modify.Session(\.session)
let session: Session

$session.finalize() // auto finalize
```


#### Config Request
```swift
@Modify.Request(\.encoding)
var encoding = URLEncoding.default


@Modify.DataRequest(\.encoding)
var encoding = URLEncoding.default


@Modify.DataStreamRequest(\.encoding)
var encoding = URLEncoding.default


@Modify.DownloadRequest(\.encoding)
var encoding = URLEncoding.default


@Modify.UploadRequest(\.encoding)
var encoding = URLEncoding.default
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