2021/12/10時点の[SW: DT bindings](https://github.com/AsahiLinux/docs/wiki/SW%3A-DT-bindings)の翻訳

---
### PMGR
- 'apple,T8103-PMG'
- 'aple,pmgr'

marcan氏から提出された提案

### PMGRノード
- 'apple,t8103-pmgr-pwrstate'
- 'apple,pmgr-pwrstate'

marcan氏から提出された提案

### SPMI
- 'apple,t8103-spmi'
- 'apple,spmi'

OpenBSDで使用。まだ upstrean には提出されていません。## SPMI PMU
- アップル,セラ-pmu'

OpenBSD で使用され、アップストリームにはまだ提出されていません。

### SPI
- 'アップル,T8103-SPI'
- 'アップル,スピ'

OpenBSD で使用され、上流にはまだ提出されていません。

### SPI キーボード/タッチパッド
- 'アップル,キーボード'

OpenBSD で使用されていますが、おそらく 'apple,spi-hid-transport' のようなものに変更されるべきでしょう。