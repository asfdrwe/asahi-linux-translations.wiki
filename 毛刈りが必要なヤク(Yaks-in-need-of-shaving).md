2023/4/7時点の[Yaks in need of shaving](https://github.com/AsahiLinux/docs/wiki/Yaks-in-need-of-shaving)の翻訳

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
| SSM3515ドライバ|**手付かず** | iMac のスピーカー対応には、[SSM3515](https://www.analog.com/en/products/ssm3515.html) スピーカーアンプ部用のドライバが必要。[ALSA System on Chip](https://www.kernel.org/doc/html/latest/sound/soc/index.html) フレームワークのコーデックドライバの正しいインターフェイスを持っていて、ほとんどはボリュームの設定、チップ内のすべての関連回路の電源投入要求、I2Sバスのサンプルフォーマットの設定のみがドライバに必要。この作業は主に、既存のコーデックドライバから定型文を取り込み、当該部分のレジスタマップの仕様を埋めることになるでしょう。全体として退屈で官僚的な仕事と言えるので、特別な興味を持っていてテストするためにiMacにアクセスできる場合のみ、この仕事を選んでください。私(povik)も相談に乗りますよ。| povik氏 |
| Extend tipd driver | **手付かず** | 他の Apple Silicon 機器をリセットするための対応と、シリアルを有効にするためのサポートを [tipd](https://github.com/AsahiLinux/linux/blob/asahi/drivers/usb/typec/tipd/core.c) に追加。Mac では、USB 仕様の一部が、[TPS65982](https://www.ti.com/lit/ds/symlink/tps65982.pdf) と同様の (文書化されていない) CD321x チップによって実装。Apple は Type-C ポートにいくつかの [デバッグ機能](https://github.com/AsahiLinux/docs/wiki/HW:USB-PD) を追加。開発用の M1/M2 ホスト (実験対象は別の M1/M2 マシンに接続) で Linux を実行するときにこれらを利用するには、`tipd` ドライバを拡張する必要あり。| sven氏より提案 |
| Bluetoothサスペンド | **手付かず** | 現在、サスペンドしレジュームすると、Bluetoothが壊れる。これは hci_bcm4377 が bluetooth suspend API を使用する方法の問題か、サスペンド前またはレジューム後の特別なベンダー固有のコマンドが欠けているかのどちらか。『XCodeの追加ツール』の一部で追加コマンドを探すApple の PacketLogger を使って、ハイパーバイザーをサスペンド/レジュームサイクルに完全に耐えさせることなく、これを解明することができるはず。また、hci_bcm4377 のサスペンドが他の Bluetooth ドライバとどのように動作するかを比較するのも良いアイデア。なぜなら、デバイスを間違った状態でスタックさせる API を間違って使用している可能性もあるから。| sven |
|心理音響バスプラグイン(Psychoacoustic bass plugin) | **手付かず** | ノートパソコンのスピーカーを過剰可動(overexcursion)から守るために、低音域をカットするハイパスフィルターをかける必要あり。これは、事実上すべてのマイクロスピーカーで正しい。しかし、人間の脳は、失われた低音域を忠実に再現し、その高調波が聴こえる限り、これを回避することが可能。現在、これを実現するLSPプラグインは存在しないので、作成する必要あり。プラグインは、入力されるステレオ信号を受け取り、**設定可能な**周波数以下の高調波を**設定可能な**ゲインで増幅する必要あり。これを行う最も簡単で性能の良い方法は、おそらく一連の双2次フィルタ(biquad)で、高速でCPUの負担ができるだけ軽いものであれば、実装の詳細は任せる。この[Mathworks](https://au.mathworks.com/help/audio/ug/psychoacoustic-bass-enhancement-for-band-limited-signals.html)のページでより詳細に何が必要か解説。このプラグインは、上流優先の方針に従って、最終的にLinux Studio Pluginsプロジェクトに含めるために開発する必要あり。LV2が望ましいSDK。これは、応用数学/CSの学生にとってすばらしい小規模プロジェクト(訳注:[Asahi Linuxでのスピーカーの問題](https://github.com/asfdrwe/asahi-linux-translations/blob/main/PROGRESS202211.md#%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E3%81%AE%E9%80%B2%E6%AD%A9-%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF)) | chadmed | 
