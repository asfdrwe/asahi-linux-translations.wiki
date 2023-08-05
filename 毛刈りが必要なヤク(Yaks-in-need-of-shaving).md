2023/8/3時点の[Yaks in need of shaving](https://github.com/AsahiLinux/docs/wiki/Yaks-in-need-of-shaving)の翻訳

訳注:『ヤクの毛刈り』の意味 https://ja.wiktionary.org/wiki/yak_shaving

---
このページは、やらなければならないけれども、より大きな魚を揚げることに集中するために優先順位が下げられているような
雑多なタスクのリストです。これらのタスクのほとんどは、低い費用と低い労力で済むので、カーネル開発や一般的な
フリーソフトウェアの初心者が始めるには良い場所です。

これらのタスクを引き受けるならば、重複作業を避けるためにタスクの状態を更新してください。
質問や支援が必要な場合は、 `#asahi-dev` に連絡してください。

| タスク | 状況 | 説明 | 連絡先 |
| ---- | ------ | ----------- | ------- |
| hwmon ドライバ| **開始** |　SMCはこれらの機器の多くの熱センサと電力センサからデータを報告。ユーザー空間で値を取得するためにhwmonサブシステム用のドライバが必要。着想するためにSMCと対話する複数のドライバがすでにあるので、これはそれほど難しくないはず <br> MBA-M1版は提供中: 100個の温度計、34個の電流計、28個の電圧計。計器コマンドの出力例: https://tpaste.us/pn7g. ブランチ(asahi--5.19-5に基づく): https://github.com/jfbortolotti/linux/tree/hwmon_smc. コミットt: https://github.com/jfbortolotti/linux/commit/f0c16a1402eab04b59283c2fb1b2ace3ca5c3500. パッチ: https://github.com/jfbortolotti/linux/commit/f0c16a1402eab04b59283c2fb1b2ace3ca5c3500.patch. フィードバック歓迎 :) | marcan氏<br>jeffmiw氏|
| ~~SSM3515ドライバ~~ | ~~手付かず~~ | iMac のスピーカー対応には、[SSM3515](https://www.analog.com/en/products/ssm3515.html) スピーカーアンプ部用のドライバが必要。[ALSA System on Chip](https://www.kernel.org/doc/html/latest/sound/soc/index.html) フレームワークのコーデックドライバの正しいインターフェイスを持っていて、ほとんどはボリュームの設定、チップ内のすべての関連回路の電源投入要求、I2Sバスのサンプルフォーマットの設定のみがドライバに必要。この作業は主に、既存のコーデックドライバから定型文を取り込み、当該部分のレジスタマップの仕様を埋めることになるでしょう。全体として退屈で官僚的な仕事と言えるので、特別な興味を持っていてテストするためにiMacにアクセスできる場合のみ、この仕事を選んでください。私(povik)も相談に乗りますよ。(注: povik氏が自分で引き受けることになりました) | povik氏|
| Extend tipd driver | **手付かず** | 他の Apple Silicon 機器をリセットするための対応と、シリアルを有効にするためのサポートを [tipd](https://github.com/AsahiLinux/linux/blob/asahi/drivers/usb/typec/tipd/core.c) に追加。Mac では、USB 仕様の一部が、[TPS65982](https://www.ti.com/lit/ds/symlink/tps65982.pdf) と同様の (文書化されていない) CD321x チップによって実装。Apple は Type-C ポートにいくつかの [デバッグ機能](https://github.com/AsahiLinux/docs/wiki/HW:USB-PD) を追加。開発用の M1/M2 ホスト (実験対象は別の M1/M2 マシンに接続) で Linux を実行するときにこれらを利用するには、`tipd` ドライバを拡張する必要あり。| sven氏より提案 |
| Bluetoothサスペンド | **手付かず** | 現在、サスペンドしレジュームすると、Bluetoothが壊れる。これは hci_bcm4377 が bluetooth suspend API を使用する方法の問題か、サスペンド前またはレジューム後の特別なベンダー固有のコマンドが欠けているかのどちらか。『XCodeの追加ツール』の一部で追加コマンドを探すApple の PacketLogger を使って、ハイパーバイザーをサスペンド/レジュームサイクルに完全に耐えさせることなく、これを解明することができるはず。また、hci_bcm4377 のサスペンドが他の Bluetooth ドライバとどのように動作するかを比較するのも良いアイデア。なぜなら、デバイスを間違った状態でスタックさせる API を間違って使用している可能性もあるから。| sven |
| キーボードレイアウトのクリーンアップ (XKB/hid_apple) | **手付かず** | LinuxデスクトップのAppleキーボード対応は、レイアウトやハードウェアキーボードを問わず、まちまちです。キーボードドライバはまだ上流ではないので、 大きなクリーンアップをするチャンスがあります。特に、これらの機器のキーボードにはソフトな*Fn*キーがあり、これは完全にソフトウェアで処理されます。現在、`hid_apple`ドライバはこれをカーネルで行っていますが、これは間違ったアプローチです。このキーはXKB/Waylandのユーザースペースで扱われるべきです（Xorgではできませんが、それは非推奨）。そうすれば、ユーザーが他の修飾キーと同じようにキーバインドをカスタマイズしたり、macOSのように特別なシンボルを提供したりするなど、より包括的なFnキーマッピングを行うことができます。これはおそらく、ユーザー空間でこのマッピングを行う新しいXKBキーボードモデルを導入することで実現されるでしょう。これをテストするには、`hid_apple` の `fnmode=0` モジュールパラメータを使用して、すべての Fn キー処理を無効にしてください。あとで、編集キー(insert/delete/home/end/pgup/pgdown)のFnキーの組み合わせエミュレーションだけを行う新しいfnmodeを導入したいと思うかもしれませんが、これは使えるTTYとXorgにとって必要最低限なものであって、それ以外はXKBに任せ、Apple Siliconマシンのデフォルトをこのモードにします。Fnの話以外にも、XKBの設定で修正する必要がある地域限定のMacレイアウトはたくさんあり、英語以外のキーボードを持っている人は、この作業に協力することを歓迎します。[関連するxkeyboard-configの問題](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config/-/issues/379) | marcan氏 |