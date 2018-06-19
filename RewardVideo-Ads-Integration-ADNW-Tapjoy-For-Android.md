## Tapjoyの一括実装

動画リワード広告のメディエーション設定をするための、Tapjoyの実装手順を記載します。
スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[動画リワード広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述
4. 注意事項

## Mavenでライブラリを導入する
1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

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
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {	
    	// Geniee
        implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter-Tapjoy:2.1.0'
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
  - libs フォルダに`GNSRewardAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNSRewardAdapter-Tapjoy2.1.0.jar
  - libs フォルダに`RewardVideo-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。<br>
  	    - tapjoyconnectlibrary-11.12.2.jar
  - `Module/build.gradle`の`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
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
    ```
    
 ## 注意事項
 1. Proguardを使用している場合は、設定ファイルに次の行を追加してください。

	```
	-keep class com.tapjoy.** { *; }
	-keep class com.moat.** { *; }
	-keepattributes JavascriptInterface
	-keepattributes *Annotation*
	-keep class * extends java.util.ListResourceBundle {
	protected Object[][] getContents();
	}
	-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
	public static final *** NULL;
	}
	-keepnames @com.google.android.gms.common.annotation.KeepName class *
	-keepclassmembernames class * {
	@com.google.android.gms.common.annotation.KeepName *;
	}
	-keepnames class * implements android.os.Parcelable {
	public static final ** CREATOR;
	}
	-keep class com.google.android.gms.ads.identifier.** { *; }
	-dontwarn com.tapjoy.**
	```

