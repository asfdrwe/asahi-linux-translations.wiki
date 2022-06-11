2022/6/9時点の[Yaks in need of shaving](https://github.com/AsahiLinux/docs/wiki/Yaks-in-need-of-shaving)の翻訳

訳注:『ヤクの毛刈り』の意味 https://ja.wiktionary.org/wiki/yak_shaving

---
このページは、やらなければならないけれども、より大きな魚を揚げることに集中するために優先順位が下げられているような
雑多なタスクのリストです。これらのタスクのほとんどは、低い費用と低い労力で済むので、カーネル開発や一般的な
フリーソフトウェアの初心者が始めるには良い場所です。

これらのタスクを引き受けるならば、重複作業を避けるためにタスクの状態を更新してください。
質問や支援が必要な場合は、 `#asahi-dev` に連絡してください。

| タスク | 状況 | 説明 | 連絡先 |
| ---- | ------ | ----------- | ------- |
| hwmon ドライバ| **開始** |　SMCはこれらの機器の多くの熱センサと電力センサからデータを報告。ユーザー空間で値を取得するためにhwmonサブシステム用のドライバが必要。着想するためにSMCと対話する複数のドライバがすでにあるので、これはそれほど難しくないはず| marcan氏<br>jeffmiw氏|
| I<sup>2</sup>C IRQ 対応 | **開始** |[PASemi I<sup>2</sup>C カーネルドライバ](https://github.com/AsahiLinux/linux/blob/asahi/drivers/i2c/busses/i2c-pasemi-core.c)はIRQ対応なし。単純に割り込みを待って何かをするのではなく、常にI2Cバスをポーリングしなければならないので、ひどいものでありCPUサイクルを浪費。既に存在するドライバにIRQ対応を追加することは些細なはず| sven氏<br>amarioguy氏|