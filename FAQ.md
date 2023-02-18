2023/2/13時点の[FAQ](https://github.com/AsahiLinux/docs/wiki/FAQ)の翻訳

訳注: Asahi Linux内のページへのリンクは対応する日本語訳に置き換え
Arch Linux wikiへのリンクは対応する日本語Arch Linux wikiへのリンクへ置き換え

---

## Asahi Linuxはいつ『完成』しますか？

--> [[『Asahi-Linuxはいつ完成するの?』]]

## $これはまだ動かないのですか？

--> [[機能対応]]

## どのようにインストールしますか？

アルファリリースのブログの記事をご覧ください: https://github.com/asfdrwe/asahi-linux-translations/blob/main/PROGRESS202203.md

## どのようにアンインストールするかと失敗したインストールをクリーンアップをどのようにしますか？

自動アンインストーラはありませんが、手動でパーティションを削除する方法については [[パーティション分割のチートシート]] を参照してください。

## ディスクの空き容量が 40GB以上 あるのですが、インストーラが足りないと言っています！

インストーラは、macOS のアップグレードがうまくいくように、*常に 38GB のディスクスペースを * 空けています。つまり、この 38GB に加えて、
新しい OS のための十分なディスクスペースが必要なのです。

このチェックをスキップしたい場合は、最初にエキスパートモードを有効にしてください。十分な空きディスク容量が残っていない場合、
macOSのアップデートができない可能性があることに留意してください！

## よくある問題

### インストーラの macOS リサイズステップ中にエラーが発生します。

エラーメッセージをよく読んでください。以下のいずれかになります。

#### "Storage system verify or repair failed" 
『ストレージシステムの検証または修復に失敗しました』

APFS ファイルシステムが破損しており (インストーラが原因ではありません)、macOS パーティションのサイズ変更が正常に行えません。
詳細と修正手順については、[このissue](https://github.com/AsahiLinux/asahi-installer/issues/81) を参照してください。

#### "Your APFS Container resize request is below the APFS-system-imposed minimal container size (perhaps caused by APFS Snapshot usage by Time Machine)"
『APFS コンテナのサイズ変更要求はAPFS-system-imposed最小コンテナサイズを下回っています (おそらく Time Machine による APFS Snapshot 使用が原因) 』 というメッセージが表示されます。

このメッセージが示すように、これはTime Machineのスナップショットがディスクの『空き』スペースを占有することが原因です。詳細と修正手順については、[このissue](https://github.com/AsahiLinux/asahi-installer/issues/86) を参照してください。

### Disk Utilityがインストール後/アンインストール時/その他の時に動作しません。

Disk Utilityは使わないでください。どうしようもなくて、本当にシンプルなパーティションセットアップにしか使えません。代わりに
コマンドラインでパーティションを管理する方法は [[パーティション分割のチートシート]] をご覧ください。

### HDMIはMac Miniでは使えるのに、MacBookでは使えないのはなぜですか？

MacBookのHDMIは内部でThunderboltポートに接続されています。
Mac MiniのHDMIは内部でDisplayPortポートに接続されています。

## 新機能やアップデートを取得するために再インストールする必要がありますか？

いいえ！`pacman -Syu` を使ってシステムをアップグレードするだけです。カーネルアップデートは再起動が必要です。
`needrestart` のようなツールを使って、古いサービスや古いカーネルが動いていないかどうか調べてください。 

## キーボードのキーの2つが入れ替わっています
これは一部のアップルキーボードに固有の性質です。この問題を解決するには、https://wiki.archlinux.jp/index.php/Apple_Keyboard をお読みください。

# AsahiではなくmacOSにブートする状態のままです!
OSXがデフォルトのブートメディアとして設定されている可能性が場合があります。シャットダウンし、電源ボタンを15秒間押したまま電源を入れ、
One True Recovery（1TR）に入ります。Optionキーを押しつづけてAsahi Linuxを選択するか、設定ページに入ってOSXをアンロックし、
ブートローダーを設定してAsahiに再起動させてください。