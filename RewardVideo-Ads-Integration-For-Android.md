## 動画リワード広告の実装

動画リワード広告とは、アプリ内で使用可能なアイテムやポイントをユーザーに付与する代わりに、約15秒〜30秒程度の動画広告を表示する広告フォーマットです。 <br>
GenieeSDKでは、メディエーション機能により各アドネットワークの動画リワード広告を表示します。


## 実装準備
動画リワード広告では、以下の実装準備が必要です。

- Geniee SDK

	下記スタートガイドより、Geniee SDK(`GNAdSDK`) をアプリに導入する必要があります。  
	[スタートガイド](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)
	
- AndroidManifest.xml

	AndroidManifest.xmlに以下のパーミッションを設定して下さい。
	
	```
	<uses-permission android:name="android.permission.INTERNET" />
	<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
	<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
	<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
	<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
	```
- 各アドネットワーク用SDKとアダプター
	
	動画リワードでは、アドネットワーク毎のSDKの設定とアダプター(`GNSRewardAdapter`)の設定が必要です。<br>
	全アドネットワークを一括で設定するには、以下リンクの導入方法を参照して下さい。<br>
	[全アドネットワークの一括実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-All-For-Android)
	<br>

		
	また、アドネットワークを個別で利用するには、以下よりアドネットワークのリンクを選択して、導入方法を参照して下さい。

	| アドネットワーク　　　　　　　　　　　　　 | 検証済みバージョン　　　　|
	|:-----------|------------:|
	| [maio](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-Maio-For-Android) | 1.1.1 |
	| [AppLovin](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-Applovin-For-Android) | 8.0.1 | 
	| [Unity Ads](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-UnityAds-For-Android) | 2.2.1 | 
	| [AdColony](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-AdColony-For-Android) | 3.3.3 | 
	| [CAReward](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-CAReward-For-Android) | 2.0.0 | 
	| [Tapjoy](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-Tapjoy-For-Android) | 11.12.2 | 
	| [Vungle](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-Vungle-For-Android) | 6.2.5 | 
	| [Nend](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/RewardVideo-Ads-Integration-ADNW-Nend-For-Android) | 4.0.4 | 
	| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-Android) | 5.2.1 | 


## クラスとインタフェース
Android 動画広告配信には、下記クラスを使用します。

- GNSRewardVideoAd 非同期で動画リワード広告を取得、表示用クラス
- GNSRewardVideoAdListener リワード動画広告ロード、再生、リワード付与、終了処理用インタフェース

## 動画リワード広告の実装

1. `GNSVideoReward`をインポートします。


    ```
    import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAd;
import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAdListener;
import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardData;
import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardException;
    ```

2. `GNSRewardVideoAd`のインスタンスを`ZoneID`を指定して作成します。



    ```
   private GNSRewardVideoAd mReward;

   setContentView(R.layout.activity_main);
   mReward = new GNSRewardVideoAd("YOUR_SSP_APP_ID", MainActivity.this);
    ```

3. `GNAdVideoListener`インタフェースを実装します。

    
    ```
mReward.setRewardVideoAdListener(new GNSRewardVideoAdListener() {
	   @Override
	   public void rewardVideoAdDidReceiveAd() {
	       Log.i("GNSReward", "動画広告ロード成功");
	   }
	   @Override
	   public void rewardVideoAdDidStartPlaying(GNSVideoRewardData data) {
	       Log.i("GNSReward", "動画広告再生開始。(" + data.adName + ")");
	   }
	   @Override
	   public void didRewardUserWithReward(GNSVideoRewardData data) {
	       Log.i("GNSReward", "ユーザにリワードを付与。(" +
	       	data.adName + " " + 
	       	data.amount + data.type + ")");
	   }
	   @Override
	   public void rewardVideoAdDidClose(GNSVideoRewardData data) {
	       Log.i("GNSReward", "動画広告が閉じられた。(" + data.adName + ")");
	   }
	   @Override
	   public void didFailToLoadWithError(GNSVideoRewardException e) {
	       Log.i("GNSReward", "動画広告ロード失敗。(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
	   }
});

    ```


4. 動画リワードのloadRequestメソッドを実装します。
    
    ```
    mReward.loadRequest();
    ```

	- ロードリクエストには数秒以上かかることがあるので、早い段階で動画広告をリクエストしてください。
	- １つの動画の再生完了後に別の動画を見せる場合、再びロードリクエストを行う必要があります。

5. `canShow`メソッドで`loadRequest`メソッドが正常に完了したことを確認し、`show`メソッドで動画を表示します。

    
    ```
   if (mReward.canShow()) {
       mReward.show();
   } else {
       Log.i("GNSReward", "動画広告ロード中です。");
   }
    ```
	- showは必ずloadRequest実行後に実施するようにして下さい。   

6. コールバックメソッドのdidRewardUserWithRewardで、ユーザーに報酬を付与します。

	```  
	@Override
    public void didRewardUserWithReward(GNSVideoRewardData data) {
      Log.i("GNSReward", "ユーザにリワードを付与。(" + data.adName + " " + data.amount + data.type + ")"));
    }

	```
	
	- ジーニーの動画リワード広告で収益を最大化するためには、動画視聴者に報酬を与えることが重要です。GNSAdRewardメソッドには以下の項目が含まれます。

		- reward.type：SSPにおける報酬タイプの設定
		- reward.amount：SSPにおける報酬量の設定

7. Activityのライフサイクルを処理のつなぎ込みを実施します。このつなぎ込みは広告の停止や再開の制御に使われます。
    
    ```
	@Override
	protected void onStart() {
	   super.onStart();
	   if (mReward != null) {
	       mReward.onStart();
	   }
	}
	
	@Override
	protected void onResume() {
	   super.onResume();
	   if (mReward != null) {
	       mReward.onResume();
	   }
	}
	
	@Override
	protected void onPause() {
	   if (mReward != null) {
	       mReward.onPause();
	   }
	   super.onPause();
	}
	
	@Override
	protected void onStop() {
	   if (mReward != null) {
	       mReward.onStop();
	   }
	   super.onStop();
	}
	
	@Override
	protected void onDestroy() {
	   if (mReward != null) {
	       mReward.onDestroy();
	   }
	   super.onDestroy();
	}
	```


- アプリケーション全体で動画リワードを使用する場合
mReward.onDestroy()の実装は除外してください。 
mReward.onDestroy()を実装すると動画リワード内のデータが破棄されます。

