## CARewardの一括実装

動画リワード広告のメディエーション設定をするための、CARewardの実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[動画リワード広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)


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
	- `libs` フォルダに`RewardVideo-Adnws-Android-SDK`の以下ファイルをコピーします。<br>	    - MediaSDK\_ver\_2\_0\_0.jar

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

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
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {	
		implementation fileTree(include: ['*.jar'], dir: 'libs')
		    
		// Geniee
		implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-CAReward:2.1.0'
    }
    
 ```

3. 実装例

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
	    implementation fileTree(include: ['*.jar'], dir: 'libs')
	    // Google SDK
	    implementation 'com.android.support:appcompat-v7:26.1.0'
	    implementation 'com.android.support.constraint:constraint-layout:1.1.0-alpha7'
	    implementation 'com.google.android.gms:play-services-ads:15.0.1'
		   
	    // Geniee
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.1.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-CAReward:2.1.0'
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
  - `libs` フォルダに`GNSRewardAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNSRewardAdapter-CAReward2.1.0.jar
  - `libs` フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。<br>
	    - MediaSDK\_ver\_2\_0\_0.jar
  - `Module/build.gradle`の`android`と`dependencies`に追加します。
	
		```
		dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
		}
		```
  - `Project Structure`の`Dependencies`に追加されていることを確認します。


</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

1. SDKが使用するアクティビティの情報を記述します。
    - マニフェストファイルの`<application>`に記述します。
    
	    ```
	    <!-- CAReward-->
	    <activity
	        android:name="jp.co.mediasdk.mscore.ui.pva.MSPVAActivity"
	        android:configChanges="orientation|keyboardHidden|screenSize"
	        android:hardwareAccelerated="true" />
		```
