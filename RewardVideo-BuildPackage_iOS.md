# iOSビルド手順

下記ビルド手順に従って作成してください。

1. xcodeprojの作成
1. フレームワーク追加
1. アダプタ追加
1. Libraries追加
1. Target > Build Settings設定
1. Target > Build Phases > Link Binary With Libraries設定

### 1. xcodeprojの作成

1. メニューバーの File -> Build Settings の順に選択します。
1. Platform の iOS を選択します。
1. Bundle Identifierなどを編集していない場合は、 `Player Settings` を押し、必要な設定項目を編集してください。
    * Configuration -> Target SDKで　`Device SDK`　か　`Simulator SDK`　の選択が出来ます。実行環境に応じて切り替えてください。
    * Target minimum iOS Version を`9.0`以上に設定してください。
1. `Build` を押します。


# Cocoapodsで導入する

# 手動で導入する（非推奨）

Cocoapodで導入していただいた場合、この手順での導入は不要です。

[[動画リワード広告(手動ビルドマニュアル)|RewardVideo-BuildPackage_not_use_cocoapods_iOS]]

### 2. フレームワーク追加
下記リンクから「iOS/Geniee-iOS-SDK-v.X.X.X.zip」、「iOS/RewardVideo-Adnws-SDK.zip」をダウンロードしてください。<br/>
* [ライブラリダウンロード](https://drive.google.com/open?id=0B9krMgcWEKzoeUJkZjNrX1gtX0E)
</details>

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

</details>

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

