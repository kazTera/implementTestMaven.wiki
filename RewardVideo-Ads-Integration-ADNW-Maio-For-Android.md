## Maioの実装

動画リワード広告のメディエーション設定をするための、Maioの実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[動画リワード広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)

実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述

## Mavenでライブラリを導入する
1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
allprojects {
    		// GenieeSDK
			maven { 
				url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
			}
		    // Maio SDK
		    maven{
		        url "https://imobile-maio.github.io/maven"
		    }

		}
}
    
 ```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {	
    	  // Geniee
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Maio:2.1.0'
    }
    
 ```

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>
### Geniee SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSRewardAdapterを追加します。
  - libs フォルダーが存在しない場合、必要に応じて作成します。
  - libs フォルダに GNSRewardAdapterの以下ファイルをコピーします。
	    - GNSRewardAdapter-Maio2.1.0.jar
  - libs フォルダに GNSRewardAdapterの以下ファイルをコピーします。	    - maio-1.1.1.aar
  - `Project/build.gradle`の`allprojects> repositories`に追加します。

  
  	  ```
	    allprojects {
		    repositories {
		        flatDir {
		            dirs 'libs'
		        }
		    }
		 }
  	  ```
  - `Module/build.gradle`の`dependencies`に追加します。

  	  ```
	    dependencies {
	    	implementation fileTree(include: ['*.jar'], dir: 'libs')
	    	
		    // Maio AAR integration
		    implementation(name: 'maio-1.1.1', ext: 'aar')
		}
  	  ```
  - `Project Structure`の`Dependencies`に追加されていることを確認します。

![image](images/add-sdk.png)

```

```
![image](images/build-path.png)

</details>


## マニフェストファイルの記述
マニフェストの記述は不要です。