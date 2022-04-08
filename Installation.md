This page describes how to install Agora UIKit into your Xcode project. There are two main ways to install this library: Swift Package Manager and CococaPods.

## Swift Package Manager (SwiftPM/SPM)

Adding a package with SwiftPM is incredibly easy; everything you need is already integrated with Xcode.

To add dependencies, open your project in Xcode and do the following:

- Select File > Swift Packages > Add Package Dependency.
- Enter the GitHub URL for the package: https://github.com/AgoraIO-Community/iOS-UIKit.git
- Choose the package version (1.7.0 at the time of writing this)

Xcode will fetch the code for the specified release straight from GitHub, and any attached xcframeworks, which may take a couple of minutes.

<p align="center" >
  <img width="960px" src="https://user-images.githubusercontent.com/5754073/162401163-b6440ac4-5050-4fb2-a814-bfcfd45f957b.gif" />
<p/>

You can now import AgoraUIKit_iOS to your project and create your Agora application!

Check out Apple’s doc showing how to add Swift packages to your project:

https://developer.apple.com/documentation/swift_packages/adding_package_dependencies_to_your_app

## CocoaPods

First you will need to install CocoaPods on your machine. CocoaPods has their own guides for installation:

https://cocoapods.org

Once installed, go to the directory your of your Xcode project in terminal and enter `pod init`. This command creates the base `Podfile` for your application; if you already have a Podfile, ignore that step
Edit your Podfile by adding the following lines, depending on whether you want the iOS or macOS UIKit: AgoraUIKit_iOS or AgoraUIKit_macOS. Your Podfile should look like this:

```ruby
target 'Xcode-Project-Name' do
  # Uncomment the next line if you want to install for iOS
  # pod 'AgoraUIKit_iOS', '~> 1.7'

  # Uncomment the next line if you want to install for macOS
  # pod 'AgoraUIKit_macOS', '~> 1.7'
end
```

> The latest AgoraUIKit release at the time of writing this post is v1.3.

Run `pod init`, and open the .xcworkspace file to continue with your project.
