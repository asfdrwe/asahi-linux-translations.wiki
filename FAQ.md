2022/3/21時点の[FAQ](https://github.com/AsahiLinux/docs/wiki/FAQ)の翻訳

訳注:Asahi Linux内のページへのリンクは対応する日本語訳に置き換え

---

### Asahi Linuxはいつ『完成』しますか？

--> [[『Asahi-Linuxはいつ完成するの?』]]

### インストール方法を教えてください。

アルファリリースのブログの記事をご覧ください: https://github.com/asfdrwe/asahi-linux-translations/blob/main/PROGRESS202203.md

### HDMIはMac Miniでは使えるのに、MacBookでは使えないのはなぜですか？

MacBookのHDMIは内部でThunderboltポートに接続されています。
Mac MiniのHDMIは内部でDisplayPortポートに接続されています。

### 新機能やアップデートを取得するために再インストールする必要がありますか？

いいえ！`pacman -Syu` を使ってシステムをアップグレードするだけです。カーネルアップデートは再起動が必要です。
`needrestart` のようなツールを使って、古いサービスや古いカーネルが動いていないかどうか調べてください。 