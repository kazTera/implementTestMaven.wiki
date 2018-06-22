## 全アドネットワークの一括実装

動画リワード広告のメディエーション設定をするための、全アドネットワーク一括実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[動画リワード広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述

## Mavenでライブラリを導入する
1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

	```
	allprojects {
		repositories {
			jcenter()
			google()    	
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
			}
			// VangleSDK
			maven { 
				url 'https://jitpack.io' 
			}
		}
	}
	```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

	```
	dependencies {	
	    // Geniee
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Vungle:2.1.0'
	    
	    // Vungle
	    implementation 'com.google.android.gms:play-services-gcm:15.0.1'
	}
	```

3. 実装例

- Project>build.gradle

 ```
	allprojects {
		repositories {
			google()
			jcenter()
				
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository'
			}
			// VangleSDK
			maven { 
				url 'https://jitpack.io' 
			}
		}
	}
    
 ```

- Module>build.gradle

 ```
	dependencies {	
	    // Google SDK
	    implementation 'com.android.support:appcompat-v7:26.1.0'
	    implementation 'com.android.support.constraint:constraint-layout:1.1.1'
	    implementation 'com.google.android.gms:play-services-ads:15.0.1'
		   
	    // Geniee
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Vungle:
	    
	    // Vungle
	    implementation 'com.google.android.gms:play-services-gcm:15.0.1'2.1.0'
    }
 ```


## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>
### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

`手動でライブラリを導入する`で必要な`RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSRewardAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNSRewardAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNSRewardAdapter-Vungle2.1.0.jar
  - `libs` フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。<br>
	    - VNG-moat-mobile-app-kit-2.2.0.jar<br>
	    - android-job-1.2.0.jar<br>
	    - cat-1.0.5.jar<br>
	    - converter-gson-2.2.0.jar<br>
	    - fetch-1.1.5.jar<br>
	    - gson-2.7.jar<br>
	    - logging-interceptor-3.7.0.jar<br>
	    - okhttp-3.7.0.jar<br>
	    - okio-1.12.0.jar<br>
	    - retrofit-2.2.0.jar<br>
	    - vungle-android-sdk-6.2.5.jar<br>
  - `Module/build.gradle`の`android`と`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')		
		// Vungle
		implementation 'com.google.android.gms:play-services-gcm:15.0.1'
	}
	```

</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>

1. SDKが使用する情報を記述します。	
    - マニフェストファイルの`<application>`にSDKが使用するアクティビティの情報を記述します。
		
		```
		<!-- Vungle -->
		<activity
		    android:name="com.vungle.warren.ui.VungleActivity"
		    android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
		    android:launchMode="singleTop"
		    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
			
		<!-- android-job -->
		<service
		    android:name="com.evernote.android.job.v21.PlatformJobService"
		    android:exported="false"
		    android:permission="android.permission.BIND_JOB_SERVICE" />
		<service
		    android:name="com.evernote.android.job.v14.PlatformAlarmService"
		    android:exported="false"
		    android:permission="android.permission.BIND_JOB_SERVICE" />
		<service
		    android:name="com.evernote.android.job.v14.PlatformAlarmServiceExact"
		    android:exported="false" />
		<receiver
		    android:name="com.evernote.android.job.v14.PlatformAlarmReceiver"
		    android:exported="false" >
		    <intent-filter>
		        <!-- Keep the filter for legacy intents -->
		        <action android:name="com.evernote.android.job.v14.RUN_JOB" />
		        <action android:name="net.vrallev.android.job.v14.RUN_JOB" />
		    </intent-filter>
		</receiver>
		<receiver
		    android:name="com.evernote.android.job.JobBootReceiver"
		    android:exported="false" >
		    <intent-filter>
		        <action android:name="android.intent.action.BOOT_COMPLETED" />
		        <action android:name="android.intent.action.QUICKBOOT_POWERON" />
		        <action android:name="com.htc.intent.action.QUICKBOOT_POWERON" />
		        <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
		    </intent-filter>
		</receiver>
		<service
		    android:name="com.evernote.android.job.gcm.PlatformGcmService"
		    android:enabled="true"
		    tools:replace="android:enabled">
		    <intent-filter>
		        <action android:name="com.google.android.gms.gcm.ACTION_TASK_READY" />
		    </intent-filter>
		</service>
		<service
		    android:name="com.evernote.android.job.JobRescheduleService"
		    android:exported="false"
		    android:permission="android.permission.BIND_JOB_SERVICE" />
		```
	

    - マニフェストファイルにSDKが使用するパーミッションを記述します。

		
		```
		<!--Vungle Required Permissions-->
		<uses-permission android:name="android.permission.INTERNET" />
		<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
		<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
		<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
		<uses-permission android:name="android.permission.WAKE_LOCK" />
		```
</details>
    
