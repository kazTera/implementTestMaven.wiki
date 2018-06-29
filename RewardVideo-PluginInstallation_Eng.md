# Plugin Installation Procedure
I will explain the procedure for installing Plugin to Unity.

1. Import GNSAdSDKUnityPlugin-X.X.X to Unity project
1. Register events for video reward advertisement using Plugin API
1. Add discard processing
1. Load video reward advertisement
1. Display of video reward advertisement

## 1. Import GNSAdSDKUnityPlugin-X.X.X to Unity project
1. Open the Unity project that incorporates the plugin.
1. Select Assets -> Import Package -> Custom Package from the menu bar.
1. Select the `GNSAdSDKUnityPlugin-X.X.X.unitypackage` file in the Dist folder.
1. Make sure all files' checkboxes are checked and click `Import`.

## 2. Using the Plugin API, register events for video reward advertisement
The code below is necessary to create a video reward advertisement and register an event.
When registering an event, please complete the registration process before loading the movie.


```
using GNSAdSDK.Api;

...

private static bool isRegistedRewardVideoEventHandler = false;

private void RegistRewardVideoAdEventHandler ()
{
    if (! isRegistedRewardVideoEventHandler) {
        RewardVideoAd rewardVideoAd = RewardVideoAd.Instance;

        rewardVideoAd.OnAdLoaded + = (object sender, System.EventArgs args) => {
            / / Processing when loading video reward ads is complete
        };
        rewardVideoAd.OnAdStarted + = (object sender, VideoRewardData args) => {
            // Processing when video reward advertisement is played
            / / * For iOS only, an instance of VideoRewardData with all properties empty is passed to args.
        };
        rewardVideoAd.OnAdRewarded + = (object sender, VideoRewardData args) => {
            / / Processing when reward is given to user
        };
        rewardVideoAd.OnAdClosed + = (object sender, VideoRewardData args) => {
            // Processing when the video reward ad is closed
            / / * For iOS only, an instance of VideoRewardData with all properties empty is passed to args.
        };
        rewardVideoAd.OnAdFailedToLoad + = (object sender, VideoRewardFailedData args) => {
            // Processing when loading video reward advertisement fails
        };
    }
    isRegistedRewardVideoEventHandler = true;
}
```
* The RewardVideoAd instance is a singleton object for manipulating video reward advertisements.
* Since RewardVideoAd instance is a singleton object, we recommend that you register events only once to avoid event duplication.

`VideoRewardData` possesses the following properties.

```
public class VideoRewardData: EventArgs
{
    // name
    // * For iOS, it is always null.
    public string AdName {get; set;}
    // Amount of money
    public double Amount {get; set;}
    // type
    public string Type {get; set;}
}
```

`VideoRewardFailedData` possesses the following properties.

```
public class VideoRewardFailedData: EventArgs
{
    // Ad network name
    // * For iOS, it is always null.
    public string AdnetworkName {get; set;}
    // code
    public int Code {get; set;}
    // Message
    public string Message {get; set;}
}
```

## 3. Add destruction processing
For Android In order to perform discard processing at OnDestroy, please set the Application.Quit callback as follows.
* It is not mandatory when creating only iOS.

```
using GNSAdSDK.Api;

...

void OnApplicationQuit() {
    RewardVideoAd.Instance.DisposeAd();
}
```

## 4. Load video reward advertisement
Below is the code necessary for loading video reward ads.

```
using GNSAdSDK.Api;

...

private void LoadRewardVideoAd ()
{
    #if UNITY_ANDROID
        string zoneId = "Please insert zoneId here";
    #elif UNITY_IPHONE
        string zoneId = "Please insert zoneId here";
    # else
        string zoneId = "dummy";
    # endif

    RewardVideoAd rewardVideoAd = RewardVideoAd.Instance;
    rewardVideoAd.LoadAd (zoneId);
}
```
* The RewardVideoAd instance is a singleton object for manipulating video reward advertisements.
* Loading may take more than a few seconds, please load video ads early.
* If you want to show another movie after the completion of playback of one movie, you need to load again.


## 5. Display video reward advertisement
The code below is necessary for displaying video reward advertisement. After loading the movie, you can call `ShowAd ()`.

```
using GNSAdSDK.Api;

...

private void ShowRewardVideoAd()
{
   RewardVideoAd rewardVideoAd = RewardVideoAd.Instance;

    // Check if the animation can be displayed
    if (rewardVideoAd.IsLoaded ()) {
        // Display video
        rewardVideoAd.ShowAd ();
    }
}
```


## 6. About pre-call advertisement

Points to note when you want to load the next ad before showing advertisement

Implement LoadAd (zoneId); into the ad close event (OnAdClosed), not within the reward grant event (OnAdRewarded).

## Package build

Please refer to the following.

[Package Build Procedure] (BuildPackage.md)