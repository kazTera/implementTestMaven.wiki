# Package build procedure

## Android

Please follow the build procedure below.

1. Library addition
1. Edit AndroidManifest.xml
1. Package creation

### 1. Add library

Download "Android / GNAdSDK - X.X.X.jar", "Android / GNSRewardAdapter - X.X.X.jar", "Andoird / Reward Video - Adnws - Android - SDK.zip" from the following link.
<br/>


* [Library Download] (https://drive.google.com/open?id=0B9krMgcWEKzoeUJkZjNrX1gtX0E)


Please add SDK below Assets> Plugins> directly under Android.

* GNAdSDK-X.X.X.jar
* GNSRewardAdapter-X.X.X.jar

Please add the library of the ad network to use directly under Assets> Plugins> Android.

* adcolony-X.X.X.jar and AdColony directory
* applovin-sdk-X.X.X.jar
* maio-X.X.X.jar
* unity-ads-X.X.X.aar
* MediaSDK_ ver _X.X.X.jar
* tapjoyconnectlibrary-X.X.X.jar
* dagger-X.X.jar
* javax.inject-X.jar
* vungle-publisher-adaptive-id-X.X.X.jar
* nendSDK-x.x.x.a.aar

### 2. Edit AndroidManifest.xml

Edit Assets -> Plugins -> Android -> AndroidManifest.xml.
Add the following depending on the added ad network.

#### adcolony
```
<activity
   android: name = "com.adcolony.sdk.AdColonyInterstitialActivity"
   android: configChanges = "keyboardHidden | orientation | screenSize"
   android: hardwareAccelerated = "true" />
<activity
   android: name = "com.adcolony.sdk.AdColonyAdViewActivity"
   android: configChanges = "keyboardHidden | orientation | screenSize"
   android: hardwareAccelerated = "true" />
```

Add the necessary folders in the armeabi, armeabi-v7a, arm64-v8a, x86_64, and x86 folder under the AdColony directory to the project's libs.

Please add the following setting to the dependencies of the module's build.gradle and the property of the android.

```
sourceSets {
    main {
        jniLibs.srcDirs = ['libs']
    }
}
```

#### applovin
```
<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />
<meta-data
    android:name="applovin.sdk.key"
    android:value="**************************************************************" />
```

* Add AppLovinSDK key to android: value.
    * Name: applovin.sdk.key

#### maio
```
<activity
    android:name="jp.maio.sdk.android.AdFullscreenActivity"
    android:label="maiosdk"
    android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize|touchscreen"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
    <intent-filter>
        <data android:scheme="jp.maio.sdk.android"/>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
    </intent-filter>
</activity>
```

#### CAReward
```
<activity
    android:name="jp.co.mediasdk.mscore.ui.pva.MSPVAActivity"
    android:configChanges="orientation|keyboardHidden|screenSize"
    android:hardwareAccelerated="true"
    ></activity>
```

#### Tapjoy
```
<activity
    android:name="com.tapjoy.TJAdUnitActivity"
    android:configChanges="orientation|keyboardHidden|screenSize"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity
    android:name="com.tapjoy.mraid.view.ActionHandler"
    android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
    android:name="com.tapjoy.mraid.view.Browser"
    android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
    android:name="com.tapjoy.TJContentActivity"
    android:configChanges="orientation|keyboardHidden|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar"
    android:hardwareAccelerated="true" />
```

#### Vungle
```
<activity android:name="com.vungle.publisher.VideoFullScreenAdActivity"
    android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

<activity android:name="com.vungle.publisher.MraidFullScreenAdActivity"
    android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
```


### 3. Package creation
1. Select File -> Build Settings from the menu bar.
1. Select Platform's Android.
1. If you have not edited Bundle Identifier etc., press `Player Settings` and edit the necessary setting items.
1. Press `Build` to create the package.

* Unity Preferences -> If you do not describe the path of `SDK` and` JDK` of External Tools, please write before you create the package.

### When using your own Activity

This UnityPlugin uses the Activity which inherited `UnityPlayerActivity` so that ad processing can be done when OnStart, OnResume, OnPause of Android Lifecycle. .
If you want to use your own Activity, add the following method and interface to your own Activity. .
And please set the interface name before doing ad processing (loading advertisement etc.).

* Method, interface to add to Activity

```
  private LifecycleListener lifecycleListener;

  // Method to set the Listener. Method names and parameters are as follows and do not change.
  public void setLifecycleListener (LifecycleListener listener) {
    this.lifecycleListener = listener;
  }

  // Add listener processing to do processing on onStart.
  @Override
  protected void onStart () {
    if (this.lifecycleListener! = null) {
      this.lifecycleListener.onStart ();
    }
    super.onStart ();
  }

  // Add listener processing to do processing with onResume.
  @Override
  protected void onResume () {
    if (this.lifecycleListener! = null) {
      this.lifecycleListener.onResume ();
    }
    super.onResume ();
  }

  // Add listener processing to do processing with onPause.
  @Override
  protected void onPause () {
    if (this.lifecycleListener! = null) {
      this.lifecycleListener.onPause ();
    }
    super.onPause ();
  }

  / / Please make a listener with the following three methods defined.
  public interface LifecycleListener {
    void onStart ();

    void onResume ();

    void onPause ();
  }
```

* Setting the interface name

```
    // The class name is defined in the example. Please replace it with the name of the created interface.
    GNSAdSDK.Android.Utils.LifecycleListenerClassName = "jp.co.geniee.utgnsrewardvideo.ExtendsUnityPlayerActivity $ LifecycleListener";
```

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
Create the adapter folder (the folder name can be any other name) in the root of the project and drag and drop the adapter to the folder according to the framework of the added ad network and add it.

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
* CAReward case
    * GNSAdapterCARewardRewardVideoAd.h
    * GNSAdapterCARewardRewardVideoAd.m
* In case of Tapjoy
    * GNSAdapterTapjoyRewardVideoAd.h
    * GNSAdapterTapjoyRewardVideoAd.m
* Vungle case
    * GNSAdapterVungleRewardVideoAd.h
    * GNSAdapterVungleRewardVideoAd.m
* For Nend
    * GNSAdapterNendRewardVideoAd.h
    * GNSAdapterNendRewardVideoAd.m


### 3-1. Info.plist editing (only when using AppLovin)
Only when using AppLovin, please add the following to Info.plist file.

* Key: AppLovinSdkKey
* Value: ``` N4G7uo57iqMqzxtL6sLW8hC0I7SL_CyNGDU90aGkOdXMZPifF2BOkNO1VrNV2KtJXLSTxkGJLpgvCNZRQmr88D ```

TxkGJLpgvCNZRQmr 88D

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