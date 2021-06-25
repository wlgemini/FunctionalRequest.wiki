#### Session create:
create only once, before Request start
```swift
@Modify.Session
let session: Session?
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

