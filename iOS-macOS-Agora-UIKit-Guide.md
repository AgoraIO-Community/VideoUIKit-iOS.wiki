# iOS and macOS Video Streaming Application with a Few Lines of Code

> Agora UIKit Makes Video Streaming Easier Than Ever

When setting up your own streaming application with Agora, a few technical steps might slow you down. Now with Agora UIKit for iOS and macOS you can create an application as easily as placing a UIView, NSView or SwiftUI View.

[**AgoraIO-Community/iOS-UIKit**
*Instantly integrate Agora in your own application or prototype using iOS or macOS. Device Either an iOS device with…*github.com](https://github.com/AgoraIO-Community/iOS-UIKit)

![img](https://cdn-images-1.medium.com/max/800/1*KubR_dScKgK33lz1PNakvA.jpeg)

---

- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Adding Video Streaming](#adding-video-streaming)
  * [iOS UIKit](#ios-uikit)
  * [iOS SwiftUI](#ios-swiftui)
  * [macOS AppKit](#macos-appkit)
- [Default Functionality](#default-functionality)
- [Basic Customising with AgoraSettings](#basic-customising-with-agorasettings)
  * [Positioning Elements](#positioning-elements)
  * [Colors](#colors)
  * [Choosing the Button Set](#choosing-the-button-set)
  * [Video Settings](#video-settings)
  * [Token Fetching](#token-fetching)
- [Advanced Customisation of AgoraVideoViewer](#advanced-customisation)
  * [Adding More Buttons with AgoraVideoViewerDelegate](#adding-more-buttons-with-agoravideoviewerdelegate)
  * [Custom Stream Layouts](#custom-stream-layouts)
* [AgoraSingleVideoView](#agorasinglevideoview)
- [Summary](#summary)
- [Other Resources](#other-resources)

## Prerequisites

- An Agora developer account (see [How To Get Started with Agora](https://www.agora.io/en/blog/how-to-get-started-with-agora?utm_source=medium&utm_medium=blog&utm_campaign=ios-uikit-guide))
- Xcode 11.0 or later
- iOS device with minimum iOS 13.0, or macOS minimum 10.14
- A basic understanding of iOS development
- CocoaPods

## Setup <a name="setup"></a>
Agora iOS macOS UIKit supports both Swift PM and CocoaPods dependency managers.
---
### Swift Package Manager (Recommended, iOS Only)

Add the URL of this repository to your Xcode 11+ Project.

Go to File > Swift Packages > Add Package Dependency, and paste in this link:

`https://github.com/AgoraIO-Community/iOS-UIKit`

If you are using the developer preview, add `4.0.0-preview` in the version box there, otherwise use a version from `1.0.0` up to `2.0.0`.

If you have issues installing the Swift Package:

In Xcode's File menu, select 'Swift Packages' and then 'Reset Package Caches'.
---
### CocoaPods

Create an iOS or macOS project in Xcode, and then install the CocoaPod [AgoraUIKit_iOS](https://cocoapods.org/pods/AgoraUIKit_iOS) or [AgoraUIKit_macOS](https://cocoapods.org/pods/AgoraUIKit_macOS). Your Podfile should look like this:

```ruby
target 'Agora-UIKit-Project' do
  # Uncomment the next line if you want to install for iOS
  # pod 'AgoraUIKit_iOS', '~> 1.3'
  # Uncomment the next line if you want to install for macOS
  # pod 'AgoraUIKit_macOS', '~> 1.3'
end
```

> The latest AgoraUIKit release at the time of writing this post is v1.3.2

Run `pod init`, and open the .xcworkspace file to get started.

## Adding Video Streaming <a name="adding-video-streaming"></a>

### iOS UIKit <a name="ios-uikit"></a>

Adding an AgoraVideoViewer to your ViewController should look like this:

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

![img](https://cdn-images-1.medium.com/max/800/1*jep5REu1Av405xFHUj6yug.jpeg)
> Grid layout on the left, floating layout on the right

### iOS SwiftUI <a name="ios-swiftui"></a>

If you opt to make a SwiftUI app, adding an AgoraViewer to your view looks like this:

```swift
import SwiftUI
import AgoraUIKit_iOS
struct ContentView: View {
  @State private var connectedToChannel = false
  var agview: AgoraViewer {
    let agoraView = AgoraViewer(
      connectionData: AgoraConnectionData(
        appId: <#Agora App ID#>,
        appToken: <#Agora Token or nil#>
      ),
      style: .floating
    )
    agoraView.join(channel: "test", with: nil, as: .broadcaster)
  }
  var body: some View {
    agview
  }
}
```

> For the SwiftUI app, you may need to handle microphone and camera permission pop-ups manually. See the SwiftUI example project included with the Agora UIKit repository for an example.

The SwiftUI app makes a very similar view to that found in the previous example.

### macOS AppKit <a name="macos-appkit"></a>

The macOS app setup is very similar to the first example found above. A minimal example app looks like this:

```swift
import Cocoa
import AgoraUIKit_macOS
class ViewController: NSViewController {
  var agoraView: AgoraVideoViewer!
  override func viewDidLoad() {
    super.viewDidLoad()
    self.agoraView = AgoraVideoViewer(
      connectionData: AgoraConnectionData(
        appId: "cff7258e55c24d0f99bbf93d10367d5f",
        appToken: nil
      ),
      style: .floating,
    )
    // Method provided with the library to fill
    // a UIView or NSView with the AgoraVideoViewer
    agoraView.fills(view: self.view)
    // join the channel "test"
    agoraView.join(channel: "test", as: .broadcaster)
    // Optionally the application window to a specific size
    self.view.setFrameSize(NSSize(width: 1440, height: 790))
  }
}
```

The layouts are also the same, with a choice of grid or floating:

![img](https://cdn-images-1.medium.com/max/800/1*1BaH0j7M4DAoD2SQAR_Yjg.jpeg)
> Agora UIKit grid layout

![img](https://cdn-images-1.medium.com/max/800/1*nq5iH7xvIULh5v9Uu5ECLA.jpeg)
> Agora UIKit floating layout

## Default Functionality <a name="default-functionality"></a>

By default, Agora UIKit includes the following functionality before any customising:

- Automatically layout all video streams
- Displaying the active speaker in the larger display in the floating layout
- Allowing you to pin any stream to the larger display in the floating layout
- Buttons for disabling camera or microphone, beautify filter, share screen (macOS only) and switch cameras (iOS only).
- Icon for signalling the local or remote streamer’s microphone is disabled
- Automatically subscribing to high- or low-quality video streams, depending on the size of views
- Multiple layouts, including floating, grid, collection (which displays only the scrolling collection of streams), and custom (example of custom below)

## Basic Customising with AgoraSettings <a name="basic-customising-with-agorasettings"></a>

A few basic and more advanced features in this library make it customisable for your needs. And there’s a growing list of things to customise using AgoraSettings. The entire class definition can be found [here](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html).

### Positioning Elements <a name="positioning-elements"></a>

The position of the collection view of all the streamers when using floating layout and the collection of buttons (such as mute microphone and beautify) can be moved around with [`floatPosition`](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV13floatPositionAC0F0Ovp) and [`buttonPosition`](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV14buttonPositionAC0F0Ovp), respectively. You have the choice of top, right, bottom and left for this enumeration. `floatPosition` defaults to the top, and `buttonPosition` defaults to the bottom.

### Colors <a name="colors"></a>

There aren’t many elements where you can choose the color in this library yet--only the mute icon flag, which defaults to blue. It can be changed like this:

```swift
var agSettings = AgoraSettings()
agSettings.colors.micFlag = .red
```

### Choosing the Button Set <a name="choosing-the-button-set"></a>

By default, all the buttons are added (with the flip camera button available only on iOS and share screen available only on macOS). The set of buttons is created using the parameter [enabledButtons](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV14enabledButtonsAC07BuiltinF0Vvp). enabledButtons is an OptionSet, a type that is explained by NSHipster [here](https://nshipster.com/optionset/).

If you want to show only the button to enable and disable the camera, you could set enabledButtons like this:

```swift
var agSettings = AgoraSettings()
agSettings.enabledButtons = .cameraButton
```

Or if you want to show the camera button, microphone, and share screen (macOS only):

```swift
var agSettings = AgoraSettings()
agSettings.enabledButtons = [
  .cameraButton, .micButton, .screenShareButton
]
```

Then apply these settings using the AgoraVideoViewer initialiser:

```swift
let agoraView = AgoraVideoViewer(
  connectionData: AgoraConnectionData(
    appId: "cff7258e55c24d0f99bbf93d10367d5f",
    appToken: nil
  ),
  agoraSettings: agSettings
)
```

In the [Advanced Customisation](#advanced-customisation) section below you see how to add your own custom button.

### Video Settings <a name="video-settings"/>

You can find a few parameters in AgoraSettings to change the way the video stream looks.

AgoraSettings.videoRenderMode lets you choose the AgoraVideoRenderMode for all the videos rendered on your local device, with a choice between fill, fit, and hidden. See Agora’s full documentation on AgoraVideoRenderMode [here](https://docs.agora.io/en/Video/API Reference/oc/Constants/AgoraVideoRenderMode.html).

[AgoraSettings.videoConfiguration](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV18videoConfigurationSo0a12VideoEncoderF0Cvp) lets you add your own AgoraVideoEncoderConfiguration, with options of size, frame rate, bitrate, orientation and more. See Agora’s full documentation for AgoraVideoEncoderConfiguration [here](https://docs.agora.io/en/Video/API Reference/oc/Classes/AgoraVideoEncoderConfiguration.html).

You can also customise settings for dual-stream mode in several ways. By default, a session created with AgoraVideoViewer enables dual-stream mode and adopts a default low-bitrate parameter identical to the one shown in the below example. This can be customised by setting [AgoraSettings.lowBitRateStream](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV16lowBitRateStreamSSSgvp), like this:

```swift
var agSettings = AgoraSettings()
agSettings.lowBitrateParam = """
  { "che.video.lowBitRateStreamParameter": {
    "width":160,"height":120,"frameRate":5,"bitRate":45
  }}
"""
```

To better understand this setting, the following post talks in depth about dual-stream mode and the low-bitrate stream parameter:

[**Video for Multiple Users**
*In a video call or interactive video streaming scenario, if multiple users publish video streams at the same time, user…*docs.agora.io](https://docs.agora.io/en/Video/multi_user_video?platform=iOS)

With AgoraVideoViewers, all videos in the floating view collection are subscribed to the low-bitrate stream until they move to the main view or the layout changes to grid mode. The grid mode may also subscribe to the low-bitrate stream if the number of videos in the grid passes the threshold value, found in [AgoraSettings.gridThresholdHighBitrate](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV24gridThresholdHighBitrateSivp).

This value can be set to any integer. The default value is 4. This means that if 5 videos are shown in the grid view, then they are all subscribed to the low-bitrate feed.

Subscribing to the low-bitrate mode is important for a couple of reasons: It reduces the bandwidth used by all users subscribed to the feed, and it can help avoid using more minutes on your Agora account by reaching a higher streaming band.

### Token Fetching <a name="token-fetching"/>

The final parameter currently in this library is [AgoraSettings.tokenURL](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV8tokenURLSSSgvp). This property is an optional string that can be used to automatically fetch a new access token for the channel if the provided token has expired or is due to expire soon.

The functionality for requesting a new token expects the token to follow the URL scheme in the Golang token server found on GitHub: [AgoraIO-Community/agora-token-service](https://github.com/AgoraIO-Community/agora-token-service).

To set up this property, you can add to following code, replacing the localhost address with the URL path to your own token server:

```swift
var agSettings = AgoraSettings()
agSettings.tokenURL = "http://localhost:8080"
```

This feature can be triggered when calling the `join` method on your AgoraVideoViewer, like this:

```swift
agoraView.join(
  channel: "test", as: .broadcaster, fetchToken: true
)
```

Any attempt to fetch a new token only will only be triggered if a tokenURL is provided in the AgoraSettings for this AgoraVideoViewer object.

## Advanced Customisation of AgoraVideoViewer <a name="advanced-customisation"/>

### Adding More Buttons with AgoraVideoViewerDelegate <a name="adding-more-buttons-with-agoravideoviewerdelegate"/>

You may want to add your own buttons to the [enabledButtons](https://agoraio-community.github.io/iOS-UIKit/Structs/AgoraSettings.html#/s:14AgoraUIKit_iOS0A8SettingsV14enabledButtonsAC07BuiltinF0Vvp). You can use the delegate method extraButtons for that. To use extraButtons, you must set a delegate to the AgoraVideoViewer. Thereis a parameter for this in the AgoraVideoViewer initialiser.

An example implementation of extraButtons might look like this:

```swift
func extraButtons() -> [UIButton] {
  let button = UIButton()
  button.setImage(UIImage(
    systemName: "bolt.fill",
    withConfiguration: UIImage.SymbolConfiguration(scale: .large)
  ), for: .normal)
  return [button]
}
```

![img](https://cdn-images-1.medium.com/max/800/1*84APdFLX9XK36t3zagr-lQ.jpeg)

This code adds a button with the SF Symbol `bolt.fill`. It is added to the end of the button collection, adopting the same style as the other buttons in the collection.

You can add a bit of functionality to the button in the exact same way you would any other UIButton, by using addTarget:

```swift
extension ViewController: AgoraVideoViewerDelegate {
  func extraButtons() -> [UIButton] {
    let button = UIButton()
    button.setImage(UIImage(
      systemName: "bolt.fill",
      withConfiguration: UIImage.SymbolConfiguration(scale: .large)
    ), for: .normal)
    button.addTarget(
      self,
      action: #selector(self.clickedBolt),
      for: .touchUpInside
    )
    return [button]
  }
  @objc func clickedBolt(sender: UIButton) {
    print("zap!")
    sender.isSelected.toggle()
    sender.backgroundColor = sender.isSelected ?
      .systemYellow : .systemGray
  }
}
```

![img](https://cdn-images-1.medium.com/max/800/1*qQ_oFMO20ra_IXbYjDAnbQ.gif)

Since the buttons are being added to a set of existing buttons,I advise not to try to customise these buttons too much, to avoid the risk of the design falling apart. If you wish to add completely custom buttons, the best way is to add them on top of the AgoraVideoViewer object and set the enabledButtons setting to an empty set.

### Custom Stream Layouts <a name="custom-stream-layouts"/>

A choice between just two options may not satisfy all use cases, so you may want to create your own layout using the custom style option:

```swift
agoraView.style = .custom(
  customFunction: myLayout(viewer:videoViews:count:)
)
func myLayout(
  viewer: AgoraVideoViewer,
  videoViews: EnumeratedSequence<[UInt: AgoraSingleVideoView]>,
  count: Int
) {
  // custom layout
}
```

The layout method can do anything you like, including adding all the AgoraSingleVideoView objects into a separate list, to be shown in your own CollectionView. Here is an example of how the body of myLayout can be used to create something like the grid style:

{% gist https://gist.github.com/maxxfrazer/410cf77b12178fd0ebf04bbe63e1bd50 %}

## AgoraSingleVideoView <a name="agorasinglevideoview"/>

As well as displaying all the video views together, you may want to place and organise them independently, this is possible with AgoraSingleVideoView.

This is the same way that AgoraVideoViewer displays the boxes, but if you were to create the views yourself for a remote user, you can do so like this:

```swift
func rtcEngine(
    _ engine: AgoraRtcEngineKit,
    didJoinChannel channel: String,
    withUid uid: UInt, elapsed: Int
) {
    let remoteVideoView = AgoraSingleVideoView(
        uid: uid, micColor: .systemBlue
    )
    engine.setupRemoteVideo(remoteVideoView.canvas)

    // position the remoteVideoView in your scene...
}
```

I recommend keeping a way to reference each AgoraSingleVideoView by userID, in form of a dictionary for example: `[UInt: AgoraSingleVideoView]`. That way you can utilise all the features of the view, such as a signal that the user microphone has been muted, or camera turned off.

Here's an example of those features, wich `userVideoLookup` as a dictionary of userID to AgoraSingleVideoView:

```swift
extension ViewController: {
    func rtcEngine(
        _ engine: AgoraRtcEngineKit,
        remoteVideoStateChangedOfUid uid: UInt,
        state: AgoraVideoRemoteState,
        reason: AgoraVideoRemoteStateReason,
        elapsed: Int
    ) {
        // Hide/Show the video feed
        switch state {
        case .decoding:
            self.userVideoLookup[uid]?.videoMuted = false
        case .stopped:
            self.userVideoLookup[uid]?.videoMuted = true
        default: break
        }
    }
    
    func rtcEngine(
        _ engine: AgoraRtcEngineKit,
        remoteAudioStateChangedOfUid uid: UInt,
        state: AgoraAudioRemoteState,
        reason: AgoraAudioRemoteStateReason,
        elapsed: Int
    ) {
        // Hide/Show the muted microphone flag
        if state == .stopped || state == .starting {
            self.userVideoLookup[uid]?.audioMuted = state == .stopped
        }
    }
}
```

The documentation for AgoraSingleVideoView can be found [here](https://agoraio-community.github.io/iOS-UIKit/Classes/AgoraSingleVideoView.html).

## Summary <a name="summary" />

If there are features you think would be good to add to Agora UIKit for iOS or macOS that many users would benefit from, feel free to fork the repository and add a pull request. Or open an issue on the repository with the feature request.

The plan is to grow this library and have similar offerings across all supported platforms. There are already similar libraries for [ReactNative](https://github.com/AgoraIO-Community/ReactNative-UIKit) and [Android](https://github.com/AgoraIO-Community/Android-UIKit), so be sure to check those out.

## Other Resources <a name="other-resources" />

For more information about building applications using Agora.io SDKs, take a look at the [Agora Video Call Quickstart Guide](https://docs.agora.io/en/Video/start_call_ios?platform=iOS&utm_source=medium&utm_medium=blog&utm_campaign=real-time-messaging-video-dynamic-channels) and [Agora API Reference](https://docs.agora.io/en/Video/API Reference/oc/docs/headers/Agora-Objective-C-API-Overview.html?utm_source=medium&utm_medium=blog&utm_campaign=real-time-messaging-video-dynamic-channels).

I also invite you to [join the Agoira.io Developer Slack community](http://bit.ly/2IWexJQ).