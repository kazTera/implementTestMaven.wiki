## Bulk implementation of all ad networks


Describe the procedure for bulk implementation of all ad networks for mediation setting of video reward advertisement.
For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure. <br>
[[Startup|The Introduction of Advertising SDK-english]]<br>
[[Implementation of RewardVide advertisement|RewardVideo-Ads-Integration-For-Android-English]]


Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven
1. Download Geniee Adapter SDK

	- Download Geniee Android SDK from the following URL.
	 **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**
	- For the necessary `RewardVideo-Adnws-Android-SDK` please contact your sales representative.
	- If the `libs` folder does not exist, create it as necessary.
	- Copy the following file of `RewardVideo-Adnws-Android-SDK` to the `libs` folder.
	    - AMoAd-5.2.1.jar
	    - MediaSDK\_ver\_2\_0\_0.jar

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.
		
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
    
2. Add the following to `dependencies` of `Module>build.gradle`.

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
 
## Manually install libraries

If you followed the `Introducing libraries in Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

Please check with your sales representative for `Reward Video - Adnws - Android - SDK` required for` manually installing libraries `.

### Placing the Local Library

1. Unzip Geniee Android SDK.

2. Add GNSRewardAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSRewardAdapter` folder to the `libs` folder. <br>
  
	    - GNSRewardAdapter-AdColony2.1.0.jar
	    - GNSRewardAdapter-Amoad2.1.0.jar
	    - GNSRewardAdapter-AppLovin2.1.0.jar
	    - GNSRewardAdapter-CAReward2.1.0.jar
	    - GNSRewardAdapter-Maio2.1.0.jar
	    - GNSRewardAdapter-Nend2.1.0.jar
	    - GNSRewardAdapter-Tapjoy2.1.0.jar
	    - GNSRewardAdapter-UnityAds2.1.0.jar
	    - GNSRewardAdapter-Vungle2.1.0.jar
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
  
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

	    
  - Copy the following folder under the `RewardVideo-Adnws-Android-SDK>AdColony` folder to the `libs` folder. <br>
 
	    - arm64-v8a
	    - armeabi
	    - armeabi-v7a
	    - x86
	    - x86_64

	    
  - Add it to `allprojects>repositories` in `Project/build.gradle`.

  	  ```
		allprojects {
		    repositories {
		        flatDir {
		            dirs 'libs'
		        }
		    }
		 }
  	  ```

  - Add it to `android` and `dependencies` of `Module/build.gradle`.
		
			 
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


## Description of manifest file
Write the necessary information in the manifest file AndroidManifest.xml.

1. Describe the activity information used by the SDK.
   
    - Write it in `<application>` of the manifest file.
    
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


2. Enter the AppLovin key

    - To use AppLovin, enter the key specified in `YOUR_APPLOVIN_SDK_KEY_HERE`.

    
		```
		<meta-data
		        android:name="applovin.sdk.key"
		        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
		
		```
	
3. If you followed the procedure `Installing libraries with Maven`, you do not need to perform this step.
	
	
	<details><summary>Manual introduction procedure here</summary>
	
    - Describe the activity information used by the SDK in `<application>` in the manifest file.
	    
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
	
    - Describe the permissions that the SDK uses in the manifest file.

	    ```
	    <!--Vungle Required Permissions-->
	    <uses-permission android:name="android.permission.INTERNET" />
	    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
	    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
	    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
	    <uses-permission android:name="android.permission.WAKE_LOCK" />
	    ```
	</details>
