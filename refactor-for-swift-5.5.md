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


#### Call as Function
```swift
let dataReq = GET<T, U>("httpbin.com")
dataReq.req()

let dataUpload = POST<T, U>("httpbin.com")
dataUpload.upload()
```

