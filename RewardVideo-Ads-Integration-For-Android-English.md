## Implementation of RewardVideo advertisement

Video reward advertisement is an advertisement format that displays video advertisements of about 15 seconds to 30 seconds instead of giving users the items and points available in the application. <br>
In GenieeSDK, mediation function displays RewardVideo advertisement of each ad network.

## Preparation for implementation
For RewardVideo Advertisement, the following implementation preparation is necessary.


- Geniee SDK

	From the start guide below, you need to install Geniee SDK (`GNAdSDK`) in the application. 
	[StartGuide](Install-Android-SDK-English)
	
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
	
- Each Ad Network SDK and adapter
	
	For video rewarding, it is necessary to set the SDK for each ad network and the adapter (`GNSRewardAdapter`). <br>
	To set all the ad networks collectively, please refer to the following link introduction method. <br>
	[Bulk Implementation of All Ad Networks] (RewardVideo-Ads-Integration-ADNW-All-For-Android-English)
			
	Also, in order to use the ad network individually, please select the ad network link from the following and refer to the introduction method.
	
	
	| AD Network　　　　　　　　　　　　　 | Verified version　　　　|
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

## Classes and Interfaces
For Android video ad serving, we use the following classes.

- GNSRewardVideoAd Get video Reward advertisement asynchronously, display class
- GNSRewardVideoAdListener Reward video advertisement Interface for loading, playing, rewarding and terminating

## Implementation of RewardVideo reward advertisement


1. Import `GNSVideoReward`.


    ```
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAd;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAdListener;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardData;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardException;
    ```

2. Create an instance of `GNSRewardVideoAd` with` ZoneID`.

	```
   private GNSRewardVideoAd mReward;

   setContentView(R.layout.activity_main);
   mReward = new GNSRewardVideoAd("YOUR_SSP_APP_ID", MainActivity.this);
	```
	

3. Implement the GNAdVideoListener` interface.

	```
	mReward.setRewardVideoAdListener(new GNSRewardVideoAdListener() {
	   @Override
	   public void rewardVideoAdDidReceiveAd() {
	       Log.i("GNSReward", "Video ad load success");
	   }
	   @Override
	   public void rewardVideoAdDidStartPlaying(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Video ad playback start(" + data.adName + ")");
	   }
	   @Override
	   public void didRewardUserWithReward(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Give users a reward(" +
	       	data.adName + " " + 
	       	data.amount + data.type + ")");
	   }
	   @Override
	   public void rewardVideoAdDidClose(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Video ad has been closed(" + data.adName + ")");
	   }
	   @Override
	   public void didFailToLoadWithError(GNSVideoRewardException e) {
	       Log.i("GNSReward", "Video ad load failed.(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
	   }
	});

	```


4. Implement the videoReward loadRequest method.
    
    ```
    mReward.loadRequest();
    ```

	- Load requests can take several seconds or more, so please request video ads as soon as possible.
	- If you want to show another video after the completion of playback of one video, you need to make a load request again.

5. Confirm that `loadRequest` method completed successfully with` canShow` method and show movie with `show` method.

    
    ```
   if (mReward.canShow()) {
       mReward.show();
   } else {
       Log.i("GNSReward", "Video ad is loading");
   }
    ```
    
	- Be sure to perform the show after executing loadRequest.  

6. Reward the user with the callback method didRewardUserWithReward.

	```
	@Override
    public void didRewardUserWithReward(GNSVideoRewardData data) {
      Log.i("GNSReward", "Give users a reward(" + data.adName + " " + data.amount + data.type + ")"));
    }
	```
	
	- To maximize revenue with Genie's Video Rewards Advertisement it is important to remunerate video viewers. The GNSAdReward method contains the following items:

		- reward.type: Set reward type in SSP
		- reward.amount: setting reward amount at SSP


7. We will link the activity life cycle to the process. This stitching is used to control stop and restart of advertisements.
    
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


- When using video rewind for the whole application
Please exclude the implementation of mReward.onDestroy ().
Implementing mReward.onDestroy () destroys the data in the video reward.

