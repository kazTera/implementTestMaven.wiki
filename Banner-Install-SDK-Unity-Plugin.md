# スタートガイド

このガイドでは、アプリにGeniee 広告 SDK Unity Pluginをインストール手順を説明します。

インストール手順:

1. Unityのインストール
2. Geniee SDK Unity Pluginのダウンロード
3. Pluginのインストール
4. Pluginパラメータの設定

## Unityのインストール

ダウンロードページ（３０日無料トライアル版）
http://japan.unity3d.com/unity/download/

## Geniee SDK Unity Pluginのダウンロード

以下の URL から Geniee SDK Unity Plugin をダウンロードします。

- **[Geniee-SDK-Unity-Plugin](https://github.com/geniee-ssp/Geniee-SDK-Unity-Plugin/releases)**

## Pluginのインストール

1. Geniee SDK Unity Plugin を解凍します。

2. Pluginをインポートします。
  1. Assets -> Import Package -> Custom Package を選択します。
  2. `gnadsdk-plugin-aladdin.unitypackage` ファイルを選択します。
  3. Assets->Plugins->GNAdManager の中に 青丸アイコンの `GNAdManager`を選択します。
  4. それをHierarchyの中にドラックランドドロップします。(Main Cameraがあるところ）
![image](images/unity-admanager.png)

## Pluginパラメータを設定します。

1. Hierarchyの中のGNAdManagerを選択します。
2. 画面右の方のInspectorペインの下の方に下記パラメータを設定します。
  - AppIDの項目にSSPから発行した APP ID を設定します。
  - Ad Sizeの項目に配信バナーのサイズを設定します。
  - Debugログ情報を出力する場合、Log Priorityの項目にInfoを設定します。
