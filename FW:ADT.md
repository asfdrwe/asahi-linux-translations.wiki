2021/11/2時点の[FW:ADT](https://github.com/AsahiLinux/docs/wiki/FW:ADT)の翻訳

---

Appleのファームウェアはカーネルを起動するときにバイナリ形式のDeviceTreeを渡します。このフォーマットは、Linuxが想定する
Open Firmware標準に非常に似ていますが、異なります。

LinuxのDeviceTreeと同様に、AppleのDeviceTree（ADT）は、ノードの階層にいくつかの型付けされていないバイト配列
（プロパティ）をエンコードしています。これらは、利用可能なハードウェアを記述したり、Appleがファームウェアがカーネルに
伝える必要があると考えるその他の情報を提供します。これにはシリアル番号やWiFiキーのような識別情報や秘密情報が含まれます。

ADTとLinuxのDTの主な違いはバイトオーダーです。プロパティは型付けされていないため、自動的に補正することはできません。

## ADTの取得

ハードウェアがある場合、いくつかの方法でADTにアクセスすることができます。

### オプション1：m1n1デバッグコンソール経由
最も簡単な方法は、adt.pyを使用してm1n1を使用することでしょう。

```
cd m1n1/proxyclient ; python3.9 -m m1n1.adt --retrieve dt.bin
```

これにより、生の（バイナリの）ADTを含む『dt.bin』というファイルが書き込まれ、デコードされたADTが表示されます。

### オプション2: macOS im4pファイル経由 (注意: これらはブート時にiBootによって埋められる詳細が欠落)
tihmstar氏の img4tool を入手します (作者のlibgeneralに加え autoconf, automate, libtool, pkg-config, openssl, libelist-2.0 も必要です)。

```
git clone https://github.com/tihmstar/libgeneral.git
git clone https://github.com/tihmstar/img4tool.git
```

次にそれぞれに対して

```
./autogen.sh
make
make install
```

im4pファイルを下記ディレクトリからコピーしてください。Machine 'j' モデルの詳細については、[[デバイス]]を参照してください。

`/System/Volumes/Preboot/Firmware/all_flash/DeviceTree.{model}.im4p`

そして、imp4tool を使って dt.bin を抽出します。

```
img4tool -e DeviceTree.j274ap.im4p -o j274.bin
```

### オプション3：macOSより

macOSから直接ADTのテキスト表現を取得するには、次のように実行します。

```
ioreg -p IODeviceTree -l
```

## ADTのデコード

`cd m1n1/proxyclient ; python3.9 -m m1n1.adt dt.bin`. Other ways?

また-aオプションでメモリマップを取得することができます。

`cd m1n1/proxyclient ; python3.9 -m m1n1.adt -a dt.bin` 