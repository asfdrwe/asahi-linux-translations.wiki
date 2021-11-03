2021/2/8時点の[HW:Memory map](https://github.com/AsahiLinux/docs/wiki/HW%3AMemory-map)の翻訳

---
# M1 (T8103) メモリーマップ

(不完全)

```
0 00000000      unmapped (L2Cフォールト)

== Apple Core Cluster (E) ==

2 10x10000 :    40000    cpu<x> coresight (adtではサイズが間違っていると思われる)
2 10x40000 :    10000    cpu<x> uttdbg
2 10x50000 :    10000    cpu<x> impl reg

2 10e40000 :    10000    cpm impl reg
2 10f00000 :    50000    ACC impl registers

== Apple Core Cluster (P) ==

2 11x10000 :    40000    cpu<x> coresight (adtではサイズが間違っていると思われる)
2 11x40000 :    10000    cpu<x> uttdbg
2 11x50000 :    10000    cpu<x> impl reg

2 11e40000 :    10000    cpm impl reg
2 11f00000 :    50000    ACC impl registers

== I2C ==

2 35010000 :     4000    I2C0 (Type Cコントローラー)
2 35014000 :     4000    I2C1 (スピーカアンプ)
2 35018000 :     4000    I2C2 (Audio codec)

== UARTs ==

2 35200000 :     4000    UART0 (デバックコンソール)
2 35204000 :     4000    UART1? (adt内には不存在?)
2 35208000 :     4000    UART2 (wlanデバッグ)

== AIC ==

2 3b100000 :     c000    AIC

== PMGR ==

2 3b700000 :   100000    PMGR

== GPIO ==

2 3c100000 :   100000    GPIO

== WDT ==

2 3d2b0000 :     4000    WDT

== DRAM ==

8 00000000 :  (8/16G)    Main DRAM (carveoutsに注意!)

```