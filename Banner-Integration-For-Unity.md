## 広告SDK Unity Plugin バナー広告の実装

バナー広告は、Unity画面の下部、上部に配置する広告です。  
広告枠のサイズ設定より、アイコン型広告、インライン型広告として配置可能です。

## 実装準備
バナー広告の実装準備は、下記スタートガイドより、  
Geniee SDK Unity Plugin をプロジェクトにインストール必要です。  
[スタートガイド](https://github.com/geniee-ssp/Geniee-SDK-Unity-Plugin/wiki/Install-SDK-Unity-Plugin)

## XCodeプロジェクトの出力

1. XCodeプロジェクトを作成します。
  - File -> Build Settings -> iOS -> Build で Xcodeのファイルを生成します。
  - Player Settingの SDK Version を選択すると、実機向けかiPhoneシミュレーター向けのファイルを
    出力するかを選択できます。（両方に対応したプロジェクトは出力できない様です）

2. 必要なフレームワークを追加します。  
必要なフレームワークが、アプリケーションプロジェクトに追加されていることを確認します。
フレームワークを追加するには、プロジェクト設定を開き、［Build Phases］を選択し、
［Link Binary With Libraries］を展開して、次のフレームワークを追加します。
    - `AdSupport.framework`
    - `CoreLocation.framework`
    - `CoreTelephony.framework`
    - `libxml2.dylib`
    - `SystemConfiguration.framework`
    
3. ネット接続確認ライブラリReachabilityを追加します。
    1. Reachabilityが既にプロジェクト、他ライブラリに含まれている場合、追加必要ない。追加するとコンパイル競合が発生します。
    2. Reachability未利用した場合は、GenieeUnityPlugin/Libs/ios下のReachabilityの「`Reachability.h`」と「`Reachability.m`」をプロジェクトに追加します。

4. 非ARC設定を追加します
  - TARGETS -> Build Phases -> Compile Sources内にあるGNAdViewUnityController.mmに `-fno-objc-arc` オプションを付与します。

この時点で正しく設定できていれば、実行時に広告が表示されます。

## Androidプロジェクトの出力

1. Androidプロジェクトを作成します。
  - File -> Build Settings -> android -> Build で Androidのファイルを生成します。
  - Google Android Project をチェックすると eclipse用のプロジェクトが出力されます。
    チェックをはずすと、apkファイルが生成されます。
    
2. プロジェクトにGoogle Play Services SDKを追加します。
  - libs フォルダに GenieeUnityPlugin/Libs/android/ jar ファイルをコピーします。
    - `google-play-services.jar`
  - values フォルダに  `GenieeUnityPlugin/Libs/android/version.xml` をコピーします。

3. SDKが使用する Google Play Services SDK 情報を記述します。
    - マニフェストファイルの`<application>`に記述します。
    ```java
    <meta-data android:name="com.google.android.gms.version"
	android:value="@integer/google_play_services_version"/>
	```
	
この時点で正しく設定できていれば、実行時に広告が表示されます。