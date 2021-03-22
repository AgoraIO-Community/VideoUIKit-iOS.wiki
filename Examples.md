# Initialising

These three examples show a full ViewController that creates an instance of AgoraVideoViewer, and connects to a channel named "test".

## UIKit

```swift
import UIKit
import AgoraUIKit_iOS
class ViewController: UIViewController {
  var agoraView: AgoraVideoViewer!
  override func viewDidLoad() {
    super.viewDidLoad()
    self.agoraView = AgoraVideoViewer(
      connectionData: AgoraConnectionData(
        appId: <#Agora App ID#>,
        appToken: <#Agora Token or nil#>
      )
    )
    // frame the view
    self.view.addSubview(agoraView)
    agoraView.frame = self.view.bounds
    agoraView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
    // Set the layout style (default .grid)
    agoraView.style = .grid // or .floating
    // join the channel "test"
    agoraView.join(channel: "test", as: .broadcaster)
  }
}
```

## SwiftUI

```swift
import SwiftUI
import AgoraUIKit_iOS
struct ContentView: View {
  @State private var connectedToChannel = false
  var agview: AgoraViewer {
    let agoraView = AgoraViewer(
      connectionData: AgoraConnectionData(
        appId: <#Agora App ID#>
      ),
      style: .floating
    )
    agoraView.join(channel: "test", with: <#Agora Token#>, as: .broadcaster)
  }
  var body: some View {
    agview
  }
}
```

## AppKit

```swift
import Cocoa
import AgoraUIKit_macOS
class ViewController: NSViewController {
  var agoraView: AgoraVideoViewer!
  override func viewDidLoad() {
    super.viewDidLoad()
    self.agoraView = AgoraVideoViewer(
      connectionData: AgoraConnectionData(
        appId: <#Agora App ID#>
      ),
      style: .floating,
    )
    // Method provided with the library to fill
    // a UIView or NSView with the AgoraVideoViewer
    agoraView.fills(view: self.view)
    // join the channel "test"
    agoraView.join(channel: "test", with: <#Agora Token#>, as: .broadcaster)
    // Optionally the application window to a specific size
    self.view.setFrameSize(NSSize(width: 1440, height: 790))
  }
}
```

# Setting custom properties

The way to assign any of the properties is the same across iOS and macOS.
This is an example of a few properties being assigned, and then applied to Agora

```swift
var agSettings = AgoraSettings()
agSettings.colors.micFlag = .red
agSettings.enabledButtons = [.cameraButton, .micButton, .screenShareButton]
agSettings.tokenURL = "https://example.com/agoraToken"
agSettings.lowBitrateParam = """
  { "che.video.lowBitRateStreamParameter": {
    "width":160,"height":120,"frameRate":5,"bitRate":45
  }}
"""

let agoraView = AgoraVideoViewer(
  connectionData: AgoraConnectionData(
    appId: <#Agora App ID#>
  ),
  agoraSettings: agSettings
)
```
