## Proguard設定

### Geniee SDKのProguard設定
Geniee SDKを利用したプロジェクトを難読化する場合は、以下のように-keep classの設定を追加してください。

```
# Geniee SDK
-keep class jp.co.geniee.** { *; }
-dontwarn jp.co.geniee.**
```

### 動画リワードのProguard設定
動画リワードを利用する場合には上記設定に加え、各アドネットワークのProguard設定をする必要があります。

#### 全アドネットワークのProguard設定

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


#### 各アドネットワーク個別設定
`全アドネットワークのProguard設定`を実施している場合は設定不要です。
<details><summary>各アドネットワーク個別設定</summary>

#### MaioのみのProguard設定
Proguard設定は不要です。

#### AppLovinのみのProguard設定
<details><summary> AppLovinのみ</summary>
	```
	
	```
</details>

#### Unity AdsのみのProguard設定
Proguard設定は不要です。

#### AdColonyのみのProguard設定

<details><summary> AdColonyのみ</summary>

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

#### CARewardのみのProguard設定
Proguard設定は不要です。

#### TapjoyのみのProguard設定

<details><summary> Tapjoyのみ</summary>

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

#### VungleのみのProguard設定

<details><summary> Vungleのみ</summary>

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

#### NendのみのProguard設定
<details><summary> Nendのみ</summary>

```
# Nend SDK
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

</details>

#### AMoAdのみのProguard設定
Proguard設定は不要です。

</details>
</details>
