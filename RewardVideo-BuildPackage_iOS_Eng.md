# iOS Package build procedure

## iOS

Please follow the build procedure below.

1. Creating xcodeproj
1. Added framework
1. Adding an adapter
1. Addition of Libraries
1. Target> Build Settings setting
1. Target> Build Phases> Link Binary With Libraries setting
1. Package creation


### 1. Creating xcodeproj

1. Select File -> Build Settings from the menu bar.
1. Select Platform iOS.
1. If you have not edited Bundle Identifier etc., press `Player Settings` and edit the necessary setting items.
    You can select `Device SDK` or` Simulator SDK` with * Configuration -> Target SDK. Please switch according to the execution environment.
    * Target minimum Set iOS Version to at least `8.0`.
1. Press `Build`.
1. Open the created xcodeproj with Xcode.

### 2. Add framework
Please download "iOS / Geniee - iOS - SDK - v. X. X. X. zip", "iOS / Reward Video - Adnws - SDK.zip" from the link below. .
* [Library Download] (https://drive.google.com/open?id=0B9krMgcWEKzoeUJkZjNrX1gtX0E)

<br/>
Import the framework into the project.
<br/>
drag and drop the following framework into the 'Frameworks' folder.

* GNAdSDK.framework

<br/>
Please add by dragging and dropping the framework of the ad network to be introduced into the Frameworks folder.

* applovin(Add for each folder）
* AdColony.framework
* Maio.framework
* UnityAds.framework
* MediaSDK.framework
* MediaSDK_Resources.bundle
* Tapjoy.embeddedframework(Add for each folder）
* VungleSDK.embeddedframework(Add for each folder）


### 3. Add adapter
(xcworkspece if it is cocoapods use, non-cocoapods is xcodeproj) project, depending on the framework of the added ad network, please add drag-and-drop to the adapter to the folder.

* For UnityAds
    * GNSAdapterUnityAdsRewardVideoAd.h
    * GNSAdapterUnityAdsRewardVideoAd.m
* For AdColony
    * GNSAdapterAdColonyRewardVideoAd.h
    * GNSAdapterAdColonyRewardVideoAd.m
* For Maio
    * GNSAdapterMaioRewardVideoAd.h
    * GNSAdapterMaioRewardVideoAd.m
* For AppLovin
    * GNSAdapterAppLovinRewardVideoAd.h
    * GNSAdapterAppLovinRewardVideoAd.m
* For CAReward
    * GNSAdapterCARewardRewardVideoAd.h
    * GNSAdapterCARewardRewardVideoAd.m
* For Tapjoy
    * GNSAdapterTapjoyRewardVideoAd.h
    * GNSAdapterTapjoyRewardVideoAd.m
* For Vungle
    * GNSAdapterVungleRewardVideoAd.h
    * GNSAdapterVungleRewardVideoAd.m
* For Nend
    * GNSAdapterNendRewardVideoAd.h
    * GNSAdapterNendRewardVideoAd.m
* For Amoad
    * GNSAdapterAmoadRewardVideoAd.h
    * GNSAdapterAmoadRewardVideoAd.m

### 3-1. Info.plist editing (only when using AppLovin)
Only when using AppLovin, please add the following to Info.plist file(Please contact Geniee in charge regarding the value of Value).

* Key: AppLovinSdkKey
* Value: XXXXXX

### 3-2. Setting the screen orientation of video advertisement (only when using CAReward)
In the adapter file GNSAdapterCARewardRewardVideoAd.m, set the screen direction of CAReward video advertisement according to the screen orientation of the application in the following place.

* portrait: portrait orientation
* landscape: landscape orientation

```
  - (id<GNSAdNetworkExtras>)networkExtrasParameter:
  (GNSAdNetworkExtraParams *) parameter
  {
    ...
    // Please set orientation to "portrait" or "landscape" with your app's orientation
    extra.orientation = @"portrait";
    ...
  }
```

### 3-3. Info.plist editing (only when using Tapjoy)
Add the following to the <app name> Info.plist file of the Xcode project:
```
<key> NSAppTransportSecurity </key>
<dict>
  <key> NSAllowsLocalNetworking </key>
  <true/>
  <key> NSAllowsArbitraryLoads </key>
  <true/>
</dict>

```

This is to allow Tapjoy's SDK to display cached content on the device. If you do not include this, Tapjoy's SDK needs to stream all content from Tapjoy's server.

### 4. Add Libraries
Please add the following to the Libraries folder. (In Geniee - iOS - SDK - v. X. X. X -> GenieeAdsSDK -> libs)

* Reachability.h
* Reachability.m
* KissXML (Please add each folder.)

### 5. Target> Build Settings setting

#### Other Linker Flags
Please add the following.
* - lxml 2
* -fobjc-arc

【_ _ AppLovin & Vungle is also added below added _ _]
* -ObjC

#### Header Search Paths
Please add the following.
* $ {SDKROOT} / usr / include / libxml 2


#### Library Search Paths
Please add the following.
* $ (SRCROOT) / Libraries

【_ _ AppLovin to use, also add the following _ _ _

Please add the path to applovin according to the place you added. Below is an example.
* $ (PROJECT_DIR) / applovin


#### Enable Modules (C and Objective-C)
Please set it to YES.

### 6. Target> Build Phases> Link Binary With Libraries Settings
Please add the following.

* AdSupport.framework
* AudioToolbox.framework
* AVFoundation.framework
* CoreFoundation.framework
* CoreGraphics.framework
* CoreLocation.framework
* CoreMedia.framework
* CoreTelephony.framework
* Foundation.framework
* libxml2.2.tbd
* MessageUI.framework
* QuartzCore.framework
* SystemConfiguration.framework
* UIkit.framework

Please add the following according to the ad network to be introduced.

#### AdColony
* libz.1.2.5.tbd
* EventKit.framework
* EventKitUI.framework
* MediaPlayer.framework
* Social.framework (Set to Optional)
* StoreKit.framework (Set to Optional)
* WebKit.framework (Set to Optional)

#### AppLovin
* StoreKit.framework
* WebKit.framework (Set to Optional)

#### CAReward
* WebKit.framework (Set to Optional)
* StoreKit.framework (Set to Optional)

#### Tapjoy
* CFNetwork
* CoreData
* CoreMotion
* ImageIO.framework (SDK 11.10 and higher)
* libc++
* libsqlite3.0
* libz
* MapKit
* MediaPlayer
* MobileCoreServices
* PassKit (Can be marked Optional for compatibility with older version of  iOS)
* Security
* StoreKit (Can be marked Optional for compatibility with older versions iOS)

#### Vungle
* CFNetwork.frameworkk
* libz.dylib or libz.tbd
* libsqlite3.dylib or libsqlite3.tbd
* MediaPlayer.frameworkk
* StoreKit.framework
* WebKit.framework (Set to Optional)

### Nend
* AdSupport.framework
* Security.framework
* ImageIO.framework
* AVFoundation.framework
* CoreMedia.framework
* SystemConfiguration.framework
* WebKit.framework
* CoreLocation.framework
* CoreMotion.framework
* CoreTelephony.framework




### 7. Package creation
Please create an iOS package as usual.