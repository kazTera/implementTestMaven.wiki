## Implementation of DFP video reward mediation (deliver Geniee video reward under DFP)

By using mediation function of DFP, it can distribute video reward of Geniee SDK from DFP. 

## Preparation for implementation
For Video Reward Advertisement, the following implementation preparation is necessary.

- Google Play Services SDK
To use the Geniee ad SDK, you must install the Google Play Services SDK.
The Google Play Services SDK installation procedure is as follows.

1. Add the following to `dependencies` of` Module> build.gradle`.

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
 ```

  - If you have already installed the Google Play Services SDK, no addition is required.
    - Google Developers Official Site<br>
[Setting Up Google Play Services] (https://developers.google.com/android/guides/setup)
    - Make sure that it is added to `Dependencies` of` Project Structure`.
 
- Geniee SDK

	From the start guide below, you need to install Geniee SDK (`GNAdSDK`) in the application.<br>
[Start Guide] (The-Introduction-of-Advertising-SDK-English)
	
- AndroidManifest.xml

	Please set the following permissions to AndroidManifest.xml.
	
	```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
	```
	
- SDK for each add network and adapters
	
	It is necessary to set the SDK for each ad network and the adapter (`GNSRewardAdapter`) to distribute using Mediation function of DFP and Geniee SDK.<br>
	To set all the ad networks collectively, please refer to the following link introduction method.<br>
	[Bulk Implementation of All Ad Networks](RewardVideo-Ads-Integration-ADNW-All-For-Android-English)
	<br>

		
	Also, in order to use the ad network individually, please select the ad network link from the following and refer to the introduction method.

	| Ad Network　　　　　　　　　　　　　 | Verified version　　　　|
	|:-----------|------------:|
	| [maio](RewardVideo-Ads-Integration-ADNW-Maio-For-Android-English) | 1.1.1 |
	| [AppLovin](RewardVideo-Ads-Integration-ADNW-Applovin-For-Android-English) | 8.0.1 | 
	| [Unity Ads](RewardVideo-Ads-Integration-ADNW-UnityAds-For-Android-English) | 2.2.1 | 
	| [AdColony](RewardVideo-Ads-Integration-ADNW-AdColony-For-Android-English) | 3.3.3 | 
	| [CAReward](RewardVideo-Ads-Integration-ADNW-CAReward-For-Android-English) | 2.0.0 | 
	| [Tapjoy](RewardVideo-Ads-Integration-ADNW-Tapjoy-For-Android-English) | 11.12.2 | 
	| [Vungle](RewardVideo-Ads-Integration-ADNW-Vungle-For-Android-English) | 6.2.5 | 
	| [Nend](RewardVideo-Ads-Integration-ADNW-Nend-For-Android-English) | 4.0.4 | 
	| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-Android-English) | 5.2.1 | 
	
## Implementation of SDK for DFP Movie Reward Mediation
### When implementing with Maven
1.  Add the following to `allprojects> repositories` in` Project> build.gradle`.

	```
	allprojects {
		repositories {
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
			}
		}
	}
	```
    
2. Add the following to `dependencies` of` Module> build.gradle`.

	```
    dependencies {
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:1.0.0'
    }
	```

3. Implementation example

- Project>build.gradle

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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:1.0.0'
	    
	    // Nend
	    implementation 'com.android.support:recyclerview-v7:26.1.0'
	    implementation 'com.android.support:cardview-v7:26.1.0'
		
	    // Vungle
	    implementation 'com.google.android.gms:play-services-gcm:15.0.1'
    }
	```

## Introduce libraries manually
If it followed the `Installing libraries with Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

###  Placing the Local Library

1. Extract Geniee Android SDK.

2. Add GNSRewardAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNAdDFPRewardMediationAdapter` folder to the` libs` folder. <br>
	    - GNAdDFPRewardMediationAdapter-1.0.0.jar

  - Add to `dependencies` of` Module / build.gradle`.

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## Implementation of DFP video reward advertisement
You can mediate DFP by calling it with the UnitID of the video rewinding mediated in DFP's management screen. <br>
For details on how to implement DFP video reward, please refer to the following site. <br>
[https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video)