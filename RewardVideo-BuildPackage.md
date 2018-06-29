# パッケージビルド手順

## Android

下記ビルド手順に従って作成してください。

1. ライブラリ追加
1. AndroidManifest.xmlの編集
1. ビルド手順

### 1. ライブラリ追加

下記リンクから「Android/GNAdSDK-X.X.X.jar」、「Android/GNSRewardAdapter-X.X.X.jar」、「Andoird/RewardVideo-Adnws-Android-SDK.zip」をダウンロードしてください。
<br/>

* [ライブラリダウンロード](https://drive.google.com/open?id=0B9krMgcWEKzoeUJkZjNrX1gtX0E)
<br/>

以下SDKをAssets > Plugins > Android 直下に追加してください。

* GNAdSDK-X.X.X.jar
* GNSRewardAdapter-X.X.X.jar

使用するアドネットワークのライブラリを Assets > Plugins > Android 直下に追加してください。

* adcolony-X.X.X.jar
* applovin-sdk-X.X.X.jar
* maio-X.X.X.jar
* unity-ads-X.X.X.aar
* MediaSDK_ver_X.X.X.jar
* tapjoyconnectlibrary-X.X.X.jar
* dagger-X.X.jar
* javax.inject-X.jar
* vungle-publisher-adaptive-id-X.X.X.jar
* nendSDK-xxx.aar
* AMoAd.jar

使用するAndroid Supportライブラリが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。

* com.android.support:cardview-v7:25.3.1
* com.android.support:percent:25.3.1
* com.android.support:recyclerview-v7:25.3.1
* com.android.support.appcompat-v7-25.3.1.aar
* com.android.support.constraint.constraint-layout-1.0.2.aar
* com.android.support.constraint.constraint-layout-solver-.aar
* com.android.support.support-annotations-25.3.1.aar
* com.android.support.support-compat-25.3.1.aar
* com.android.support.support-core-ui-25.3.1.aar
* com.android.support.support-core-utils-25.3.1.aar.meta
* com.android.support.support-fragment-25.3.1.aar
* com.android.support.support-media-compat-25.3.1.aar
* com.android.support.support-v4-25.3.1.aar
* com.android.support.support-vector-drawable-25.3.1.aar
* com.google.android.gms.play-services-base-11.0.4.aar
* com.google.android.gms.play-services-basement-11.0.4.aar
* com.google.android.gms.play-services-drive-11.0.4.aar
* com.google.android.gms.play-services-location-11.0.4.aar
* com.google.android.gms.play-services-tasks-11.0.4.aar


### 2. AndroidManifest.xmlの編集

Assets -> Plugins -> Android -> AndroidManifest.xml を編集します。

追加したアドネットワークに応じて、以下を追加してください。

#### adcolony
```
<activity
   android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
   android:configChanges="keyboardHidden|orientation|screenSize"
   android:hardwareAccelerated="true" />
<activity
   android:name="com.adcolony.sdk.AdColonyAdViewActivity"
   android:configChanges="keyboardHidden|orientation|screenSize"
   android:hardwareAccelerated="true" />
```

AdColonyディレクトリ下のarmeabi, armeabi-v7a, arm64-v8a, x86_64, and x86フォルダの中で必要なフォルダをプロジェクトのlibsに追加してください。

モジュールのbuild.gradleのdependenciesとandroidのプロパティの部分に、下記の設定を追加してください。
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
    android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
```

* AppLovinSDKキーを   android:value に加えてください。
    * Name:  applovin.sdk.key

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
アプリのアクティビティに同じ設定変更を追加する必要があります

```
android:configChanges="orientation|keyboardHidden|screenSize"
```


重要：Proguardを使用する場合は次の行を設定ファイルに追加して下さい

```
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
-keepattributes *Annotation*
-keep class * extends java.util.ListResourceBundle {
protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable
{
public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
@com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
public static final ** CREATOR;
}
-keep class com.google.android.gms.ads.identifier.** { *; }
-dontwarn com.tapjoy.**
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

#### AMoad
```
<activity android:name="com.amoad.AMoAdInterstitialVideoActivity"
	android:theme="@style/Theme.AppCompat"/>
```


### 3. ビルド手順
1. メニューバーの File -> Build Settings の順に選択します。
1. Platform の Android を選択します。
1. BuildSystem: "Gradle", ExportProject: "Select"を選択します。
1. Bundle Identifierなどを編集していない場合は、 `Player Settings` を押し、必要な設定項目を編集してください。
1. `Export` を押すと、出力先フォルダの選択ダイアログが表示されるため、出力先フォルダを選択するとプロジェクトがエクスポートされます。
1. エクスポートしたプロジェクトをAndroidStudioで開くことで、パッケージビルドの確認が出来ます。

※ Unity Preferences -> External Toolsの`SDK`と`JDK`のパスを記述していない場合は、記述してからパッケージを作成してください。<br>
※ Proguardを設定している場合は、UnityからBuildする事はできません。

### 独自のActivityを使用している場合

このUnityPluginは、Android LifecycleのOnStart、OnResume、OnPause時に広告の処理を行えるように`UnityPlayerActivity`を継承したActivityを使用しています。<br/>
独自のActivityを使用したい場合は、下記メソッドとインターフェースを独自のActivityに追加してください。<br/>
そして、広告処理（広告のロードなど）を行う前にインターフェース名を設定してください。

* Activityに追加するメソッド、インターフェース

```
  private LifecycleListener lifecycleListener;

  // Listenerを設定するメソッド。メソッド名、仮引数は下記の通りにし、変更しないでください。
  public void setLifecycleListener(LifecycleListener listener) {
    this.lifecycleListener = listener;
  }

  // onStartで処理を行うために、リスナーの処理を追加してください。
  @Override
  protected void onStart() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onStart();
    }
    super.onStart();
  }

  // onResumeで処理を行うために、リスナーの処理を追加してください。
  @Override
  protected void onResume() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onResume();
    }
    super.onResume();
  }

  // onPauseで処理を行うために、リスナーの処理を追加してください。
  @Override
  protected void onPause() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onPause();
    }
    super.onPause();
  }

  // 下記３つのメソッドが定義されているリスナーを作ってください。
  public interface LifecycleListener {
    void onStart();

    void onResume();

    void onPause();
  }
```

* インターフェース名の設定

```
    // クラス名は例で定義しています。作成したインターフェース名に置き換えてください。
    GNSAdSDK.Android.Utils.LifecycleListenerClassName = "jp.co.geniee.utgnsrewardvideo.ExtendsUnityPlayerActivity$LifecycleListener";
```

## iOS

下記ビルド手順に従って作成してください。

1. xcodeprojの作成
1. フレームワーク追加
1. アダプタ追加
1. Libraries追加
1. Target > Build Settings設定
1. Target > Build Phases > Link Binary With Libraries設定
1. パッケージ作成

### 1. xcodeprojの作成

1. メニューバーの File -> Build Settings の順に選択します。
1. Platform の iOS を選択します。
1. Bundle Identifierなどを編集していない場合は、 `Player Settings` を押し、必要な設定項目を編集してください。
    * Configuration -> Target SDKで　`Device SDK`　か　`Simulator SDK`　の選択が出来ます。実行環境に応じて切り替えてください。
    * Target minimum iOS Version を`8.0`以上に設定してください。
1. `Build` を押します。
1. 作成された xcodeproj をXcodeで開いてください。

### 2. フレームワーク追加
下記リンクから「iOS/Geniee-iOS-SDK-v.X.X.X.zip」、「iOS/RewardVideo-Adnws-SDK.zip」をダウンロードしてください。<br/>
* [ライブラリダウンロード](https://drive.google.com/open?id=0B9krMgcWEKzoeUJkZjNrX1gtX0E)

<br/>
フレームワークをプロジェクトにインポートします。
<br/>

下記フレームワークをFrameworksフォルダにドラッグ・アンド・ドロップしてください。

* GNAdSDK.framework

<br/>
導入するアドネットワークのフレームワークをFrameworksフォルダにドラッグ・アンド・ドロップして追加してください。

* applovin(フォルダごと追加）
* AdColony.framework
* Maio.framework
* UnityAds.framework
* MediaSDK.framework
* MediaSDK_Resources.bundle
* Tapjoy.embeddedframework(フォルダごと追加）
* VungleSDK.embeddedframework(フォルダごと追加）

### 3. アダプタ追加
プロジェクトのルートにadapterフォルダ（フォルダ名は他の名前でも構いません）を作成し、追加したアドネットワークのフレームワークに応じて、アダプタをフォルダにドラッグ・アンド・ドロップして追加してください。

* UnityAdsの場合
    * GNSAdapterUnityAdsRewardVideoAd.h
    * GNSAdapterUnityAdsRewardVideoAd.m
* AdColonyの場合
    * GNSAdapterAdColonyRewardVideoAd.h
    * GNSAdapterAdColonyRewardVideoAd.m
* Maioの場合
    * GNSAdapterMaioRewardVideoAd.h
    * GNSAdapterMaioRewardVideoAd.m
* AppLovinの場合
    * GNSAdapterAppLovinRewardVideoAd.h
    * GNSAdapterAppLovinRewardVideoAd.m
* CARewardの場合
    * GNSAdapterCARewardRewardVideoAd.h
    * GNSAdapterCARewardRewardVideoAd.m
* Tapjoyの場合
    * GNSAdapterTapjoyRewardVideoAd.h
    * GNSAdapterTapjoyRewardVideoAd.m
* Vungleの場合
    * GNSAdapterVungleRewardVideoAd.h
    * GNSAdapterVungleRewardVideoAd.m

### 3-1. Info.plist 編集 (AppLovinを使用する場合のみ)
AppLovinを使用する場合のみ、Info.plist file に下記を追加してください。

* Key: AppLovinSdkKey
* Value: ``` N4G7uo57iqMqzxtL6sLW8hC0I7SL_CyNGDU90aGkOdXMZPifF2BOkNO1VrNV2KtJXLSTxkGJLpgvCNZRQmr88D ```

TxkGJLpgvCNZRQmr88D

### 3-2. 動画広告の画面向き 設定 (CARewardを使用する場合のみ)
アダプターファイルGNSAdapterCARewardRewardVideoAd.mの下記箇所にアプリの画面向きに合わせてCAReward動画広告の画面向きを設定します。

* portrait : 縦向き
* landscape : 横向き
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

### 3-3. Info.plist 編集 (Tapjoyを使用する場合のみ)
Xcodeプロジェクトの<app name> Info.plistファイルに以下を追加してください：
```
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsLocalNetworking</key>
  <true/>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
</dict>
```

これは、TapjoyのSDKがデバイスにキャッシュされたコンテンツを表示できるようにするためです。これを含まない場合、TapjoyのSDKはTapjoyのサーバーからすべてのコンテンツをストリーミングする必要があります。


### 4. Libraries追加
下記をLibrariesフォルダに追加してください。（Geniee-iOS-SDK-v.X.X.X -> GenieeAdsSDK -> libs の中にあります）

* Reachability.h
* Reachability.m
* KissXML (フォルダごと追加してください。)

### 5. Target > Build Settings設定

#### Other Linker Flags
下記を追加してください。
* -lxml2
* -fobjc-arc

【 _AppLovin & Vungleを使用する場合は下記も追加_ 】
* -ObjC

#### Header Search Paths
下記を追加してください。
* ${SDKROOT}/usr/include/libxml2

#### Library Search Paths
下記を追加してください。
* $(SRCROOT)/Libraries

【 _AppLovinを使用する場合は下記も追加_ 】

追加した場所に応じてapplovinへのパスを追加してください。下記は一例です。
* $(PROJECT_DIR)/applovin


#### Enable Modules(C and Objective-C)
YESに設定してください。

### 6. Target > Build Phases > Link Binary With Libraries設定
下記を追加してください。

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

導入するアドネットワークに応じて下記も追加してください。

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

#### Nend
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

#### AMoAd
* ImageIO.framework
* StoreKit.framework

### 7. パッケージ作成
通常通りiOSのパッケージを作成してください。
