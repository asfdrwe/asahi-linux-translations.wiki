2022/10/16時点の[HW:SEP](https://github.com/AsahiLinux/docs/wiki/HW:SEP)の翻訳

---
今のところ、SEPの最初のトレースと他のコミュニティメンバーからの事前知識から集めたランダムなメモで、より深く掘り始めると更新されるはずです。

公正な警告：これらは現時点では非常に乱雑ですが、SEPに関するいくつかの予備的なメモを取るのに役立ちます。

エンドポイント情報:

| エンドポイント番号 | エンドポイント名 | 目的 |
| -------------- | ------------- | ------- |
| 0x00 | Control/CNTL | エンドポイントプロパティを制御するようにみえる |
| 0x08 | Secure Biometrics (SBIO) | 生体認証 |
| 0x0a | SCRD | ユーザ認証に使われる『セキュリティ/SEP 資格マネージャ』」likely "Secure/SEP credential manager" used for user credential auth? |
| 0x0c | sse  | unknown |
| 0x0e | HDCP | likely HDCP content protection |
| 0x10 | xars (according to tracer) | xART setup? |
| 0x12 | Secure/SEP Key Store | SEP encrypt/decrypt operations and key management |
| 0x13 | xART manager | manages xARTs, gigalockers and keybags (needed for SKS to start) |
| 0x14 | hibe (according to tracer) | hibernation related? | 
| 0x15 | pnon (tracer name) | unknown purpose |
| 0x17 | skdl | unknown |
| 0x18 | stac | seems to be linked to the AppleTrustedAccessory extension, perhaps "Secure/SEP Trusted Accessory Connection"? | 
| 0xFD | Debug | debug endpoint, signals some events to XNU? |
| 0xFE | Boot254 | Used in sending the IMG4 SEP OS image into SEP memory |
| 0xFF | Boot255 | Signals to SEP via the BootTZ0 message to proceed booting |


Gigalocker/xARTフォーマット(この情報を提供してくれたsvenに感謝します!)

0x00-0x01 - 常に0 (おそらく何らかのバージョン識別子?)


0x01-0x12 - UUID/キー (SEPリクエストを識別。SKSによって処理される可能性がある?)


0x12-0x16 - 長さ


0x16-0x1a - データのCRC(CRC32、ISO-HDLC)


0x1a-0x22 - 不明


0x22-end of payload - ペイロードデータ (最大0x8000)

基本的にSEPによって更新されるキー/バリューストア（キーバッグデータが格納される場所）。

SEP メッセージの形式。

ビット0～7 - エンドポイント番号


ビット8～15 - 「タグ」値(制御エンドポイントの場合、受信メッセージと送信メッセージはタグを共有することがある)


ビット16～24 - メッセージの「タイプ」（デバッグエンドポイントでは常に0x1）。



ビット25-31 - メッセージパラメータ（デバッグエンドポイント、これは常にデバッグエンドポイントが応答している/情報を受信しているエンドポイントである）


ビット32-63 - 何らかのデータ(ポインタ、または構成値のいずれかである可能性があります)

SEPブートフロー。
- iBootはSEPファームウェアをプリロードします。
- XNUはbootz0メッセージを送信し、SEPを第2段階のブートに移行させます。
- XNUはimg4を送信し、SEPは整合性を検証し、受け入れられた場合、SEP/OSにブートします。
- エンドポイントの設定（この部分のデータ収集はまだ終わっていませんが、圧倒的に長く、最も複雑な部分です。）


xART initフロー（現時点では不完全であり、間違っているかもしれません）。


(メッセージタイプ0は何らかのフェッチリクエスト、メッセージタイプ0x5は個々のロッカーに対するフェッチレスポンスと思われる)
(タグはギガロッカー内のロッカーの順番で増えていくようです)


//???? (おそらく初期化？XNUのブートログに「gigalocker initialization completed」メッセージがあります)


[cpu1] [SEPTracer@/arm-io/sep] [xarm] >0x0(None) 0000010000000213 (EP=0x13, TAG=0x2, TYPE=0x0, PARAM=0x0, DATA=0x100)


[cpu14] [SEPTracer@/arm-io/sep] [xarm] <0x13(なし) 0000000000130113 (EP=0x13, TAG=0x1, TYPE=0x13, PARAM=0x0, DATA=0x0)


//SEP xARTをギガロッカーから取得(このxART自体が多くのサブロッカーを持っているようだ?)


[cpu0] [SEPTracer@/arm-io/sep] [xarm] >0x0(None) 0000000000000113 (EP=0x13, TAG=0x1, TYPE=0x0, PARAM=0x0, DATA=0x0)


[cpu10] [SEPTracer@/arm-io/sep] [xarm] <0x0(なし) 0000010000000313 (EP=0x13, TAG=0x3, TYPE=0x0, PARAM=0x0, DATA=0x100)


SEP後方互換性に関する注意事項。

SKS IPCはカーネル側とSEP側の両方でネゴシエートされ、両者間で最も互換性の低いバージョンが、メインプロセッサとSEP間の通信に使用されるIPCとなります。

これにより、SEPがアップグレードされても、SEPとOSの互換性が保たれるはずです（古いIPCバージョンが使用されるだけなので）。(潜在的な質問：Linuxドライバでは、これをどのように説明すべきでしょうか？）


その他のメモ。

制御エンドポイントは、何かが成功した場合、0x1 のメッセージタイプと入力パラメータで入ってくるリクエストに応答するようです（すべてが順調であれば、SEP 側から ack/okay が来るでしょう）（少なくとも、入力/出力の長さやポインタを設定するメッセージの場合）。

SKSは通常モードでは、sepをエンドポイントとするメールボックスメッセージが常に送信されるため、非常に*スパム的です（これは、Appleセキュリティガイドによると、データ保護の仕組みが原因で、これらの多くはgigalockerから/への鍵を取得/更新している可能性が高い）。

シングルユーザーモードはsepをトレースする際に有用で、SKSはほぼスパムにならず、初期の初期化シーケンスを捕捉することができるからです。
