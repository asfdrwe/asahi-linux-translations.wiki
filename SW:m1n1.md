2022/2/5時点の[SW:m1n1](https://github.com/AsahiLinux/docs/wiki/SW%3Am1n1)の翻訳

訳注(2022/2/10):　このページはmacOS 12.1以降でのm1n1の変更に追従していないと思います。
[m1n1の文書](https://github.com/AsahiLinux/m1n1/blob/main/README.md)を参照してください。

---
# m1n1 - M1用デバッグブートローダ
* [m1n1 github page](https://github.com/AsahiLinux/m1n1)を参照
* **aarch64-linux-gnu-gcc** コンパイラのインストールと artwork サブモジュールが必要
* ビルド:

```
git clone --recursive https://github.com/AsahiLinux/m1n1.git
cd m1n1
make
```
  * **m1n1.macho** という .macho 形式の MacOS バイナリを生成

## qemuでの実行
* **注意**: qemu のバージョンは、dtb/linux m1n1 がロード/実行できるかに影響
* github プロジェクト [modwizcode qemu](https://github.com/modwizcode/qemu.git) から M1に対応した qemu をビルド
  * 現時点では関連するM1ブランチ **add_M1_test** を使用
    * ninja-build パッケージ (debian buster 以下) を使用してビルド

```
mkdir build
cd build
.../configure
make
```

* **m1n1.macho** ビルドのロードを実行するとVMへの接続方法の詳細を表示
```
./qemu-system-aarch64 -M apple-m1 -bios ../../m1n1/build/m1n1.macho -serial pty
```
  * 次に指定された VNC ポートに接続 `vncviewer :5900`
  * **注意**: シリアルポート `picocom /dev/pts/8` に直接接続してもあまりうまくいかない
* しかしm1n1/proxyclientにあるpythonのproxyclientスクリプトを経由すると動作
* 最初にスクリプトがシリアルポートを知るために環境変数 M1N1DEVICE を設定

```
export M1N1DEVICE
M1N1DEVICE=/dev/pts/8
```

* m1n1バイナリを自分でロードすることが可能

```
python3 proxyclient/chainload.py build/m1n1.macho
```

* シンプルな python シェルを入力 (proxyclient/utils.py を参照し、`mrs(MIDR_EL1, r1)` のようなコマンドを利用)

```
python3 proxyclient/chainload.py build/m1n1.macho
```

## qemuでm1n1経由でlinuxをロードする(古い)
* 注意: **qemuのバージョンとlinuxのバージョンを合わせる必要あり**。

```
Current rev e06aa5ca66 Feb 1 qemu <=> rev c837226506a6 Jan 21 linux *以前* マルチCPUカーネル
```

* modwizcodeの M1対応 qemu [SW:m1n1 page](https://github.com/AsahiLinux/docs/wiki/SW%3Am1n1)を参照しビルド
* modwizcode の M1 対応 qemu を m1n1.macho ローダーバイナリ上で実行

```
../qemu/build/qemu-system-aarch64 -M apple-m1 -bios build/m1n1.macho -serial pty
```

* 指定されたポートでVNCビューアを起動

```
vncviewer :5900
```
* python proxyclient スクリプトのセットアップ

```
export M1N1DEVICE
M1N1DEVICE=/dev/pts/8
```

* python プロキシスクリプトによるカーネルのロード
```
python3 proxyclient/linux.py Image.gz build/dtb/t8103-j274.dtb
```

* debian arm64 インストーラから 27Mb の initrd を取得

```
wget https://deb.debian.org/debian/dists/buster/main/installer-arm64/current/images/netboot/debian-installer/arm64/initrd.gz
```

* 読み込みに時間がかかるのでいくつか削除 - 非常に巨大！

```
sudo unmkinitramfs initrd.gz initrd
sudo rm -rf initrd/lib/modules/4.19.0-13-arm64
sudo rm initrd/lib/libslang.so.2*
sudo rm -r initrd/var/lib/dpkg/info
sudo rm -rf initrd/etc/ssl
```

* /bin/shを実行させるように作成

```
sudo cp initrd//init initrd//init-orig
sudo vi initrd//init
```

* 巻き戻し

```
(cd initrd ; find . | cpio -o -H newc --quiet | gzip -9) > init-new.gz
```

* ラムディスクでロード

```
python3 proxyclient/linux.py Image.gz build/dtb/t8103-j274.dtb init-new.gz
```
* **注意**: まだシェルを動かせない...アップデートにご期待（または追加して）
![パニック状態で/initを実行しているコンソールの画像](https://raw.githubusercontent.com/amworsley/asahi-wiki/main/images/qemu-boot.png)
