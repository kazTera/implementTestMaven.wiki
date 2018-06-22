## Implementation of AdColony

Describe the AdColony implementation procedure for mediation setting of RewardVide advertisement.
For implementation of the startup guide and RewardVide advertisement, refer to the following implementation procedure. <br>
[[Startup|The Introduction of Advertising SDK-english]]<br>
[[Implementation of RewardVide advertisement|RewardVideo-Ads-Integration-For-Android-English]]


Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven
1. Add the following to `allprojects>repositories` in `Project>build.gradle`.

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
    
2. Add the following to `dependencies` of `Module>build.gradle`.

	```
	dependencies {	
	    // Geniee
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Vungle:2.1.0'
	    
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
	    - GNSRewardAdapter-Vungle2.1.0.jar
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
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

  - Add it to `android` and `dependencies` of `Module/build.gradle`.

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')		
		// Vungle
		implementation 'com.google.android.gms:play-services-gcm:15.0.1'
	}
	```

</details>


## Description of manifest file
Write the necessary information in the manifest file AndroidManifest.xml.

1. If you followed the procedure `Installing libraries with Maven`, you do not need to perform this step.
	
	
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
    
