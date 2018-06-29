## よくある質問(Ｑ＆Ａ)

Q: SDK Pluginに設定する`APP ID`は、どのようなIDですか。

A: Geniee 側から発行した枠の管理用IDです。

---

Q: SDK Pluginに設定する`Ad Size`の種類の意味を教えてお願いします。

A: AdSizeの種類について、[広告のサイズタイプの設定](https://github.com/geniee-ssp/Geniee-SDK-Unity-Plugin/wiki/Banner-Integration-For-Unity)を参照お願いします。

---

Q: 320x100サイズの広告枠が上方部にずれて掲載されています。

A: SDK Pluginに設定する`Ad Size`パラメータに`W320H100`を設定お願いします。

---

Q: 広告が表示されません。

A: 以下を確認していただくようお願いします。
  - SDK Pluginに配信用`APP ID`を設定していますか。
  - `APP ID`のゾーンにアドソースが登録されていますか。
  - 登録したアドソースの「配信状況」は、「配信中」になっていますか。
  - Debugログ出力を設定した上で、ログには、エラーが発生していますか。
  - 解決できない場合、媒体営業担当までお問い合わせお願いします。（media@geniee.co.jp）