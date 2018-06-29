## Debugログ出力

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようお願いします。

## Debugログ出力の設定

1. SDK PluginのInspector設定Tabを選択します。
2. GNAd Manager(Script)のLog Priorityに`INFO`を選択します。

## ログ出力フラグの設定一覧

    |  ログ出力フラグ   |  出力レベル  |
    |---------------- |------------|
    INFO | 全てログを出力します
    WARN | WRANとERRORを出力します
    NONE | ログを出力しません
