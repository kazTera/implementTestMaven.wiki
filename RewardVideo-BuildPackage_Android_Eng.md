# Android package build instructions



Please follow the build procedure below.

1. Library addition with gradle
1. Manual library addition
1. Edit AndroidManifest.xml
1. Build procedure

## 1. Addition of library with gradle

<br/>

Introducing libraries with gradle

1. Open `File>Build Settings` on the menu bar and set the following.

	* Platform: `Android`
	* Build System: `Gradle`

2. Make sure that the following library is created under Assets> Plugins> Android file to be used.

	* AndroidManifest.xml
	* GNSExtendsUnityPlayerActivity.jar
	* mainTemplate.gradle

3. Make sure that the Android Support file to be used has the following library created under Assets> Plugins> Android.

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

4. Open `PlayServicesResolver > Editor > GNDependencies` and get the following to get GNAdSDK.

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
	Please make sure that the Geniss SDK file to be used has the following library created under Assets> Plugins> Android.

	* jp.co.geniee.gnadsdk.GNAdSDK-3.1.0.aar

6. Open `PlayServicesResolver>Editor> GNDependencies` and add` GNSRewardAdapter` by adding the following. We will change the description by Ad Network.

	<details><summary>When installing all the ad networks collectively</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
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


	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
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
	
	Please add the library of the ad network to be used from `RewardVideo-Adnws-Android-SDK` to `Assets> Plugins>Android` directory.
	
	* MediaSDK_ver_2_0_0.jar
	* AMoAd-5.2.1jar
		
	※ For details on `RewardVideo-Adnws-Android-SDK`, please contact your sales representative.

	</details>

	<details><summary>Introduction of Maio</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
			
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Maio-2.1.0.aar


	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* com.maio.android-sdk-1.1.1.aar

	</details>

	<details><summary>Introduction of AppLovin</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AppLovin-2.1.0.aar

	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* com.applovin.applovin-sdk-8.0.1.jar
		
	</details>

	<details><summary>Introduction of UnityAds</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-UnityAds-2.1.0.aar

	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* com.unity3d.ads.unity-ads-2.2.0.aar	
	</details>
	
	<details><summary>Introduction of AdColony</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-AdColony-2.1.0.aar


	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* com.adcolony.sdk-3.3.3.aar
	
	</details>

	<details><summary>Introduction of CAReward</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-CAReward-2.1.0.aar
	
	Please add the library of the ad network to be used from `RewardVideo-Adnws-Android-SDK` to `Assets> Plugins>Android` directory.
	
	* MediaSDK_ver_2_0_0.jar
	
	※ For details on `RewardVideo-Adnws-Android-SDK`, please contact your sales representative.
	
	</details>

	<details><summary>Introduction of Tapjoy</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
	
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Tapjoy-2.1.0.aar

	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* com.tapjoy.tapjoy-android-sdk-11.12.2.aar		
	</details>

	<details><summary>Introduction of Vungle</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Vungle-2.1.0.aar


	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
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

	<details><summary>Introduction of Nend</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Nend-2.1.0.aar


	Please confirm that the following network is created under `Assets>Plugins>Android` for the ad network SDK file to be used.
	
	* net.nend.android.nend-sdk-4.0.4.aar

	</details>

	<details><summary>Introduction of Amoad</summary>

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
	
	Please make sure that the Geniss SDK file to be used has the following library created under `Assets> Plugins>Android`.
		
	* jp.co.geniee.gnsrewardadapter.GNSRewardAdapter-Amoad-2.1.0.aar

	
	Please add the library of the ad network to be used from `RewardVideo-Adnws-Android-SDK` to `Assets> Plugins>Android` directory.
	
	* AMoAd-5.2.1jar
	 
	※ For details on `RewardVideo-Adnws-Android-SDK`, please contact your sales representative.

	</details>

### Manually install libraries

If you followed the `Installing libraries with Maven` procedure, you do not need to do this step.

<details><summary>Click here for the manual installation procedure</summary>

Please add SDK below Assets> Plugins> directly under Android.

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

Please add the library of the ad network to be used from `RewardVideo-Adnws-Android-SDK` to Assets> Plugins> directly under Android.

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

※ For details on `RewardVideo-Adnws-Android-SDK`, please contact your sales representative.
</details>

## 2. Edit AndroidManifest.xml

Edit Assets -> Plugins -> Android -> AndroidManifest.xml.

Add the following depending on the added ad network.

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

Add the necessary folders in the armeabi, armeabi-v7a, arm64-v8a, x86_64, and x86 folder under the AdColony directory to the project's libs.

Please add the following setting to the dependencies of the module's build.gradle and the property of the android.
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

* Add AppLovinSDK key to `android: value`.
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
We need to add the same configuration changes to the activities of the app
```
android:configChanges="orientation|keyboardHidden|screenSize"
```

#### Vungle
The following AndroidManifest settings are unnecessary when introduced with Maven.

Describe the permissions that the SDK uses in the manifest file.
(Please add only those without description.)

```
<!--Vungle Required Permissions-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

The following AndroidManifest settings are unnecessary when introduced with Maven.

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


### 3. Build procedure
1. Select File -> Build Settings from the menu bar.
1. Select Platform's Android.
1. BuildSystem: Select "Gradle".
1. If you have not edited Bundle Identifier etc., press `Player Settings` and edit the necessary setting items.
2. Set `Minify` setting to` None` in `Player Settings> Publishing Settings`.
1. You can check the package build by `Build & Run`.

* Unity Preferences -> If you do not describe the paths of `SDK` and` JDK` of External Tools, please write before you create the package. <br>
* If you set Proguard, you can not Build from Unity.

### When using your own Activity

This UnityPlugin uses the Activity which inherited UnityPlayerActivity so that ad processing can be done when OnStart, OnResume, OnPause of Android Lifecycle. .
If you want to use your own Activity, add the following method and interface to your own Activity. .
And please set the interface name before doing ad processing (loading advertisement etc.).


- Method, interface to add to Activity

```
  private LifecycleListener lifecycleListener;

  // Method to set the Listener. Method names and parameters are as follows and do not change.
  public void setLifecycleListener(LifecycleListener listener) {
    this.lifecycleListener = listener;
  }

  // Add listener processing to do processing on onStart.
  @Override
  protected void onStart() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onStart();
    }
    super.onStart();
  }

  // Add listener processing to do processing with onResume.
  @Override
  protected void onResume() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onResume();
    }
    super.onResume();
  }

  // Add listener processing to do processing with onPause.
  @Override
  protected void onPause() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onPause();
    }
    super.onPause();
  }

  // Add listener processing to do processing with onStop.
  @Override
  protected void onStop() {
    if (this.lifecycleListener != null) {
      this.lifecycleListener.onStop();
    }
    super.onStop();
  }

  // Please make a listener with the following three methods defined.
  public interface LifecycleListener {
    void onStart();

    void onResume();

    void onPause();
    
    void onStop();
  }
```

* Setting the interface name


```
    // The class name is defined in the example. Please replace it with the name of the created interface.
    GNSAdSDK.Android.Utils.LifecycleListenerClassName = "jp.co.geniee.utgnsrewardvideo.ExtendsUnityPlayerActivity$LifecycleListener";
```

