## Implementation of Nend

Describe the Nend implementation procedure for mediation setting of RewardVide advertisement.
For implementation of the startup guide and RewardVide advertisement, refer to the following implementation procedure. <br>
[Startup](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[Implementation of RewardVide advertisement](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)


Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.

	```
	allprojects {
		repositories {
	      	google()     	
			// GenieeSDK
			maven { 
				url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
			}
			// nendSDK
			maven {
			    url 'http://fan-adn.github.io/nendSDK-Android-lib/library'
			}
		}
	}
	```
    
2. Add the following to `dependencies` of `Module>build.gradle`.

 ```
    dependencies {
    	// Geniee
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Nend:2.1.0'
	    
	    // Nend
	    implementation 'com.android.support:recyclerview-v7:26.1.0'
	    implementation 'com.android.support:cardview-v7:26.1.0'
    }
 ```
 
## Manually install libraries

If you followed the `Introducing libraries in Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>
### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Placing the Local Library

1. Unzip Geniee Android SDK.

2. Add GNSRewardAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSRewardAdapter` folder to the `libs` folder. <br>
  
	    - GNSRewardAdapter-Nend2.1.0.jar
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
  	    - nend-sdk-4.0.4.aar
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
			 
			// Nend
			implementation(name:'nend-sdk-4.0.4', ext:'aar')
			implementation 'com.android.support:recyclerview-v7:26.1.0'
			implementation 'com.android.support:cardview-v7:26.1.0'
    		implementation 'com.android.support.constraint:constraint-layout:1.0.2'
		}
	    ```


</details>

## Description of manifest file
The manifest description is unnecessary.
