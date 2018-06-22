## Implementation of Maio

Describe the Maio implementation procedure for mediation setting of RewardVide advertisement.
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
		// GenieeSDK
		maven { 
			url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
		}
		// Maio SDK
		maven{
		    url "https://imobile-maio.github.io/maven"
		}
	
	}    
 ```
    
2. Add the following to `dependencies` of `Module>build.gradle`.

 ```
    dependencies {	
    	 // Geniee
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Maio:2.1.0'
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
			// Maio SDK
			maven{
			    url "https://imobile-maio.github.io/maven"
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
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Maio:2.1.0'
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
	    - GNSRewardAdapter-Maio2.1.0.jar
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
	    - maio-1.1.1.aar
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
  - Add it to `dependencies` of `Module/build.gradle`.

  	  ```
	    dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
	    	
			// Maio AAR integration
			implementation(name: 'maio-1.1.1', ext: 'aar')
		}
  	  ```


</details>


## Description of manifest file
The manifest description is unnecessary.
