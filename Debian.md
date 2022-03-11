2022/3/10時点の[Debian](https://github.com/AsahiLinux/docs/wiki/Debian)の翻訳

訳者はこのページの内容を検証していません。このページの内容は失敗するとM1 Macが起動しなくなったりリカバリーできなくなる可能性があります。

---
このページでは3つの異なる方法でDebianをインストールする方法を説明します。
Debian インストーラー、livesystem、Diskdumpの 3つです(訳注: 最初にAsahiインストーラーの説明が追加されたので4つです)。

# トリップワイヤ
すべてのシステムに対応しています。しかし、現時点ではMac MiniのUSB-Aポートはu-bootとgrubでは動作しません。
Mark Kettenis氏が作業中ですが、はじめに他のパッチをu-bootに着地させる必要があります。iMac 4ポートモデルの
2つの追加USB-3ポートもu-bootやgrubやLinuxでは動作しません。

# 成果物
もし、ビルド済み成果物を使いたくないならば、[Glanzmanns m1-debian script repository](https://git.zerfleddert.de/cgi-bin/gitweb.cgi/m1-debian) に
ある bootstrap.sh スクリプトを使って、自分でビルドすることができます。

# まもなくリリースされるAsahiインストーラー
[撮影動画](https://tg.st/u/debian_asahi_installer.mp4)

* Macの電源を切る。ホイールチェーンと下にオプションが表示されるまで電源ボタンを長押しする。約２０秒

* boot pickerでオプションを選択。読み込み後ユーティリティ→ターミナルでターミナルを開く

* スペースを作成。最後の数字はmacosが専有するスペース。最低でも70GB確保することを推奨。
100GBはmacosに残しておくことを推奨。

```
diskutil apfs resizeContainer disk0s2 200GB
```

* asahiインストーラを起動しDebian(2)を選択

```
curl -sL tg.st/u/bootstrap.sh | sh
```

* インストーラに従いDebianをインストール

* Debianが起動したらパスワードなしでrootとしてログインしrootのパスワードを設定

```
passwd
pwconv
```

* /etc/wpa/wpa_supplicant.conf を編集してwifiを設定。インターフェイスを有効にし、ブート
時に有効になるようにallow-hotplugの前の#を削除

```
vi /etc/wpa/wpa_supplicant.conf
ifup wlp1s0f0
vi /etc/network/interfaces
```

* 空スペースの最後を探してrootfsをリサイズしパーティションとそれからファイルシステムを拡張

```
parted /dev/nvme0n1
print free
reseizepartition 5 <end of free space>
quit
resize2fs /dev/nvme0n1p5
```

* grubが正しくインストールされているか確認するために再起動

```
reboot
```

* blackbox等のデスクトップ環境をインストール

```
apt-get install -y xinit blackbox xterm firefox-esr lightdm
```

* 非特権ユーザを自分で作成

```
useradd -m -c 'Firstname Lastname' -s /bin/bash <username>
passwd <username>
```

* 追加としてsshdをインストール。rootとしてログインできないが非特権ユーザとしてはログインできる

```
apt update
apt install -y openssh-server
```

# Debian インストーラー
[撮影動画](https://tg.st/u/m1-d-i.mp4)

* 前提条件

    * USBメモリ。この案内では USB メモリを想定しているがm1n1 チェーンロードを使用して他の PC から Debian インストーラを実行することも可能。
ただ、その方法を知っているのであればこのガイドは必要ないはず
    * 可能ならば Ethernet Dongle を使用すると入力が少なくて済む

* USB メモリに vfat パーティションを 1 つ作成し、その上で修正した Debian インストーラを untar。Linuxでは以下の通り

```
# Identify the usb stick device
lsblk
DEVICE=/dev/sdX
parted -a optimal $DEVICE mklabel msdos
parted -a optimal $DEVICE mkpart primary fat32 2048s 100%
mkfs.vfat ${DEVICE}1

mount /dev/sdX1 /mnt
cd /mnt
curl -sL https://tg.st/u/m1-d-i.tar | tar -C /mnt -xf -
umount /mnt
```

* MacOSを起動し、ファームウェアをキャプチャしてusbメモリにコピー、wifiや他の場所経由でインストールする場合

```
curl -sL tg.st/u/fwx.sh | sh
```

* [U-Boot Wiki項目](https://github.com/asfdrwe/asahi-linux-translations/wiki/U-Boot)に従ってスペースを確保し、
asahiインストーラで12.1スタブパーティションをセットアップし、u-bootをインストール

* USBメモリを接続したまま再起動すると、自動的にDebianのインストーラが起動するはず。カーネルとinitrdを
手動でロードしない場合はtabを使用。xは0,1,2,...を試す

```
linux (hdX,msdos1)/vmlinuz expert
initrd (hd0,msdos1)/initrd.gz
boot
```

* wifiが必要な場合、最初のインストーラーページで **Fn + Option + F2** を押し第2ターミナルに切り替え、 
**return** を押してコンソールを起動し、次のコマンドを実行してwifiを設定

```
# change the ssid and psk
nano /etc/wpa.conf
rmmod brcmfmac
rmmod brcmutil
mount /dev/sda1 /mnt
tar -C /lib/firmware/ -xf /mnt/linux-firmware.tar
umount /mnt
modprobe brcmfmac
vim /etc/wpa.conf
wpa_supplicant -i <interface> -c /etc/wpa.conf
# If WPA supplicant does not associate, than run rerun the
# rmmod, modprobe, and wpa_supplicant commands until it does.
# I always had to. No idea why.
```

* wifiが関連付けられたら、**Fn + Option + F1**を押してプライマリーコンソールに戻る

* パーティション設定メニューが表示されるまでインストーラに従う

    * 256MのEFIシステムパーティションを1つ作成。512Mと1Gのパーティションはクラスタサイズが間違っているというエラーで失敗する
    * root 用に別のパーティションを作成

* grubが失敗したというエラーが出るなら、**Fn + Option + F2**で第3コンソールに切り替え、コンソールがアクティベートされアクティブに
なるまで**return**を押し、以下のコマンドを実行

```
# Switch into the system that is being installed
cd /target
chroot . bin/bash
# Install the kernel
wget https://tg.st/u/k.deb
dpkg -i k.deb
# Fix grub
# We deinstall grub-efi-arm64-signed- because it creates a file fbaa64.efi
# which makes u-boot hang.
apt-get install grub-efi grub-efi-arm64-signed-
grub-install --target=arm64-efi --efi-directory=/boot/efi --removable
update-grub
# Set removable media to yes and nvram to no to make later grub updates work
dpkg-reconfigure grub-efi-arm64

# Install the wifi firmware if you have it on the USB stick
mount /dev/sda1 /mnt
tar -C /lib/firmware/ -xf /mnt/linux-firmware.tar
umount /mnt
# Leave the system that is being installed
exit
cd /
```

* **Fn + Option + F1**を押してインストーラコンソールに戻り、エラーを除いてインストーラを継続。システムは
新しくインストールされたシステムでリブート

# Livesystem
[撮影動画](https://tg.st/u/live.mp4)

* 前提条件

    * USBメモリ。この案内では USB メモリを想定しているがm1n1 チェーンロードを使用して他の PC から Debian インストーラを実行することも可能。
ただ、その方法を知っているのであればこのガイドは必要ないはず
    * 可能ならばイーサネットドングルを使用すると入力が少なくて済む

* USB メモリに vfat パーティションを 1 つ作成し、その上で修正した Debian インストーラを untar。Linuxでは以下の通り

```
# Identify the usb stick device
lsblk
DEVICE=/dev/sdX
parted -a optimal $DEVICE mklabel msdos
parted -a optimal $DEVICE mkpart primary fat32 2048s 100%
mkfs.vfat ${DEVICE}1

mount /dev/sdX1 /mnt
cd /mnt
curl -sL https://tg.st/u/asahi-debian-live.tar | tar -C /mnt -xf -
umount /mnt
```

* MacOSを起動し、ファームウェアをキャプチャし、まだの場合はUSBメモリにコピー

      curl -sL tg.st/u/fwx.sh | sh

* [U-Boot Wiki項目](https://github.com/asfdrwe/asahi-linux-translations/wiki/U-Boot) に従ってスペースを確保し、
asahiインストーラーで 12.1スタブパーティションをセットアップし、u-boot をインストール

* NVMe上にEFIバイナリがありUSBメモリから起動したい場合は、countdown上でなにかキーを押してu-bootを中断し、
以下のcomamndを実行してusbから起動させる必要あり

      run bootcmd_usb0


* USBメモリを接続したまま再起動すると、Debianのlivesystemが自動的に起動するはず。カーネルとinitrdを手動でロードしない場合はtabを使用。
xは0,1,2,...を試す

```
linux (hdX,msdos1)/vmlinuz
initrd (hd0,msdos1)/initrd.gz
boot
```

* パスワードなしで **root** としてログイン

* ネットワークや時間の設定方法については、**quickstart.txt** ファイルを参照

# Diskdump
[撮影動画](https://tg.st/u/m1debian.mp4)