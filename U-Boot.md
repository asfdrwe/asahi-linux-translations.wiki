2022/2/9時点の[U Boot](https://github.com/AsahiLinux/docs/wiki/U-Boot)の翻訳

まだDeeplの結果を貼っただけ

---
U-Bootとm1n1、デバイスツリーの組み合わせで、grubをはじめとする
内蔵NVMeドライブにあるvfat espパーティションから、他のefiブートローダー
またはUSBメモリ。Grubはその後、LinuxカーネルとinitirdをロードしてLinuxを起動することができます。U-ブート
また、無線LANのpcieデバイスを有効にします。U-Bootは、**EFI/BOOT/BOOTAA64.EFI**をロードしようとします。
grubや他のブートローダがそこにあることを確認してください。

# トリップワイヤ

mac miniのUSB-aポートは、u-bootとgrubで動作しません。iMac 4ポートモデルの追加USB-3ポート2つも動作しません。

pro/max モデルで内蔵キーボードを動作させるには、以下の 2 つの **カーネル** パッチが必要です。

```
https://tg.st/u/256f5efbf23ff68c489dad92f99d1cecfb021729.patch
https://tg.st/u/8737955a0263d09ffa8550658dfcac1df3d0665c.patch
```

# Prererequisit: ブートチェーン

u-bootを使うには、3つのパーティションを追加する必要があります。のLinuxスタブです。
asahiインストーラ、vfat EFIシステムパーティション(esp)、ルートパーティション。
暗号化されたルートデバイスを使用している場合は、ブートパーティションも必要です。ここでは説明しません。

MacOSの場合、スペースを確保しましょう - 最後の数字はMacOSが使用するスペースです。
を占有します。最低でも70GBは確保することが推奨されています。私は最低でも
100GB以上
```
diskutil apfs resizeContainer disk0s2 200GB
```

その後、Asahi Installerを実行します。MacOS Boot pickerで、ロックを解除してください。
Linuxを選択し、再起動をクリックします。

```
curl -L https://mrcn.st/alxsh | sh
```

システムがシャットダウンし、LEDが消灯するのを待ちます。その後、さらに5秒待ちます。次に、電源ボタンを15秒間押して離さないようにしてください。 ブートピッカーで、「オプション」を選択し、「ユーティリティ」 > 「ターミナル」を選択します。このターミナルで実行します。電源ボタンを押したままネジ止めした場合は、電源ボタンが切れるまで押してシステムの電源を切り、このパラグラフの最初から始めてください。


```
/Volumes/Linux/step2.sh
```

最終的なレイアウトは、EFIパーティションを作成することになります。
```
diskutil list
diskutil addPartition <identifier before free space> %EFI% LB 512MB
```

ルートファイルシステムを格納するパーティションの作成
```
diskutil list
diskutil addPartition <identifier before free space> %Linux% %noformat% <size>
```

# ビルド
ブートオブジェクトを取得するために、m1n1とu-bootをビルドして
この2つとカーネルからのデバイスツリーを結合します。
は、ブートするモデルに適したデバイスツリーを選びます。

```
git clone --depth 1 https://github.com/jannau/u-boot -b x2r10g10b10
cd u-boot
make apple_m1_defconfig
make -j 16

git clone --recursive https://github.com/AsahiLinux/m1n1.git
cd m1n1
make -j
cd ..

cat m1n1/build/m1n1.macho `find linux/arch/arm64/boot/dts/apple/ -name \*.dtb` u-boot/u-boot-nodtb.bin > u-boot.macho
cat m1n1/build/m1n1.bin `find linux/arch/arm64/boot/dts/apple/ -name \*.dtb` u-boot/u-boot-nodtb.bin > u-boot.bin
```

# バイナリ

FIXME; これはmarcanによってホストされるか、インストーラーに含まれる方が良い。

Thomas Glanzmannがビルドしたプレビルド版は、こちらからダウンロードできます。

```
curl -LO https://tg.st/u/u-boot.macho
curl -LO https://tg.st/u/u-boot.bin
```

# インストール
u-boot.machoオブジェクトをインストールするために、Linuxがインストールされていることを確認する必要があります。
デフォルトで起動し、m1システムの電源を完全に切り、ブートするには
ブートオプションを表示しています」と表示されるまで電源ボタンを押し、オプション
というメニューがあります。ターミナルを開き、先程ビルドしたu-boot.machoをダウンロードします。
の手順で、以下のコマンドを実行します。

```
# <= MaOS 12.0.1
kmutil configure-boot -c u-boot.macho -v /Volumes/Linux
# Macos 12.1 and newer
kmutil configure-boot -c u-boot.bin --raw --entry-point 2048 --lowest-virtual-address 0 -v /Volumes/Linux
```

# ディストリビューションの例 Debian

esp vfat パーティションは /boot/efi にマウントする必要があります。Xをあなたのパーティションに置き換えてください。

```
lsblk
mkdir -p /boot/efi
echo '/dev/nvme0n1pX /boot/efi vfat defaults 0 0' >> /etc/fstab
mount /boot/efi
```

grubをインストールし、grub-efi-arm64-signedがu-bootがハングアップするためインストールされていないことを確認する。

```
apt-get install grub-efi grub-efi-arm64-signed-
```

u-bootが期待する場所に、--removableフラグを指定して、grubをインストールします。

```
grub-install --target=arm64-efi --efi-directory=/boot/efi --removable
```


また、以下のコマンドを実行し、**Force extra installation to the EFI**を設定してください。
**を**yes**に、**update nvrma**を**no**にすると、grubのアップデートが壊れないようになります。ブートチェーン

```
dpkg-reconfigure grub-efi-arm64
```

その後、grubのアップデートを忘れないでください。

```
update-grub
```

# USB から起動する

U-Bootがロードされると、2秒後に起動を中断することができます。
のいずれかのキーを押してください。以下のコマンドでusbから起動できます。

```
run bootcmd_usb0
```

# その他の便利なコマンド

```
boot
reset
poweroff
```

