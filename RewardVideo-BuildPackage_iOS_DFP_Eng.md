# iOS Package build procedure

Please follow the procedure below to create it.

1. Creating xcodeproj
1. Adding an adapter
1. Build Settings settings
1. Manual introduction

### 1. Creating xcodeproj

1. Select File -> Build Settings from the menu bar.
1. Select Platform iOS.
1. Describe the ADNW to be used for PlayServicesResolver-> Editor-> GND dependencies. * (If you do not use cocoapods please delete every iosPods tag)
   
```
<iosPods>

    <iosPod name="Google-Mobile-Ads-SDK" version="~> 7.0" bitcodeEnabled="true"
            minTargetSdk="6.0">
      <sources>
        <source>https://github.com/CocoaPods/Specs</source>
      </sources>
    </iosPod>

    <iosPod name="AdColony" version="~> 3.3.4" />

    <iosPod name="AppLovinSDK" version="~> 5.0.1" />

    <iosPod name="MaioSDK" version="~> 1.3.0" />

    <iosPod name="NendSDK_iOS" version="~> 4.0.6" />

    <iosPod name="TapjoySDK" version="~> 11.12.2" />

    <iosPod name="UnityAds" version="~> 2.2.1" />

    <iosPod name="VungleSDK-iOS" version="~> 6.2.0" />

    <iosPod name="Geniee-iOS-SDK" version="~> 3.0.0" />

  </iosPods>

```

1. If you have not edited Bundle Identifier etc., please press `Player Settings` and edit the necessary setting items.
    * You can select `Device SDK` or` Simulator SDK` with * Configuration -> Target SDK. Please switch according to the execution environment.
    * Target minimum Set iOS Version to at least `9.0`.
1. Press `Build`.


### 2. Add an adapter
In the project (xcworkspece if cocoapods is used, xcodeproj for non-cocoapods), add the adapter by dragging and dropping it to the folder according to the framework of the added ad network.

Please obtain the Adapter from uri below.

[https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/rewardMediation](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/rewardMediation)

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

### 2-1. Info.plist editing (only when using AppLovin)
Only when using AppLovin, please add the following to Info.plist file(Please contact Geniee in charge regarding the value of Value).

* Key: AppLovinSdkKey
* Value: XXXXXXX

### 2-2. Screen orientation setting for RewardVideo advertisement (only when using CAReward)
In the adapter file GNSAdapterCARewardRewardVideoAd.m, set the screen direction of CAReward RewardVideo advertisement according to the screen orientation of the application in the following place.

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

### 2-3. Info.plist edit (only when using Tapjoy)
Add the following to the <app name> Info.plist file of the Xcode project:

```
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsLocalNetworking</key>
  <true/>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
</dict>
```

This is to allow Tapjoy's SDK to display cached content on the device. If you do not include this, Tapjoy's SDK needs to stream all content from Tapjoy's server.


### 3. Target -> Build Settings

#### Enable Modules(C and Objective-C)
Please set it to YES.

#### The introduction with Cocoapods is over.
* CAReward, AMoAd is not compatible with Cocoapods, so please refer to the manual introduction below for introduction.

### 4. Introduce manually (Deprecated)

[[RewardVideo advertisement (manual installation manual)|RewardVideo-BuildPackage_not_use_cocoapods_iOS_Eng]]




