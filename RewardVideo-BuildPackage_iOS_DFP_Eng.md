# iOS Package build procedure

Please follow the procedure below to create it.

1. Creating xcodeproj
1. Adding an adapter
1. Build Settings settings
1. Manual introduction

### 1. Creating xcodeproj

1. Select File -> Build Settings from the menu bar.
2. Select Platform iOS.
3. Describe the ADNW to be used for PlayServicesResolver-> Editor-> GND dependencies. * (If you do not use cocoapods please delete every iosPods tag)
   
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

4. If you have not edited Bundle Identifier etc., please press `Player Settings` and edit the necessary setting items.
    * You can select `Device SDK` or` Simulator SDK` with * Configuration -> Target SDK. Please switch according to the execution environment.
    * Target minimum Set iOS Version to at least `9.0`.
5. Press `Build`.
6. (If you use the cocoapods) Run in the dir with xcode project ```pod update```
7. ensure that it is the library is downloaded to the bottom of the Pods / Pods open the Xcode project side of xcworkspece side (if you are using cocoapods).

### 2. Add an adapter
In the project (xcworkspece if cocoapods is used, xcodeproj for non-cocoapods), add the adapter by dragging and dropping it to the folder according to the framework of the added ad network.

Please obtain the Adapter from uri below.

[https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/rewardMediation](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/rewardMediation)


* In the case of UnityAds
    * GNSAdapterUnityAdsRewardVideoAd.h
    * GNSAdapterUnityAdsRewardVideoAd.m
* In the case of AdColony
    * GNSAdapterAdColonyRewardVideoAd.h
    * GNSAdapterAdColonyRewardVideoAd.m
* In the case of Maio
    * GNSAdapterMaioRewardVideoAd.h
    * GNSAdapterMaioRewardVideoAd.m
* In the case of AppLovin
    * GNSAdapterAppLovinRewardVideoAd.h
    * GNSAdapterAppLovinRewardVideoAd.m
* In the case of CAReward
    * GNSAdapterCARewardRewardVideoAd.h
    * GNSAdapterCARewardRewardVideoAd.m
* In the case of Tapjoy
    * GNSAdapterTapjoyRewardVideoAd.h
    * GNSAdapterTapjoyRewardVideoAd.m
* In the case of Vungle
    * GNSAdapterVungleRewardVideoAd.h
    * GNSAdapterVungleRewardVideoAd.m
* In the case of Nend
    * GNSAdapterNendRewardVideoAd.h
    * GNSAdapterNendRewardVideoAd.m
* In the case of Amoad
    * GNSAdapterAmoadRewardVideoAd.h
    * GNSAdapterAmoadRewardVideoAd.m

Please add drag-and-drop the rewardMediation directory directly under the project to enable all.

### 2-1. Info.plist editing (only when using AppLovin)
Only when using AppLovin, please add the following to Info.plist (Open as> Source Code)(Please contact Geniee in charge regarding the value of XXXXXX).

```
<key>AppLovinSdkKey</key>
<string>XXXXXX</string>
```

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
Add the following to the <app name> Info.plist (Open as> Source Code) of the Xcode project:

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


### 3. Target -> Build Settings (All)

#### Enable Modules(C and Objective-C)
Please set it to YES.

#### The introduction with Cocoapods is over.
* CAReward, AMoAd is not compatible with Cocoapods, so please refer to the manual introduction below for introduction.

### 4. Introduce manually (Deprecated)

[[RewardVideo advertisement (manual installation manual)|RewardVideo-BuildPackage_not_use_cocoapods_iOS_Eng]]

The introduction of the #### GenieeDFP Rewards mediation adapter
1. https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/GNAdDFPRewardMediationAdapter/Framework/
DL the GNAdDFPRewardMediationAdapter.framework from
1. Drag and drop the GNAdDFPRewardMediationAdapter.framework to the Framework
1. Remove the GNAdDFPRewardMediationAdapter.framework in the Linked Frameworks and Libraries of the General, to add to the Embedded Binaries
! [] (Images / unity-DFPAdapter-EmbeddedBinaries.png)


