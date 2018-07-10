# Plugin導入手順
UnityへのGeniee 動画リワードDFP広告 SDK Unity Plugin導入手順を説明します。

1. Google Mobile Ads Unity pluginをUnityプロジェクトへインポート
1. GNSAdSDKDfpUnityPlugin-X.X.XをUnityプロジェクトへインポート
1. Plugin APIを使用し、動画リワード広告のイベントを登録
1. 破棄処理を追加
1. 動画リワード広告のロード
1. 動画リワード広告の表示

## 1. Google Mobile Ads Unity pluginをUnityプロジェクトへインポート
1. https://developers.google.com/admob/unity/start から Mobile Ads Unity pluginをダウンロード
1. Pluginを組み込むUnityプロジェクトを開きます。
1. メニューバーの Assets -> Import Package -> Custom Packageの順に選択します。
1. ダウンロードした`GoogleMobileAdsPlugin.unitypackage`ファイルを選択します。
1. すべてのファイルのチェックボックスがオンになっていることを確認して、`Import` をクリックします。

## 1. GNSAdSDKDfpUnityPlugin-X.X.XをUnityプロジェクトへインポート
1. Pluginを組み込むUnityプロジェクトを開きます。
1. メニューバーの Assets -> Import Package -> Custom Packageの順に選択します。
1. Distフォルダの`GNSAdSDKDfpUnityPlugin-X.X.X.unitypackage`ファイルを選択します。
1. 以下ファイルのチェックボックスがオンになっていることを確認して、`Import` をクリックします。


    * PlayServicesResolver
        * Editor
            * GNDependencies.xml
            * Google.IOSResolver_v1.2.61.0.dll
            * Google.JarResolver_v1.2.61.0.dll
            * Google.VersionHandler.dll
            * Google.VersionHandlerImpl_v1.2.61.0.dll
            * play-services-resolver_v1.2.61.0.txt
    * Plugins
        * Android
            * AndroidManifest.xml
            * GNSExtendsDfpUnityPlayerActivity.jar
            * mainTemplate.gradle
        * iOS(いらない？あとで確認20180709)
            * GNSUInterface.m
            * GNSUObjectCache.h
            * GNSUObjectCache.m
            * GNSURewardVideoAd.h
            * GNSURewardVideoAd.m
            * GNSUTypes.h

## 2. Plugin APIを使用し、動画リワード広告のイベントを登録
以下は、動画リワード広告を作成してイベントを登録するために必要なコードです。
イベントを登録する際は、動画のロードをする前に登録処理を完了させてください。

```
using GoogleMobileAds.Api;

...

static bool isRegistedRewardVideoEventHandler = false;
void RegistRewardVideoAdEventHandler()
{
    if (!isRegistedRewardVideoEventHandler)
    {
        // Get singleton reward based video ad reference.
        RewardBasedVideoAd rewardBasedVideo = RewardBasedVideoAd.Instance;
        // Called when an ad request has successfully loaded.
        rewardBasedVideo.OnAdLoaded += HandleRewardBasedVideoLoaded;
        // Called when an ad request failed to load.
        rewardBasedVideo.OnAdFailedToLoad += HandleRewardBasedVideoFailedToLoad;
        // Called when an ad is shown.
        rewardBasedVideo.OnAdOpening += HandleRewardBasedVideoOpened;
        // Called when the ad starts to play.
        rewardBasedVideo.OnAdStarted += HandleRewardBasedVideoStarted;
        // Called when the user should be rewarded for watching a video.
        rewardBasedVideo.OnAdRewarded += HandleRewardBasedVideoRewarded;
        // Called when the ad is closed.
        rewardBasedVideo.OnAdClosed += HandleRewardBasedVideoClosed;
        // Called when the ad click caused the user to leave the application.
        rewardBasedVideo.OnAdLeavingApplication += HandleRewardBasedVideoLeftApplication;
    }
    isRegistedRewardVideoEventHandler = true;
}
public void HandleRewardBasedVideoLoaded(object sender, EventArgs args)
{
    MonoBehaviour.print("HandleRewardBasedVideoLoaded event received");

}
public void HandleRewardBasedVideoFailedToLoad(object sender, AdFailedToLoadEventArgs args)
{
    MonoBehaviour.print(
        "HandleRewardBasedVideoFailedToLoad event received with message: "
                         + args.Message);
}
public void HandleRewardBasedVideoOpened(object sender, EventArgs args)
{
    MonoBehaviour.print("HandleRewardBasedVideoOpened event received");
}
public void HandleRewardBasedVideoStarted(object sender, EventArgs args)
{
    MonoBehaviour.print("HandleRewardBasedVideoStarted event received");
}
public void HandleRewardBasedVideoClosed(object sender, EventArgs args)
{
    MonoBehaviour.print("HandleRewardBasedVideoClosed event received");
}
public void HandleRewardBasedVideoRewarded(object sender, Reward args)
{
    string type = args.Type;
    double amount = args.Amount;
    RewardBasedVideoAd rewardBasedVideo = RewardBasedVideoAd.Instance;
    MonoBehaviour.print(
        "HandleRewardBasedVideoRewarded event received for "
        + amount.ToString() + " " + type + " " + rewardBasedVideo.MediationAdapterClassName());
}
public void HandleRewardBasedVideoLeftApplication(object sender, EventArgs args)
{
    MonoBehaviour.print("HandleRewardBasedVideoLeftApplication event received");
}


```
* RewardVideoAdインスタンスは、動画リワード広告を操作するためのシングルトンオブジェクトとなります。
* RewardVideoAdインスタンスがシングルトンオブジェクトのため、イベント重複を避けるためにイベント登録は1回だけにすることを推奨します。

`VideoRewardData` は下記プロパティを所持しています。
```
public class VideoRewardData : EventArgs
{
    // 名前
    // ※ iOSの場合は、常にnullとなります。
    public string AdName { get; set; }
    // 金額
    public double Amount { get; set; }
    // 種類
    public string Type { get; set; }
}
```

`VideoRewardFailedData` は下記プロパティを所持しています。
```
public class VideoRewardFailedData : EventArgs
{
    // アドネットワーク名
    // ※ iOSの場合は、常にnullとなります。
    public string AdnetworkName { get; set; }
    // コード
    public int Code { get; set; }
    // メッセージ
    public string Message { get; set; }
}
```

## 3. 破棄処理を追加
Androidの場合OnDestroy時に破棄処理を行うため、下記のようにApplication.Quitのコールバックを設定してください。
※ iOSのみ作成する場合は、必須ではありません。
```
using GNSAdSDK.Api;

...

void OnApplicationQuit()
{
    RewardVideoAd.Instance.DisposeAd();
}
```

## 4. 動画リワード広告のロード
以下は、動画リワード広告のロードに必要なコードです。
```
using GNSAdSDK.Api;

...

void LoadRewardVideoAd()
{
    string zoneId = "";
    #if UNITY_ANDROID
        zoneId = "ここにzoneIdを入れてください";
    #elif UNITY_IPHONE
        zoneId = "ここにzoneIdを入れてください";
    #endif
    RewardVideoAd rewardVideoAd = RewardVideoAd.Instance;
    rewardVideoAd.LoadAd(zoneId);
}
```
* RewardVideoAdインスタンスは、動画リワード広告を操作するためのシングルトンオブジェクトとなります。
* ロードには数秒以上かかることがあるので、早い段階で動画広告をロードしてください。
* １つの動画の再生完了後に別の動画を見せる場合、再びロードを行う必要があります。

## 5. 動画リワード広告の表示
以下は、動画リワード広告の表示に必要なコードです。動画のロードが完了されると`ShowAd()`の呼び出しが可能となります。
```
using GNSAdSDK.Api;

...

void ShowRewardVideoAd()
{
    RewardVideoAd rewardVideoAd = RewardVideoAd.Instance;
    // 動画が表示出来るか確認
    if (rewardVideoAd.IsLoaded())
    {
        // 動画の表示
        rewardVideoAd.ShowAd();
    }
}
```

## 6. 広告の事前呼び出しについて

広告表示後、事前に次の広告をロードしたい場合の注意点

報酬付与イベント(OnAdRewarded)内ではなく、広告クローズイベント(OnAdClosed)内へLoadAd(zoneId);を実装してください。


## 7. Androidパッケージ名について
Assets/Plugins/Android/AndroidManifest.xml内のpackage名は適宜修正ください。

```
 package="jp.co.geniee.GNSUnitySampleRewardVideo"
```
