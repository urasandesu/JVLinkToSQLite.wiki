# よくある質問

## PC が 64bit 版 Windows ですが、64bit 版 JV-Link を使えますか？
64bit 版 JV-Link **だけ**では使えません。JVLinkToSQLite は **32bit 版 JV-Link にのみ対応**しているため、PC が 64bit 版 Windows の場合も、32bit 版 JV-Link をインストールしてください。32bit 版と 64bit 版は併存できます。

## 64bit 版 JV-Link をアンインストールしたら JV-Link を使う他のアプリが起動しなくなりました
64bit 版 JV-Link はアンインストールせず、そのまま[JRA-VAN データラボ](https://jra-van.jp/dlb/)から 32bit 版 JV-Link を追加でインストールしてください。JVLinkToSQLite は 32bit 版 JV-Link を使用します。32bit 版と 64bit 版は併存できます。

## 利用キーは共通ですか？
共通ではありません。32bit 版と 64bit 版の JV-Link では、それぞれの版に対応する利用キーを使用してください。

## 両方をインストールして同じ利用キーを入れたらどうなりますか？
`-301` エラーになります。JVLinkToSQLite では 32bit 版 JV-Link と、32bit 版用の利用キーだけを使用してください。詳細は[JRA-VAN の案内](https://developer.jra-van.jp/t/topic/959/11)をご参照ください。