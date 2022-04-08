The purpose of this document is to list all of the errors, warnings that Agora UIKit may produce, and some common troubleshooting for this package.

# Agora UIKit Error Types


| Error Type                                                   | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [AgoraVideoViewer.PermissionError](https://agoraio-community.github.io/iOS-UIKit/documentation/agorauikit_ios/agoravideoviewer/permissionerror/) | This error can occur when the user has not given permissions to devices such as the camera or microphone. Also check your Info.plist to make sure the relevant permissions have been added to your application's Info.plist |
| [AgoraVideoViewer.TokenError](https://agoraio-community.github.io/iOS-UIKit/documentation/agorauikit_ios/agoravideoviewer/tokenerror) | This error occurs whenever there is an issue fetching a token from a provided [tokenURL](https://agoraio-community.github.io/iOS-UIKit/documentation/agorauikit_ios/agorasettings/tokenurl). A common reason for this could be that the token URL provided has a "/" at the end, the token server is down, or a different token server than expected is being used. |
| [AgoraRtmController.TokenError](https://agoraio-community.github.io/iOS-UIKit/documentation/agorauikit_ios/agorartmcontroller/tokenerror/) | Similar to [AgoraVideoViewer.TokenError](https://agoraio-community.github.io/iOS-UIKit/documentation/agorauikit_ios/agoravideoviewer/tokenerror), this will also occur when there is an issue fetching a token from your provided token server URL. |

# Error Logging

All other errors will be printed to the console in the format: `[AgoraVideoViewer LOG_LEVEL]: Example Message")`

The LOG_LEVEL value will be one of "ERROR", "WARNING", "DEBUG" or "INFO". By default, only "WARNING" and "ERROR" values will appear; this can be changed by setting the static property `AgoraVideoViewer.printLevel` to an alternative enum value.

# Common Issues

## Importing the Library

Since version `1.8.0` Agora UIKit is now made up of more than one library. This means that you can now just use parts of Agora UIKit, this reduces your app size but also means there's an extra click when installing the library.

Make sure both of these checkmarks are selected before proceeding to the next step.

<img width="512" alt="agora-uikit-dependencies" src="https://user-images.githubusercontent.com/5754073/162416294-8bdff204-f649-4414-bbd0-423e7c9cd661.png">

---

Alternatively, if you have already included the package and are still seeing an issue with missing imports:
Head to your App's target, Build Phases, and add the two libraries (AgoraUIKit and AgoraRtmControl) to "Link Binary With Libraries".

<img width="512" alt="agora-uikit-link-libraries" src="https://user-images.githubusercontent.com/5754073/162416911-5cb1ebb6-8e9a-4b37-98d4-780c8568866e.png">

## App Crashing

If your app is crashing, the most common issue when making a video calling application is that the privacy settings have not yet been added to your Info.plist.