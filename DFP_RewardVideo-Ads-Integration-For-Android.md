## DFP動画リワードメディエーションの実装（DFP配下でGenieeの動画リワードを配信する）


DFPのメディエーション機能を使用することで、Geniee SDKの動画リワードをDFPから配信することができます。

## 実装準備
動画リワード広告では、以下の実装準備が必要です。

- Google Play Services SDK
Geniee 広告SDKを使用するには、Google Play Services SDKを必ず導入する必要があります。
Google Play Services SDKの導入手順は以下の通りです。

1. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
 ```
 
  - Google Play Services SDKを既に導入済み場合、追加は必要ありません。
    - Google Developers公式サイト[Setting Up Google Play Services](https://developers.google.com/android/guides/setup)
    - `Project Structure`の`Dependencies`に追加されていることを確認します。

- Geniee SDK

	下記スタートガイドより、Geniee SDK(`GNAdSDK`) をアプリに導入する必要があります。  
	[スタートガイド](Install-Android-SDK)
	
- AndroidManifest.xml

	AndroidManifest.xmlに以下のパーミッションを設定して下さい。
	
	```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
	```
	
- 各アドネットワーク用SDKとアダプター
	
	DFPのメディエーション機能とGeniee SDKを使用して配信する、アドネットワーク毎のSDKの設定とアダプター(`GNSRewardAdapter`)の設定が必要です。<br>
	全アドネットワークを一括で設定するには、以下リンクの導入方法を参照して下さい。<br>
	[全アドネットワークの一括実装](RewardVideo-Ads-Integration-ADNW-All-For-Android)
	<br>

		
	また、アドネットワークを個別で利用するには、以下よりアドネットワークのリンクを選択して、導入方法を参照して下さい。

	| アドネットワーク　　　　　　　　　　　　　 | 検証済みバージョン　　　　|
	|:-----------|------------:|
	| [maio](RewardVideo-Ads-Integration-ADNW-Maio-For-Android) | 1.1.1 |
	| [AppLovin](RewardVideo-Ads-Integration-ADNW-Applovin-For-Android) | 8.0.1 | 
	| [Unity Ads](RewardVideo-Ads-Integration-ADNW-UnityAds-For-Android) | 2.2.1 | 
	| [AdColony](RewardVideo-Ads-Integration-ADNW-AdColony-For-Android) | 3.3.3 | 
	| [CAReward](RewardVideo-Ads-Integration-ADNW-CAReward-For-Android) | 2.0.0 | 
	| [Tapjoy](RewardVideo-Ads-Integration-ADNW-Tapjoy-For-Android) | 11.12.2 | 
	| [Vungle](RewardVideo-Ads-Integration-ADNW-Vungle-For-Android) | 6.2.5 | 
	| [Nend](RewardVideo-Ads-Integration-ADNW-Nend-For-Android) | 4.0.4 | 
	| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-Android) | 5.2.1 | 
	
## DFP動画リワードメディエーション用SDKの実装
### Mavenで実装する場合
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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:1.0.0'
    }
	```

3. 実装例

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

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>
### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSRewardAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNAdDFPRewardMediationAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNAdDFPRewardMediationAdapter-1.0.0.jar

  - `Module/build.gradle`の`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## DFP動画リワード広告の実装
DFPの管理画面でメディエーション設定した動画リワードのUnitIDで呼び出すことで、DFPのメディエーションすることが可能です。<br>
DFPの動画リワードの実装方法については、以下のサイトを参考にしてください。<br>
[https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video)