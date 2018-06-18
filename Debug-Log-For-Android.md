## Debugログ出力

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようお願いします。

## Debugログ出力の設定

- ログ出力フラグを設定します。
	- 動画リワード以外 
		- コードに以下を記述します。
    
    ```
    adView.setLogPriority(GNAdLogger.INFO);
    ```
	- 動画リワード
		- マニフェストファイルの`<application>`に記述します。
    
    ```
    <meta-data
        android:name="jp.co.geniee.gnadsdk.rewardvideo.gnslogger.priority"
        android:value="DEBUG" />

    ```

- ログ出力フラグの設定一覧

    |  動画リワード以外   |  動画リワード  |  出力レベル  |
    |---------------- |------------|------------|
    GNAdLogger.INFO | android:value="INFO"| 全てログを出力します
    GNAdLogger.WARN | android:value="WARN"| WRANとERRORを出力します
    GNAdLogger.NONE | android:value="NONE"| ログを出力しません
