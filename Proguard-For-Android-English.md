## Proguard setting

### Proguard setting of Geniee SDK
To obfuscate the project using Geniee SDK, add the setting of -keep class as follows.

```
# Geniee SDK
-keep class jp.co.geniee.** { *; }
-dontwarn jp.co.geniee.**
```

### Proguard settings for video reward

When using RewardVideo, you need to set Proguard settings for each ad network in addition to the above settings.


#### Proguard settings for all ad networks


```
# AdColony SDK
## For communication with AdColony's WebView
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}

## Keep ADCNative class members unobfuscated
-keepclassmembers class com.adcolony.sdk.ADCNative** {
    *;
}

## For removing warnings due to lack of Multi-Window support
-dontwarn android.app.Activity


# Tapjoy
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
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


# Vungle SDK
## Vungle
-keep class com.vungle.warren.** { *; }

## Evernote
-dontwarn com.evernote.android.job.gcm.**
-dontwarn com.evernote.android.job.GcmAvailableHelper

-dontwarn com.google.android.gms.ads.identifier.**

-keep public class com.evernote.android.job.v21.PlatformJobService
-keep public class com.evernote.android.job.v14.PlatformAlarmService
-keep public class com.evernote.android.job.v14.PlatformAlarmReceiver
-keep public class com.evernote.android.job.JobBootReceiver
-keep public class com.evernote.android.job.JobRescheduleService

-dontwarn org.codehaus.mojo.animal_sniffer.IgnoreJRERequirement
-keep class com.google.android.gms.internal.** { *; }

## Moat SDK
-keep class com.moat.** { *; }
-dontwarn com.moat.**


# Nend SDK
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```


#### Individual ad network settings
It is unnecessary to set it when `all the ad network Proguard setting` is carried out.

<details><summary> Individual ad network settings</summary>

#### Maio only Proguard settings
- Proguard setting is unnecessary.

#### AppLovin only Proguard settings
- Proguard setting is unnecessary.

#### Unity Ads only Proguard settings
- Proguard setting is unnecessary.

#### AdColony only Proguard settings

<details><summary> AdColony only</summary>

```
# AdColony SDK
## For communication with AdColony's WebView
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}

## Keep ADCNative class members unobfuscated
-keepclassmembers class com.adcolony.sdk.ADCNative** {
    *;
}

## For removing warnings due to lack of Multi-Window support
-dontwarn android.app.Activity
```

</details>

#### CAReward only Proguard settings
- Proguard setting is unnecessary.

#### Tapjoy only Proguard settings

<details><summary> Tapjoy only</summary>

```
# Tapjoy
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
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
</details>

#### Vungle only Proguard settings

<details><summary> Vungle only</summary>

```
# Vungle SDK
## Vungle
-keep class com.vungle.warren.** { *; }

## Evernote
-dontwarn com.evernote.android.job.gcm.**
-dontwarn com.evernote.android.job.GcmAvailableHelper

-dontwarn com.google.android.gms.ads.identifier.**

-keep public class com.evernote.android.job.v21.PlatformJobService
-keep public class com.evernote.android.job.v14.PlatformAlarmService
-keep public class com.evernote.android.job.v14.PlatformAlarmReceiver
-keep public class com.evernote.android.job.JobBootReceiver
-keep public class com.evernote.android.job.JobRescheduleService

-dontwarn org.codehaus.mojo.animal_sniffer.IgnoreJRERequirement
-keep class com.google.android.gms.internal.** { *; }

## Moat SDK
-keep class com.moat.** { *; }
-dontwarn com.moat.**
```
</details>

#### Nend only Proguard settings
<details><summary> Nend only</summary>
	
```
# Nend SDK
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```
	
</details>

#### AMoAd only Proguard settings
- Proguard setting is unnecessary.

</details>
</details>
