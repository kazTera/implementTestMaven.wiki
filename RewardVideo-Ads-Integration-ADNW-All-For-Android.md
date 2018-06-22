## 全アドネットワークの一括実装

動画リワード広告のメディエーション設定をするための、全アドネットワーク一括実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](Install-Android-SDK)<br>
[動画リワード広告の実装](RewardVideo-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述

## Mavenでライブラリを導入する
1. Geniee Adapter SDK のダウンロード

	- 以下の URL から Geniee Android SDK をダウンロードします。
	 **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**
	 
	- 必要な`RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。
	- `libs` フォルダーが存在しない場合、必要に応じて作成します。
	- `libs` フォルダ`RewardVideo-Adnws-Android-SDK`の以下ファイルをコピーします。
	    - AMoAd-5.2.1.jar
	    - MediaSDK\_ver\_2\_0\_0.jar

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
allprojects {
	repositories {
		jcenter()        	
		// GenieeSDK
		maven { 
		    url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository'
		}
		// VangleSDK
		maven { 
		    url 'https://jitpack.io' 
		}
		// nendSDK
		maven {
		    url 'http://fan-adn.github.io/nendSDK-Android-lib/library'
		}
		// Maio SDK
		maven{
		    url "https://imobile-maio.github.io/maven"
		}
		//Adcolony SDK
		maven {
		    url  "https://adcolony.bintray.com/AdColony"
		}
	}
}
    
 ```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
    	implementation fileTree(include: ['*.jar'], dir: 'libs')
    	implementation 'com.android.support.constraint:constraint-layout:1.1.1'
	    
    	// Geniee
    	implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:2.1.0'
	    
    	// Nend
    	implementation 'com.android.support:recyclerview-v7:26.1.0'
    	implementation 'com.android.support:cardview-v7:26.1.0'
	
    	// Vungle
    	implementation 'com.google.android.gms:play-services-gcm:15.0.1'
    }
    
 ```

3. Implementation example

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
			// nendSDK
			maven {
			    url 'http://fan-adn.github.io/nendSDK-Android-lib/library'
			}
			// Maio SDK
			maven{
			    url "https://imobile-maio.github.io/maven"
			}
			//Adcolony SDK
			maven {
			    url  "https://adcolony.bintray.com/AdColony"
			}
		}
	}
    
 ```

- Module>build.gradle

 ```
	dependencies {	
	    implementation fileTree(include: ['*.jar'], dir: 'libs')
		 // Google SDK
	    implementation 'com.android.support:appcompat-v7:26.1.0'
	    implementation 'com.android.support.constraint:constraint-layout:1.1.1'
	    implementation 'com.google.android.gms:play-services-ads:15.0.1'
	    
		// Geniee
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:2.1.0'
	    
	    // Nend
	    implementation 'com.android.support:recyclerview-v7:26.1.0'
	    implementation 'com.android.support:cardview-v7:26.1.0'
		
	    // Vungle
	    implementation 'com.google.android.gms:play-services-gcm:15.0.1'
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
  - `libs` フォルダに`GNSRewardAdapter`フォルダ配下の以下ファイルをコピーします。
  
	    - GNSRewardAdapter-AdColony2.1.0.jar
	    - GNSRewardAdapter-Amoad2.1.0.jar
	    - GNSRewardAdapter-AppLovin2.1.0.jar
	    - GNSRewardAdapter-CAReward2.1.0.jar
	    - GNSRewardAdapter-Maio2.1.0.jar
	    - GNSRewardAdapter-Nend2.1.0.jar
	    - GNSRewardAdapter-Tapjoy2.1.0.jar
	    - GNSRewardAdapter-UnityAds2.1.0.jar
	    - GNSRewardAdapter-Vungle2.1.0.jar
  - `libs` フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。
  
	    - AMoAd-5.2.1.jar
	    - MediaSDK\_ver\_2\_0\_0.jar
	    - VNG-moat-mobile-app-kit-2.2.0.jar
	    - adcolony-3.3.3.jar
	    - android-job-1.2.0.jar
	    - applovin-sdk-8.0.1.jar
	    - cat-1.0.5.jar
	    - converter-gson-2.2.0.jar
	    - fetch-1.1.5.jar
	    - gson-2.7.jar
	    - logging-interceptor-3.7.0.jar
	    - maio-1.1.1.aar
	    - nend-sdk-4.0.4.aar
	    - okhttp-3.7.0.jar
	    - okio-1.12.0.jar
	    - retrofit-2.2.0.jar
	    - tapjoyconnectlibrary-11.12.2.jar
	    - unity-ads-2.2.1.aar
	    - vungle-android-sdk-6.2.5.jar

	    
  - `libs` フォルダに`RewardVideo-Adnws-Android-SDK>AdColony`フォルダ配下の以下フォルダをコピーします。
 
	    - arm64-v8a
	    - armeabi
	    - armeabi-v7a
	    - x86
	    - x86_64

	    
  - `Project/build.gradle`の`allprojects> repositories`に追加します。

  
  	  ```
		allprojects {
		    repositories {
		        flatDir {
		            dirs 'libs'
		        }
		    }
		 }
  	  ```
  	  
  - `Module/build.gradle`の`android`と`dependencies`に追加します。

		 
  	  ```
		android {
			sourceSets {
			    main {
			        jniLibs.srcDirs = ['libs']
			    }
			}
		}
			
		dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
			implementation 'com.android.support:appcompat-v7:27.1.1'
			implementation 'com.android.support.constraint:constraint-layout:1.1.2'
			    
			// Maio AAR integration
			implementation(name: 'maio-1.1.1', ext: 'aar')
			 
			// UnityAds
			implementation(name: 'unity-ads-2.2.1', ext: ‘aar’)
			 
			// Nend
			implementation(name:'nend-sdk-4.0.4', ext:'aar')
			implementation 'com.android.support:recyclerview-v7:26.1.0'
			implementation 'com.android.support:cardview-v7:26.1.0'
				
			// Vungle
			implementation 'com.google.android.gms:play-services-gcm:15.0.1'
		}
  	  ```
	    
</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

1. SDKが使用するアクティビティの情報を記述します。
    - マニフェストファイルの`<application>`に記述します。
		
		```
		<!-- AppLovin -->
		<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" android:configChanges="orientation|screenSize"/>
		<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" android:configChanges="orientation|screenSize"/>
		<meta-data
		    android:name="applovin.sdk.key"
		    android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
			
		<!-- AdColony -->
		<activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
		    android:configChanges="keyboardHidden|orientation|screenSize"
		    android:hardwareAccelerated="true"/>
		<activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
		    android:configChanges="keyboardHidden|orientation|screenSize"
		    android:hardwareAccelerated="true"/>
			
		<!-- CAReward-->
		<activity
		    android:name="jp.co.mediasdk.mscore.ui.pva.MSPVAActivity"
		    android:configChanges="orientation|keyboardHidden|screenSize"
		    android:hardwareAccelerated="true" />
			
		<!-- Tapjoy -->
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
			
		<!-- Amoad -->
		<activity android:name="com.amoad.AMoAdInterstitialVideoActivity" />
		```
		

2. AppLovinのキー入力
    - AppLovinを使用する場合、`YOUR_APPLOVIN_SDK_KEY_HERE`に指定されているキーを入力して下さい。

		```
		<meta-data
		        android:name="applovin.sdk.key"
		        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
			
		```
	
3. `Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。
	
	
	<details><summary>手動導入手順はこちら</summary>
	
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
