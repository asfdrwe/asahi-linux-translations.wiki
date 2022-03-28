2022/3/27時点の[U Boot](https://github.com/AsahiLinux/docs/wiki/U-Boot)の翻訳

訳注: このページの内容は失敗するとM1 Macが起動しなくなったりリカバリーできなくなる可能性があります。

---
U-Bootとm1n1とDeviceTreeの組み合わせることにより内蔵NVMeドライブ上やUSBメモリ上のvfat espバーティションに
置かれているgrubや他のefiブートローダーをロードできます。grubはさらにLinuxカーネルとinitirdをロードして
Linuxを起動することができます。U-Bootは**EFI/BOOT/BOOTAA64.EFI**をロードしようとします。grubや他のブートローダが
そこに存在することを確認してください。

# トリップワイヤ

mac miniのUSB-aポートはu-bootやgrubでは動作しません。iMac 4ポートモデルの追加USB-3ポート2つも動作しません。


# 前提条件: Asahi インストーラ

Asahi インストーラを実行しUEFI environment only(m1n1 + U-Boot + ESP)を選択します。

```
curl -L https://alx.sh | sh
```

# ビルド
https://git.zerfleddert.de/cgi-bin/gitweb.cgi/m1-debian/blob_plain/refs/heads/master:/bootstrap.sh
内のfunction build_linux, build_m1n1, build_uboot を参照してください。

# バイナリ
Asahi インストーラに含まれます。

# インストール
バイナリをespパーティションのm1n1/boot.binとしてコピーしてください。

# USB から起動

U-Bootがロードされてから2秒間いずれかのキーを押して起動を中断することができます。
以下のコマンドでusbから起動できます。

```
run bootcmd_usb0
```

# その他の便利なコマンド

```
boot
reset
poweroff
ls nvme 0:4 /
```
