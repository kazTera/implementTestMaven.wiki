## Implementation of Applovin

Describe the Applovin implementation procedure for mediation setting of RewardVide advertisement.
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
		// GenieeSDK
		maven { 
			url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
		}
	}
}
 ```
    
2. Add the following to `dependencies` of `Module>build.gradle`.

 ```
    dependencies {	
    	// Geniee
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Applovin:2.1.0'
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
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Applovin:2.1.0'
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
		}
	}
    
 ```

- Module>build.gradle

 ```
	dependencies {	
		 // Google SDK
	    implementation 'com.android.support:appcompat-v7:26.1.0'
	    implementation 'com.android.support.constraint:constraint-layout:1.1.0-alpha7'
	    implementation 'com.google.android.gms:play-services-ads:15.0.1'
		   
		 // Geniee
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-CAReward:2.1.0'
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
	    - GNSRewardAdapter-AppLovin2.1.0.jar
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
	    - applovin-sdk-8.0.1.jar
  - Add it to `dependencies` of `Module/build.gradle`.

	```   	
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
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
		```


2. Enter the AppLovin key

    - To use AppLovin, enter the key specified in `YOUR_APPLOVIN_SDK_KEY_HERE`.

		```
		<meta-data
		        android:name="applovin.sdk.key"
		        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
			
		```
	