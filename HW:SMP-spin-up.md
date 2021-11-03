2021/2/8時点の[HW:SMP spin up](https://github.com/AsahiLinux/docs/wiki/HW%3ASMP-spin-up)の翻訳

---
## SMP スピンアップ

ADTより:

* `/arm-io/pmgr[reg]` 電源管理レジスタ
    * CPUスタートブロック + 0x54000
* `/cpus/cpu<n>[cpu-impl-reg]` CPU 実装レジスタ

PMGRのCPUスタートレジスター:

```
54004: システム全体のCPUコア起動/アクティブビットマスク
54008: クラスタ0(e)のCPUコア起動
5400c: クラスタ1(p)のCPUコア起動
```

### 起動シーケンス

* スタートアドレスを RVBAR の `cpu-impl-reg + 0x00` に書き込みます。
    * iBootによりcpu0はロックされるが、他のCPUは自由に変更可能
* pmgr[54004]に(1 << cpu)を設定
    * これはシステム全体の『コアアライブ』信号らしい。この信号はコアがスピンアップするのには不要だが、これがないとAICの割り込みやおそらくそれ以外の何かも動作しない
* pgr[54008 + 4*cluster] に (1 << core) を設定 (0-3のコア、0-1のクラスタ)
    * これはコア自体を起動

コアはRVBARで起動します。Chiken bitsなどは通常通り適用する必要があります。
