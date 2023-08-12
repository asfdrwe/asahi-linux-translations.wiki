2023/8/10時点の[HW:SEP](https://github.com/AsahiLinux/docs/wiki/HW:SEP)の翻訳

---
今のところ、SEPの最初のトレースと他のコミュニティメンバーからの事前知識から集めたランダムなメモで、より深く掘り始めると更新されるはずです。

公正な警告：これらは現時点では非常に乱雑ですが、SEPに関するいくつかの予備的なメモを取るのに役立ちます。

コプロセッサ情報：

DCPのような他のコプロセッサと同様に、これはASCコプロセッサであるため、同じようなメールボックスインターフェイスと場合によっては
使用される共有バッファ（AppleSEPManagerでは、これらを 『OOL』バッファと呼び、おそらくラインバッファから外れている）を通じて
コミュニケーションします。RTKitまたはその派生を実行する他のプロセッサとは異なり、SEPはAppleが内部的にSEPOSと呼ぶカスタムOSを
実行しているらしいです。さらにSEPOS自体は、SEP自体で動作する多くの異なるアプリケーションに分割されているらしいです。

SEPは自身のファームウェアを認証するようで（SEPがIMG4を『accept』したというカーネルの文字列が証明）、ファームウェアの認証に
失敗するとパニックになるようです。SEP ファームウェアは、通常の AP の GID とは別の GID によって暗号化されているため、
iBoot のbootchain vulnは、SEP 自体を侵害しない限り、SEP ファームウェアを復号化したり、任意の SEP ファームウェアを
ロードしたりすることはできません。

他の ASC コプロセッサーと比較すると、SEP はデバイス上の他のプロセッサーがアクセスできない（少なくともラップされたキーなどの
機密情報用の）専用のストレージを持っていると思われる唯一のものです。

T8112 ASC SEP メールボックスのベース： 0x25E400000 (実際のメールボックスは他のASC IOPと同様に+0x8000)

エンドポイント情報:

| エンドポイント番号 | エンドポイント名 | 目的 |
| -------------- | ------------- | ------- |
| 0x00 | Control/CNTL | エンドポイントプロパティを制御するようにみえる |
| 0x08 | Secure Biometrics (SBIO) | 生体認証 |
| 0x0a | SCRD | ユーザ権限認証に使われる『セキュリティ/SEP 権限マネージャ』らしい? |
| 0x0c | sse  | 不明 |
| 0x0e | HDCP | HDCPコンテンツ保護らしい |
| 0x10 | xars (トレーサーより) | xART セットアップ？ スタートアップ・シャットダウン関連 |
| 0x12 | Secure/SEP Key Store | SEP 暗号化・復号操作と鍵管理 |
| 0x13 | xART manager | xARTsとgigalockersとkeybagsの管理(SKSを開始するの必要)needed for SKS to start) |
| 0x14 | hibe (トレーサーより) | ハイバネーション関連？ | 
| 0x15 | pnon (トレーサー名) | 目的不明e |
| 0x17 | skdl | 不明 |
| 0x18 | stac | AppleTrustedAccessory拡張にリンク、おそらく『Secure/SEP Trusted Accessory Connection』 | 
| 0xFD | Debug | デバックエンドポイント、XNUにイベントを送る？debug endpoint, signals some events to XNU? |
| 0xFE | Boot254 | IMG4 SEP OSイメージをSEPメモリに送るために使用 |
| 0xFF | Boot255 | ブートを進めるためにBootTZ0メッセージ経由でSEPに信号を送信 |

Gigalocker/xART フォーマット(この情報を提供してくれたsven氏に感謝!):
| セクション開始-セクション終了 | 説明 |
| ------------------------- | ----------- |
| 0x00-0x01 | 常に0 (おそらく何らかのバージョン識別子?) |
| 0x01-0x12 | UUID/キー (SKSのキー識別子？) |
| 0x12-0x16 | キーの長さlength of key |
| 0x16-0x1a | ラップしたキーのCRC |
| 0x1a-0x22 | 目的不明|
| 0x22-ペイロードの終端 | ペイロード・ラップしたkeybagデータ |

基本的にSEPによって更新されるキー/バリューストア（keybagデータが格納される場所）。

SEP メッセージの形式:

bits 0-7 - エンドポイント番号

bits 8-15 - 『タグ』値(制御エンドポイントの場合、受信メッセージと送信メッセージはタグを共有する場合あり)

bits 16-24 - メッセージ『タイプ』（デバッグエンドポイントでは0x1）

bits 25-31 - メッセージパラメータ（デバッグエンドポイント、これは常にデバッグエンドポイントが応答・情報受信しているエンドポイント）

bits 32-63 - 何らかのデータ(ポインタ、または構成値のいずれかである可能性あり)

SEPブートフロー:
- iBootがSEPファームウェアをプリロード
- XNUがbootz0メッセージを送信し、SEPを第2段階のブートに移行させる
- XNUがimg4を送信し、SEPは整合性を検証し、受け入れられた場合はSEP/OSにブート
- エンドポイントを設定（この部分のデータ収集はまだ終わっておらず、圧倒的に長く最も複雑な部分）

xART initフロー（現時点では不完全であり間違っているかも）:

(メッセージタイプ0は何らかのフェッチリクエスト、メッセージタイプ0x5は個々のlockerに対するフェッチ応答と思われる)
(タグはgigalocker内のlockerの順番で増えていくらしい)

```c:
//Gigalockerの初期化 (TODO: 以後のOSバージョンで同じフォーマットが使われるか確認)

[cpu1] [SEPTracer@/arm-io/sep] [xarm] >0x0(None) 0000010000000213 (EP=0x13, TAG=0x2, TYPE=0x0, PARAM=0x0, DATA=0x100)

[cpu14] [SEPTracer@/arm-io/sep] [xarm] <0x13(None) 0000000000130113 (EP=0x13, TAG=0x1, TYPE=0x13, PARAM=0x0, DATA=0x0

//SEP xARTをgigalockerから取得(このxART自体が多くのsublockerを持っているらしい？)

[cpu0] [SEPTracer@/arm-io/sep] [xarm] >0x0(None) 0000000000000113 (EP=0x13, TAG=0x1, TYPE=0x0, PARAM=0x0, DATA=0x0)

[cpu10] [SEPTracer@/arm-io/sep] [xarm] <0x0(None) 0000010000000313 (EP=0x13, TAG=0x3, TYPE=0x0, PARAM=0x0, DATA=0x100)

```



SEPトラストアクセサリーの注記:

```c:
//ping
[cpu0] [SEPTracer@/arm-io/sep] [stac] >0xf(None) 00000000000ffc18 (EP=0x18, TAG=0xfc, TYPE=0xf, PARAM=0x0, DATA=0x0)
//pong
[cpu0] [SEPTracer@/arm-io/sep] [stac] <0xf(None) 00000000000ffc18 (EP=0x18, TAG=0xfc, TYPE=0xf, PARAM=0x0, DATA=0x0)
```

AppleTrustedAccessoryはおそらく外部キーボード上のタッチIDセンサーに対してこのエンドポイントと対話します。

SEP後方互換性に関する注記:

SKS IPCはカーネル側とSEP側の両方でネゴシエートされ、両者間で最も互換性の低いバージョンが、メインプロセッサとSEP間の通信に使用されるIPCとなります。

これにより、SEPがアップグレードされても、SEPとOSの互換性が保たれるはずです（古いIPCバージョンが使用されるだけなので）。(潜在的疑問: Linuxドライバではこれをどのように説明すべき？）


その他の注釈:

制御エンドポイントは、何かが成功した場合、0x1 のメッセージタイプと入力パラメータで入ってくるリクエストに応答するようです（すべてが順調であれば、SEP 側から ack/okay が来るはず）（少なくとも、入力/出力の長さやポインタを設定するメッセージの場合）。

SKSは通常モードでは、sepをエンドポイントとするメールボックスメッセージが常に送信されるため、*非常に*スパム的です（これは、Appleセキュリティガイドによると、データ保護の仕組みが原因で、これらの多くはgigalockerから/への鍵を取得/更新している可能性大）。

シングルユーザーモードはトレースする際に有用です。SKSがほぼスパムにならず、初期化シーケンスを捕捉することができるからです。



疑問点:

- エンドポイントが有効になったとAPにデバックエンドポイントが伝える時、『DATA』フィールドは0x2020202または0x1010101または0x0または0x2020404の値を保持

- なぜxarsエンドポイントとxarmエンドポイントの両方が存在する？

- エンドポイント設定中の最初期にSEP共有メモリバッファの一つの部分が最初の32ビットワードの下位バイトを02から1fに変更。これはなぜ？これは設定ビット？macOSかSEP OSが実行？

- one part of the SEP shared mem buffer at the very beginning during endpoint setup changes the lower byte of the first 32-bit word from 02 to 1f. why would that be? is that a configuration bit? is that done by macOS or the SEP OS?



TODO:

- すべてのエンドポイントのメッセージタイプとタグの表を作成(XNUのログを見ると、多くのメッセージでSEPメッセージの一部がマスクされているように見える)
- gigalockerがどのように生成されるかキャプチャ（これは長期的なもの)
- Ventura用にSEPトレーサーを更新

xART フェッチメモ:

ロッカーのフェッチシーケンス中は、多くのメッセージは『データ』部分として 0x100 をもちます。
ロッカーのフェッチ／アンラップ要求に関する SEP からの応答は、常にパラメータ 0x10 をもちます。
タイプ 0x5 の応答は成功、0x7 はエラーです（これは最低でもユーザーxART ロッカーが見つからなかったことを示すエラー）。