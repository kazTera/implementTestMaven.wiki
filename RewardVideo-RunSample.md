# サンプル説明

サンプルを使用しての動作確認方法を説明します。

## 1. シーンを開く
Assets -> Sample -> Scenes -> Sample.unity をダブルクリックし、シーンを開いてください。

## 2. Platformの選択

メニューバーのFile -> Build Settings を選択し、Build Settingsを開いてください。

Platform選択項目の`Android`もしくは`iOS`を選択し、`Switch Platform`を押してください。

## 3. 画面サイズの変更

Gameビューの画面サイズをFree Aspectから

### iPhoneの場合

iPhone 5 Tall(9:16) など縦サイズに変えてください。

### Androidの場合

16:10 Portrait(10:16) など縦サイズに変えてください。

## 4. ZoneIDの設定
Projectビューの Assets -> Sample -> Scripts -> ManageClick.cs を開いてください。

OnClickSetID1Button()、OnClickSetID2Button()、OnClickInValidIDButton()は、それぞれボタンを押した際にZoneIDを設定するようになっています。

AdManagement.ZoneId に使用するzoneIDを設定してください。複数必要ない場合は、一つ設定するだけで構いません。

## 5. パッケージビルド

下記を参照してください。

※　iOS Deviceでのパッケージビルドを行う際は、デフォルトで設定されているものではなく、オリジナルの`Bundle Identifier`を設定してください。（Build Settings -> Player Settings -> Other Settings -> Identificationにあります。）

[パッケージビルド手順](BuildPackage.md)

## 6. 動作確認

動作を確認する際は、下記環境で確認してください。（※ UnityのGameビュー上では動作確認はできません。）

* Android ・・・ 実機またはエミュレータ
* iOS ・・・ 実機またはシミュレータ

## サンプル画面の説明

#### シーン

* Sample ・・・　サンプルのメイン画面
* Sub ・・・ サブ画面。シーンが変わってもリワード動画が動作することを確認する画面。

### ボタン

|名前|用途|
|:--|:--|
|Set ID 1|ID1を設定する|
|Set ID 2|ID2を設定する|
|Set InValid ID|無効なIDを設定する|
|Load|リワード動画をロードする|
|IsLoaded?|リワード動画がロードされたか確認する|
|Show|リワード動画を再生する|
|AddEventHandler|コールバックイベントハンドラを設定する|
|RemoveEventHandler|コールバックイベントハンドラを削除する|
|Next Scene|SubシーンまたはSampleシーンに移動する|
|Exit|アプリを終了する|

### 操作例

1. IDが設定されていない状態なので、`Set ID 1`ボタンを押し、IDを設定します
1. コールバックイベントハンドラを登録するために`AddEventHandler`ボタンを押します
1. `Load`ボタンを押し、動画をロードします
1. しばらくすると下のログ表示に`OnAdLoaded`が表示されます。
1. `Show`ボタンを押し、動画を再生します。
1. 動画が再生し終わったら、コールバックイベントが呼ばれていることをログ表示で確認します。
