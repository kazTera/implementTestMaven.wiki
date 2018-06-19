## 全アドネットワークの一括実装

動画リワード広告のメディエーション設定をするための、全アドネットワーク一括実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](Install-Android-SDK)<br>
[動画リワード広告の実装](RewardVideo-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述
4. 注意事項

## Mavenでライブラリを導入する
1. Geniee Adapter SDK のダウンロード

	- 以下の URL から Geniee Android SDK をダウンロードします。
	 **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**
	- libs フォルダに GNSRewardAdapterの以下ファイルをコピーします。
	    - AMoAd-5.2.1.jar
	    - MediaSDK\_ver\_2\_0\_0.jar

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
allprojects {
	repositories {
		jcenter()        	
		// GenieeSDK
		maven { 
			url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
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
    	implementation 'com.android.support:appcompat-v7:27.1.1'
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

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>

### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSRewardAdapterを追加します。
  - libs フォルダーが存在しない場合、必要に応じて作成します。
  - libs フォルダに`GNSRewardAdapter`フォルダ配下の以下ファイルをコピーします。
  
	    - GNSRewardAdapter-AdColony2.1.0.jar
	    - GNSRewardAdapter-Amoad2.1.0.jar
	    - GNSRewardAdapter-AppLovin2.1.0.jar
	    - GNSRewardAdapter-CAReward2.1.0.jar
	    - GNSRewardAdapter-Maio2.1.0.jar
	    - GNSRewardAdapter-Nend2.1.0.jar
	    - GNSRewardAdapter-Tapjoy2.1.0.jar
	    - GNSRewardAdapter-UnityAds2.1.0.jar
	    - GNSRewardAdapter-Vungle2.1.0.jar
  - libs フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。
  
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

	    
  - libs フォルダに`RewardVideo-Adnws-Android-SDK>AdColony`フォルダ配下の以下フォルダをコピーします。
 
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
		implementation 'com.android.support.constraint:constraint-layout:1.1.1'
		    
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
	    
  - `Project Structure`の`Dependencies`に追加されていることを確認します。

![image](images/add-sdk.png)

```

```
![image](images/build-path.png)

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


2. AppLovinを使用する場合、`YOUR_APPLOVIN_SDK_KEY_HERE`に指定されているキーを入力して下さい。

	```
	<meta-data
	        android:name="applovin.sdk.key"
	        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
	
	```

3. SDKが使用するパーミッションを記述します。


    ```
    <!--Vungle Required Permissions-->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    ```
    
## 注意事項
### Vungle SDKについて
1. Android Studiosには、次のようなクラッシュが発生する可能性のある既知の問題があります。 最新のAndroid Studiosインスタント実行をご利用の場合は、このクラッシュを解消するためにAndroid Studios Instant Runを無効にしてください。

	```
	1-20 13:53:03.649 27642-27828/com.publisher.sample W/GooglePlayServicesUtil: Google Play services out of date. Requires 10240000 but found 9879438
	11-20 13:53:03.659 27642-27828/com.publisher.sample W/VungleDevice: Google Play Services not available: SERVICE_VERSION_UPDATE_REQUIRED
	11-20 13:53:05.679 27642-27642/com.publisher.sample D/Event: No subscribers registered for event class com.vungle.publisher.lu
	11-20 13:53:05.679 27642-27642/com.publisher.sample D/Event: No subscribers registered for event class de.greenrobot.event.NoSubscriberEvent
	Was this article helpful?   1 out of 1 found this helpful	Facebook Twitter LinkedIn Google+
	Have more questions? Submit a request
	Comments
	```

2. `compileSdkVersion`と`targetSdkVersion`を`27`に設定しAndroid8.0で動作させると、以下のメッセージでクラッシュする場合があります。この場合、`compileSdkVersion`と`targetSdkVersion`を`26`にする必要があります。
	```
	java.lang.IllegalStateException: Only fullscreen activities can request orientation
	```

### Tapjoy SDKについて
1. Proguardを使用している場合は、Tapjoy SDKを使用する際に設定ファイルに次の行を追加してください。

	```
	-keep class com.tapjoy.** { *; }
	-keep class com.moat.** { *; }
	-keepattributes JavascriptInterface
	-keepattributes *Annotation*
	-keep class * extends java.util.ListResourceBundle {
	protected Object[][] getContents();
	}
	-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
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