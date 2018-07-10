# Androidパッケージビルド手順

下記ビルド手順に従って作成してください。

1. gradleでのライブラリ追加
    * Mavenでライブラリを導入する
    * 手動でのライブラリ追加
1. AndroidManifest.xmlの編集
    1. GNSAdSDKにUnityのActivityのライフサイクルを繋ぎ込み
    1. 各種アドネットワークを追加
1. ビルド手順

## 1. gradleでのライブラリ追加

### Mavenでライブラリを導入する

1. メニューバーの`File > Build Settings...`を開き、以下を設定してください。

	* Platform: `Android`
	* Build System: `Gradle`

2. 使用するファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。

	* AndroidManifest.xml
	* GNSExtendsDfpUnityPlayerActivity.jar
	* mainTemplate.gradle

3. 使用するAndroid Supportファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。

	* android.arch.core.common-1.1.0.jar
	* android.arch.core.runtime-1.1.0.aar
	* android.arch.lifecycle.common-1.1.0.jar
	* android.arch.lifecycle.livedata-core-1.1.0.aar
	* android.arch.lifecycle.runtime-1.1.0.aar
	* android.arch.lifecycle.viewmodel-1.1.0.aar
	* com.android.support.animated-vector-drawable-27.1.1.aar
	* com.android.support.appcompat-v7-27.1.1.aar
	* com.android.support.cardview-v7-27.1.1.aar
	* com.android.support.constraint.constraint-layout-1.1.2.aar
	* com.android.support.constraint.constraint-layout-solver-1.1.2.jar
	* com.android.support.customtabs-27.1.1.aar
	* com.android.support.percent-27.1.1.aar
	* com.android.support.recyclerview-v7-27.1.1.aar
	* com.android.support.support-annotations-27.1.1.jar
	* com.android.support.support-compat-27.1.1.aar
	* com.android.support.support-core-ui-27.1.1.aar
	* com.android.support.support-core-utils-27.1.1.aar
	* com.android.support.support-fragment-27.1.1.aar
	* com.android.support.support-media-compat-27.1.1.aar
	* com.android.support.support-v4-27.1.1.aar
	* com.android.support.support-vector-drawable-27.1.1.aar
	* com.google.android.gms.play-services-ads-15.0.1.aar
	* com.google.android.gms.play-services-ads-base-15.0.1.aar
	* com.google.android.gms.play-services-ads-identifier-15.0.1.aar
	* com.google.android.gms.play-services-ads-lite-15.0.1.aar
	* com.google.android.gms.play-services-base-15.0.1.aar
	* com.google.android.gms.play-services-basement-15.0.1.aar
	* com.google.android.gms.play-services-gass-15.0.1.aar
	* com.google.android.gms.play-services-gcm-15.0.1.aar
	* com.google.android.gms.play-services-iid-15.0.1.aar
	* com.google.android.gms.play-services-location-15.0.1.aar
	* com.google.android.gms.play-services-places-placereport-15.0.1.aar
	* com.google.android.gms.play-services-stats-15.0.1.aar
	* com.google.android.gms.play-services-tasks-15.0.1.aar

4. `PlayServicesResolver > Editor > GNDependencies` を開き、GNAdSDKを取得するために、以下を記述します。

	```
	    <!-- GNAdSDK -->
	    <androidPackage spec="jp.co.geniee.gnadsdk:GNAdSDK:3.1.0">
	    <androidSdkPackageIds>
	        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
	      </androidSdkPackageIds>
	      <repositories>
	        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
	      </repositories>
	    </androidPackage>
	
	```
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。

	* jp.co.geniee.gnadsdk.GNAdSDK-3.1.0.aar

6. `PlayServicesResolver > Editor > GNDependencies` を開き、以下を追記することで`GNSRewardAdapter`を導入します。アドネットワークによって、記載を変更します。

	<details><summary>全アドネットワークを一括で導入する場合</summary>

	```
	    <!-- GNSRewardAdapter All ADNW-->
	    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:2.1.0">
	    <androidSdkPackageIds>
	        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
	      </androidSdkPackageIds>
	      <repositories>
	        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
	        <repository>https://jitpack.io/</repository>
	        <repository>http://fan-adn.github.io/nendSDK-Android-lib/library/</repository>
	        <repository>https://imobile-maio.github.io/maven/</repository>
	        <repository>https://adcolony.bintray.com/AdColony/</repository>
	      </repositories>
	    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AdColony-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Amoad-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AppLovin-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-CAReward-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Maio-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Nend-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Tapjoy-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-UnityAds-2.1.0.aar
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Vungle-2.1.0.aar


	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.adcolony.sdk-3.3.3.aar
	* com.applovin.applovin-sdk-8.0.1.jar
	* com.evernote.android-job-1.2.0.aar
	* com.github.vungle.vungle-android-sdk-6.2.5.aar
	* com.google.code.gson.gson-2.7.jar
	* com.maio.android-sdk-1.1.1.aar
	* com.squareup.okhttp3.logging-interceptor-3.7.0.jar
	* com.squareup.okhttp3.okhttp-3.7.0.jar
	* com.squareup.okio.okio-1.12.0.jar
	* com.squareup.retrofit2.converter-gson-2.2.0.jar
	* com.squareup.retrofit2.retrofit-2.2.0.jar
	* com.tapjoy.tapjoy-android-sdk-11.12.2.aar
	* com.tonyodev.fetch.fetch-1.1.5.aar
	* com.unity3d.ads.unity-ads-2.2.0.aar
	* net.nend.android.nend-sdk-4.0.4.aar
	* net.vrallev.android.cat-1.0.5.aar
	
	`RewardVideo-Adnws-Android-SDK`から使用するアドネットワークのライブラリを Assets > Plugins > Android 直下に追加してください。
	
	* MediaSDK_ver_2_0_0.jar
	* AMoAd-5.2.1jar
	
	</details>

	<details><summary>Maioを導入する場合</summary>

	```
	<!-- GNSRewardAdapter Maio -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Maio:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
        <repository>https://imobile-maio.github.io/maven/</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Maio-2.1.0.aar


	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.maio.android-sdk-1.1.1.aar

	</details>

	<details><summary>AppLovinを導入する場合</summary>

	```
	<!-- GNSRewardAdapter AppLovin -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-AppLovin:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AppLovin-2.1.0.aar

	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.applovin.applovin-sdk-8.0.1.jar
		
	</details>

	<details><summary>UnityAdsを導入する場合</summary>

	```
	<!-- GNSRewardAdapter UnityAds -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-UnityAds:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-UnityAds-2.1.0.aar

	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.unity3d.ads.unity-ads-2.2.0.aar	
	</details>
	
	<details><summary>AdColonyを導入する場合</summary>

	```
    <!-- GNSRewardAdapter AdColony -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-AdColony:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
        <repository>https://adcolony.bintray.com/AdColony/</repository>
      </repositories>
    </androidPackage>
    ```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AdColony-2.1.0.aar


	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.adcolony.sdk-3.3.3.aar
	
	</details>

	<details><summary>CARewardを導入する場合</summary>

	```
    <!-- GNSRewardAdapter CAReward -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-CAReward:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-CAReward-2.1.0.aar
	
	`RewardVideo-Adnws-Android-SDK`から使用するアドネットワークのライブラリを Assets > Plugins > Android 直下に追加してください。
	
	* MediaSDK_ver_2_0_0.jar
	
	※ `RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。
	
	</details>

	<details><summary>Tapjoyを導入する場合</summary>

	```
    <!-- GNSRewardAdapter Tapjoy -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Tapjoy:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Tapjoy-2.1.0.aar

	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.tapjoy.tapjoy-android-sdk-11.12.2.aar		
	</details>

	<details><summary>Vungleを導入する場合</summary>

	```
	<!-- GNSRewardAdapter Vungle -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Vungle:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
        <repository>https://jitpack.io/</repository>
      </repositories>
    </androidPackage>-->
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Vungle-2.1.0.aar


	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* com.evernote.android-job-1.2.0.aar
	* com.github.vungle.vungle-android-sdk-6.2.5.aar
	* com.google.code.gson.gson-2.7.jar
	* com.squareup.okhttp3.logging-interceptor-3.7.0.jar
	* com.squareup.okhttp3.okhttp-3.7.0.jar
	* com.squareup.okio.okio-1.12.0.jar
	* com.squareup.retrofit2.converter-gson-2.2.0.jar
	* com.squareup.retrofit2.retrofit-2.2.0.jar
	* com.tonyodev.fetch.fetch-1.1.5.aar
	* net.vrallev.android.cat-1.0.5.aar
		
	</details>

	<details><summary>Nendを導入する場合</summary>

	```
    <!-- GNSRewardAdapter Nend -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Nend:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
        <repository>http://fan-adn.github.io/nendSDK-Android-lib/library/</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Nend-2.1.0.aar


	使用するアドネットワークSDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
	
	* net.nend.android.nend-sdk-4.0.4.aar

	</details>

	<details><summary>Amoadを導入する場合</summary>

	```
    <!-- GNSRewardAdapter Amoad -->
    <androidPackage spec="jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Amoad:2.1.0">
    <androidSdkPackageIds>
        <androidSdkPackageId>extra-geniee-repository</androidSdkPackageId>
      </androidSdkPackageIds>
      <repositories>
        <repository>https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository</repository>
      </repositories>
    </androidPackage>
	```
	
	使用するGeniss SDKファイルが Assets > Plugins > Android 直下に以下のライブラリが生成されていることを確認してください。
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Amoad-2.1.0.aar

	
	`RewardVideo-Adnws-Android-SDK`から使用するアドネットワークのライブラリを Assets > Plugins > Android 直下に追加してください。
	
	* AMoAd-5.2.1jar
	 
	※ `RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。

	</details>

### 手動でライブラリを導入する

`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。

<details><summary>手動導入手順はこちら</summary>

以下SDKをAssets > Plugins > Android 直下に追加してください。

* GNAdSDK-X.X.X.jar
* GNSRewardAdapter-AdColony-2.1.0.jar
* GNSRewardAdapter-Amoad-2.1.0.jar
* GNSRewardAdapter-AppLovin-2.1.0.jar
* GNSRewardAdapter-CAReward-2.1.0.jar
* GNSRewardAdapter-Maio-2.1.0.jar
* GNSRewardAdapter-Nend-2.1.0.jar
* GNSRewardAdapter-Tapjoy-2.1.0.jar
* GNSRewardAdapter-UnityAds-2.1.0.jar
* GNSRewardAdapter-Vungle-2.1.0.jar

`RewardVideo-Adnws-Android-SDK`から使用するアドネットワークのライブラリを Assets > Plugins > Android 直下に追加してください。

* AMoAd-5.2.1.jar
* MediaSDK_ver_2_0_0.jar
* VNG-moat-mobile-app-kit-2.2.0.jar
* adcolony-3.3.3.jar
* android-job-1.2.0.jar
* applovin-sdk-8.0.1.jar
* cat-1.0.5.jar
* converter-gson-2.2.0.jar
* fetch-1.1.5.jar
* gson-2.7.jar
* logging-interceptor-3.7.0.jar
* maio-1.1.1.aar
* nend-sdk-4.0.4.aar
* okhttp-3.7.0.jar
* okio-1.12.0.jar
* retrofit-2.2.0.jar
* tapjoyconnectlibrary-11.12.2.jar
* unity-ads-2.2.1.aar
* vungle-android-sdk-6.2.5.jar

※ `RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。
</details>

## 2. AndroidManifest.xmlの編集

Assets -> Plugins -> Android -> AndroidManifest.xml を編集します。

### GNSAdSDKにUnityのActivityのライフサイクルを繋ぎ込み

以下Activityを追加してください。

```
<activity android:name="jp.co.geniee.utgnsrewardvideo.ExtendsUnityPlayerActivity"
          android:label="@string/app_name"
          android:configChanges="orientation|keyboardHidden|screenSize"
          >
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    <meta-data android:name="unityplayer.UnityActivity" android:value="true" />
</activity>
```

### 各種アドネットワークを追加

追加したアドネットワークに応じて、以下を追加してください。

### adcolony
```
<!-- AdColony -->
 <activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
     android:configChanges="keyboardHidden|orientation|screenSize"
     android:hardwareAccelerated="true"/>
 <activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
     android:configChanges="keyboardHidden|orientation|screenSize"
     android:hardwareAccelerated="true"/>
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

### applovin
```
 <!-- AppLovin -->
 <activity android:name="com.applovin.adview.AppLovinInterstitialActivity" android:configChanges="orientation|screenSize"/>
 <activity android:name="com.applovin.adview.AppLovinConfirmationActivity" android:configChanges="orientation|screenSize"/>
 <meta-data
     android:name="applovin.sdk.key"
     android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
```

* AppLovinSDKキーを   android:value に加えてください。
    * Name:  applovin.sdk.key

### CAReward
```
 <!-- CAReward-->
 <activity
     android:name="jp.co.mediasdk.mscore.ui.pva.MSPVAActivity"
     android:configChanges="orientation|keyboardHidden|screenSize"
     android:hardwareAccelerated="true" />
```

### Tapjoy
```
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
```
アプリのアクティビティに同じ設定変更を追加する必要があります

```
android:configChanges="orientation|keyboardHidden|screenSize"
```

#### Vungle
マニフェストファイルにSDKが使用するパーミッションを記述します。
(記述がないもののみ追加してください。)

```
<!--Vungle Required Permissions-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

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

#### AMoad
```
 <!-- Amoad -->
 <activity android:name="com.amoad.AMoAdInterstitialVideoActivity" />
```


### 3. ビルド手順
1. メニューバーの File -> Build Settings の順に選択します。
1. Platform の Android を選択します。
1. BuildSystem: "Gradle"を選択します。
1. Bundle Identifierなどを編集していない場合は、 `Player Settings` を押し、必要な設定項目を編集してください。
2. `Player Settings>Publishing Settings`で`Minify`の設定を`None`にしてください。
1. `Build & Run`することでパッケージビルドの確認が出来ます。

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
  
  // onStopで処理を行うために、リスナーの処理を追加してください。
  @Override
  protected void onStop() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onStop();
    }
    super.onStop();
  }


  // 下記メソッドが定義されているリスナーを作ってください。
  public interface LifecycleListener {
    void onStart();

    void onResume();

    void onPause();

    void onStop();
  }
```

* インターフェース名の設定

```
    // クラス名は例で定義しています。作成したインターフェース名に置き換えてください。
    GNSAdSDK.Android.Utils.LifecycleListenerClassName = "jp.co.geniee.utgnsrewardvideo.ExtendsUnityPlayerActivity$LifecycleListener";
```

