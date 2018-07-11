## Debugログについて

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようお願いします。

## バナー広告
### ログ出力フラグの設定一覧

| ログ出力フラグ | 出力レベル |
| ---------------- | ------------ |
| DEBUG | DEBUGとINFOとWRANとERRORログを出力します |
| INFO | INFOとWRANとERRORログを出力します |
| WARN | WRANとERRORを出力します |
| NONE | ログを出力しません |

### Debugログ出力の設定

1. SDK PluginのInspector設定Tabを選択します。
2. GNAd Manager(Script)のLog Priorityに`INFO`を選択します。

## 動画リワード広告

### android
#### ログ出力フラグの設定一覧

| ログ出力フラグ | 出力レベル |
| ---------------- | ------------ |
| DEBUG | DEBUGとINFOとWRANとERRORログを出力します |
| INFO | INFOとWRANとERRORログを出力します |
| WARN | WRANとERRORを出力します |

#### Debugログ出力の設定
1. Assets/Plugins/Android/AndroidManifest.xmlに以下を追加してください。

```
<meta-data
            android:name="jp.co.geniee.gnadsdk.rewardvideo.gnslogger.priority"
            android:value="INFO" />
```
2. Android側のlogcatにDebugログが出るようになります。

### iOS
あとで記述
