2022/2/11時点の[U Boot](https://github.com/AsahiLinux/docs/wiki/U-Boot)の翻訳

訳者はこのページの内容を検証していません。このページの内容は失敗するとM1 Macが起動しなくなったりリカバリーできなくなる可能性があります。

---
U-Bootとm1n1とDeviceTreeの組み合わせることにより内蔵NVMeドライブ上やUSBメモリ上のvfat espバーティションに
置かれているgrubや他のefiブートローダーをロードできます。grubはさらにLinuxカーネルとinitirdをロードして
Linuxを起動することができます。U-Bootは**EFI/BOOT/BOOTAA64.EFI**をロードしようとします。grubや他のブートローダが
そこに存在することを確認してください。

[U-Bootインストール動画](https://tg.st/u/asahi-installer-u-boot.mp4)

# トリップワイヤ

mac miniのUSB-aポートはu-bootやgrubでは動作しません。iMac 4ポートモデルの追加USB-3ポート2つも動作しません。

pro/max モデルで内蔵キーボードを動作させるには、以下の 2 つの **カーネル** パッチが必要です。

```
https://tg.st/u/256f5efbf23ff68c489dad92f99d1cecfb021729.patch
https://tg.st/u/8737955a0263d09ffa8550658dfcac1df3d0665c.patch
```

# 前提条件: ブートチェーン

u-bootを使うには3つの追加パーティションが必要です。asahiインストーラからのLinuxスタブと
vfat EFIシステムパーティション(esp)とルートパーティションです。
暗号化されたルートデバイスを使用している場合はブートパーティションも必要ですが、ここでは扱いません。

MacOS上でスペースを確保しましょう。最後の数字はMacOSが使用するスペースです。
最低でも70GBは確保することを推奨します。最低でも100GB以上macOSに残すことを推奨します。

```
diskutil apfs resizeContainer disk0s2 200GB
```

次にAsahi Installerを実行します。MacOS Boot pickerでロックを解除し、Linuxを選択し、再起動をクリックします。

```
curl -L https://mrcn.st/alxsh | sh
```

システムがシャットダウンしLEDが消灯するのを待ちます。その後さらに5秒待ちます。次に電源ボタンを15秒間押して
*離さない*ようにしてください。boot pickerで、『Options』を選択し、『Utilities』 > 『Terminal』を
選択します。このTerminalで実行します。電源ボタンを押したまま固まった場合は、電源ボタンが切れるまで
押してシステムの電源を切り、この段落の最初から始めてください。

```
/Volumes/Linux/step2.sh
```

最終的なレイアウトがそのようになるのでEFIパーティションを作成します。

```
diskutil list
diskutil addPartition <identifier before free space> %EFI% LB 512MB
```

rootファイルシステムを保持するパーティションの作成します。

```
diskutil list
diskutil addPartition <identifier before free space> %Linux% %noformat% <size>
```

# ビルド
ブートオブジェクトを取得するために、m1n1とu-bootをビルドしてこの2つとカーネルからのDeviceTreeを結合
する必要があります。m1n1はブートするモデルに適したDeviceTreeを自動的に選びます。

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
FIXME; これはmarcan氏がホストするかインストーラーに含むようにすべき。

Thomas Glanzmann氏がビルドしたビルド済み版はこちらからダウンロードできます。

```
curl -LO https://tg.st/u/u-boot.macho
curl -LO https://tg.st/u/u-boot.bin
```

# インストール
u-boot.machoオブジェクトをインストールするために、Linuxが標準でブートするか確認し、
m1システムの電源を切り、'showing boot options'と表示されるまで電源簿案を押し続けて
ブートし、それからOptionsメニューを選択してください。terminalを開き先程の手順でビルドした
u-boot.machoをダウンロードし、以下のコマンドを実行します。

```
# <= MaOS 12.0.1
kmutil configure-boot -c u-boot.macho -v /Volumes/Linux
# Macos 12.1 and newer
kmutil configure-boot -c u-boot.bin --raw --entry-point 2048 --lowest-virtual-address 0 -v /Volumes/Linux
```

# Arch
Image.gz を /boot　に移動させます。

```
grub-mkconfig -o /boot/grub/grub.cfg
```

# Debian

esp vfat パーティションは /boot/efi にマウントする必要があります。Xを自身のパーティションに置き換えてください。

```
lsblk
mkdir -p /boot/efi
echo '/dev/nvme0n1pX /boot/efi vfat defaults 0 0' >> /etc/fstab
mount /boot/efi
```

grubをインストールし、u-bootがハングアップするためgrub-efi-arm64-signedがインストールされていないことを確認してください。

```
apt-get install grub-efi grub-efi-arm64-signed-
```

u-bootが想定する場所に--removableフラグを指定してgrubをインストールします。

```
grub-install --target=arm64-efi --efi-directory=/boot/efi --removable
```

また、以下のコマンドを実行し、grubのアップデートがブートチェインを破壊しないようにするために
**Force extra installation to the EFI**を**yes**に、**update nvrma**を**no**に
設定してください。

```
dpkg-reconfigure grub-efi-arm64
```

その後grubのアップデートを忘れないでください。

```
update-grub
```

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
