## Amoadの実装

動画リワード広告のメディエーション設定をするための、Amoadの実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[動画リワード広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)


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

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
	allprojects {
		repositories {        	
			// GenieeSDK
			maven { 
				url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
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
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Amoad:2.1.0'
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
	    - GNSRewardAdapter-Amoad2.1.0.jar
  - libs フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。
	    - AMoAd-5.2.1.jar
  - `Project/build.gradle`の`allprojects> repositories`に追加します。
  - `Module/build.gradle`の`dependencies`に追加します。
 ```
    dependencies {
    	implementation fileTree(include: ['*.jar'], dir: 'libs')
    	implementation 'com.android.support:appcompat-v7:27.1.1'
    	implementation 'com.android.support.constraint:constraint-layout:1.1.1'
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
    <!-- Amoad -->
    <activity android:name="com.amoad.AMoAdInterstitialVideoActivity" />
    ```
    
## 注意事項
注意事項はありません。