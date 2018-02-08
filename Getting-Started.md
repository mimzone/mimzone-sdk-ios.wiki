
## Minimum requirements
- iOS 10.0+
- Xcode 9.0+
- Swift 4

## Adding the mim.zone SDK to your app

### Initializing the SDK

- Initialize SDK service inside your `ViewController`
```Swift
func initService() {
  miningService = SDK.shared
  miningService.setServiceDelegate(delegate: self)
  miningService.initialize(apiKey: "your_apiKey", secretData: "your_secretData", powerState: .battery, connType: .wireless)
}
```

- Inside your `ViewController` implement `ServiceDelegate` to listen for SDK events:
```Swift
extension YourViewController: ServiceDelegate {

  func onInitialized() {
    print("SDK service is initalized")
  }

  func onStarted() {
    print("Mining started")
  }

  func onFailed() {
    print("Mining failed")
  }

  func onCompleted(interrupted: Bool) {
    print("Mining stopped from \(interrupted ? "user" : "timer")")
  }

  func onProgress() {
  }
}
```

### Starting / Stopping the miner in your code

- Start miner
```Swift
func startMining() {
  guard miningService != nil && !miningService.isMining() else {
    return
  }

  do {
    try miningService.start(time: .minutes5)
    // or
    try miningService.start(time: .minutes5, miningLevel: .medium)
    // or
    try miningService.start(time: .minutes5, miningLevel: .low, powerState: .charging, connType: .any)
  } catch let error as SDKError {
    switch error {
    case .RuntimeError(let reason):
      print(reason)
    }
  } catch let error {
      print(error)
  }
}
```

- Stop miner
```Swift
func stopMining() {
  guard miningService != nil else {
    return
  }
  miningService.stop()
}
```

---
### Important
- Your copy of **mim.zone iOS SDK** should be added to your Project (*in Target **Embedded Binaries** section*):
- **mim.zone iOS SDK** has also dependencies on:
  - [Alamofire](https://github.com/Alamofire/Alamofire)
  - [CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift)
