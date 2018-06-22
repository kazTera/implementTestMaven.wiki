# スタートガイド

このガイドでは、アプリにGeniee 広告 SDK をインストール手順を説明します。

インストール手順:

1. 事前準備
2. Mavenでライブラリを導入する
3. 手動でライブラリを導入する
4. マニフェストファイルの記述

## 事前準備
Geniee 広告SDKを使用するには、Google Play Services SDKを必ず導入する必要があります。
Google Play Services SDKの導入手順は以下の通りです。

1. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
    
 ```
  - Google Play Services SDKを既に導入済み場合、追加は必要ありません。
    - Google Developers公式サイト[Setting Up Google Play Services](https://developers.google.com/android/guides/setup)
    - `Project Structure`の`Dependencies`に追加されていることを確認します。

## Mavenでライブラリを導入する
1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
allprojects {
		repositories {
			maven { 
				url 'http://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository'
 			}
		}
}
    
 ```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
        implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0'
    }
    
 ```

3. 実装例

  - `Project>build.gradle`

 ```
allprojects {
		repositories {
			google()
			jcenter()
			maven { url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" }
		}
}
    
 ```
 
  - `Module>build.gradle`

 ```
	dependencies {
	    implementation fileTree(include: ['*.jar'], dir: 'libs')
	    implementation 'com.android.support:appcompat-v7:26.1.0'
	    implementation 'com.android.support.constraint:constraint-layout:1.1.1'
	    implementation 'com.google.android.gms:play-services-ads:15.0.1'
	    
	    //Geniee SDK
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0'
	}
 ```
 
## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>

### Geniee SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### jarライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトに広告SDKを追加します。
  - libs フォルダーが存在しない場合、必要に応じて作成します。
  - libs フォルダに GenieeAdsSDK / jar ファイルをコピーします。
    - `GNAdSDK-<version_number>.jar`
  - `app/build.gradle`の'dependencies'に追加します。
    - `implementation files('libs/GNAdSDK-3.1.-.jar')`
  - 'Project Structure'の'Dependencies'に追加されていることを確認します。

![image](images/add-sdk.png)

```
    dependencies {
        implementation fileTree(include: ['*.jar'], dir: 'libs')
        implementation 'com.android.support:appcompat-v7:26.1.0'
        implementation 'com.android.support.constraint:constraint-layout:1.1.0-alpha7'
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
        implementation files('libs/GNAdSDK-3.1.0.jar')
    }
```

</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

1. SDKが使用するアクティビティの情報を記述します。
    
    - マニフェストファイルの`<application>`に記述します。<br>
    	- Bannerの場合
		    	
		```
		<!-- Banner -->
		<activity android:name="jp.co.geniee.gnadsdk.banner.GNAdWebActivity"
		android:label="@string/app_name" android:screenOrientation="portrait"/>
		```
    	- Interstitialの場合
    	
		```
		<!-- Interstitial -->
		<activity android:name="jp.co.geniee.gnadsdk.interstitial.GNInterstitialActivity" 
		android:theme="@android:style/Theme.Translucent" 
		android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" 
		android:screenOrientation="behind"/>
		```
    	- Videoの場合

		```
		<!-- Video -->
		<activity android:name="jp.co.geniee.gnadsdk.video.GNVideoViewActivity" 
		android:theme="@android:style/Theme.Translucent" 
		android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" 
		android:screenOrientation="unspecified"/>
		```
    	- 動画リワードの場合<br>
		[[動画リワード広告|RewardVideo-Ads-Integration-For-Android]]で記載。
    	
2. SDKが使用する Google Play Services SDK 情報を記述します。マニフェストファイルの`<application>`に記述します。
    
	```
	<meta-data android:name="com.google.android.gms.version"
	android:value="@integer/google_play_services_version"/>
	```

3. 以下のパーミッションを記述します。

	```
	<uses-permission android:name="android.permission.INTERNET"/>
	<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
	<uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />
	```

4. RewardVideo以外の場合、SDKが使用する位置情報取得パーミッションを記述します。（オプション）
    - 「ACCESS_COARSE_LOCATION」、「ACCESS_FINE_LOCATION」どちらか一方の記述でも問題ありません。
    - 位置情報利用しない場合については記述不要です。
    ```java
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
	```