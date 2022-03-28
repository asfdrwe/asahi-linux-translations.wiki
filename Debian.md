2022/3/27時点の[Debian](https://github.com/AsahiLinux/docs/wiki/Debian)の翻訳

訳注: 別サイトに文章が移りましたが参考のため訳を残しておきます。

---

このページは[こちら](https://git.zerfleddert.de/cgi-bin/gitweb.cgi/m1-debian/)に移動しました。

---


以下元の文章の翻訳

このページでは3つの異なる方法でDebianをインストールする方法を説明します。
sahiインストーラ、Debianインストーラ、livesystemの 3つです。

# トリップワイヤ
すべてのシステムに対応しています。しかし、現時点ではMac MiniのUSB-Aポートはu-bootとgrubでは動作しません。
Mark Kettenis氏が作業中ですが、はじめに他のパッチをu-bootに着地させる必要があります。iMac 4ポートモデルの
2つの追加USB-3ポートもu-bootやgrubやLinuxでは動作しません。FileVaultが有効なMacにLinuxをインストール
するために、リカバリからインストーラを実行し、ディスクユーティリティを開く→『Macintosh HD』を拡張→
ロックされたボリュームを選択→『マウント』をクリックしてください。

# 成果物
もし、ビルド済み成果物を使いたくないならば、[Glanzmanns m1-debian script repository](https://git.zerfleddert.de/cgi-bin/gitweb.cgi/m1-debian) に
ある bootstrap.sh スクリプトを使って、自分でビルドすることができます。

# まもなくリリースされるAsahiインストーラー
[撮影動画](https://tg.st/u/debian_asahi_installer.mp4)

* Macの電源を切る。ギアマークと下にオプションが表示されるまで電源ボタンを長押しする:約20秒

* ブートピッカーでオプションを選択。読み込み後ユーティリティ→ターミナルでターミナルを開く

* asahiインストーラを起動しDebian(1)を選択

```
curl -sL tg.st/d | sh
```

* インストーラの指示に従う

* Debianが起動したらパスワードなしでrootとしてログインしrootのパスワードを設定

```
passwd
pwconv
```

* wpa_supplicant.conf を編集してwifiを設定。インターフェイスを有効にし、ブート
時に有効になるようにallow-hotplugの前の#を削除

```
vi /etc/wpa_supplicant/wpa_supplicant.conf
ifup wlp1s0f0
vi /etc/network/interfaces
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

**使用しないでください。現時点では壊れています。**

* 前提条件

    * USBメモリ。この案内では USB メモリを想定しているがm1n1 チェーンロードを使用して他の PC から Debian インストーラを実行することも可能。
ただ、その方法を知っているのであればこのガイドは必要ないはず
    * 可能ならば Ethernet Dongle を使用すると入力が少なくて済む

* Macの電源を切る。歯車とオプションの文字が表示されるまで電源ボタンを押し続ける。約20秒

* ブートピッカーで、オプションを選択。読み込んだらユーティリティ＞ターミナルでターミナルを開く

* asahiインストーラーを起動し、m1n1+UEFIを選択

```
curl -sL tg.st/d | sh
```

* インストーラーの指示に従う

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
./wifi.sh
```

* wifiが関連付けられたら、**Fn + Option + F1**を押してプライマリーコンソールに戻る

* パーティション設定メニューが表示されるまでインストーラに従う

    * 256MのEFIシステムパーティションを1つ作成。512Mと1Gのパーティションはクラスタサイズが間違っているというエラーで失敗する
    * root 用に別のパーティションを作成

* grubが失敗したというエラーが出るなら、**Fn + Option + F2**で第3コンソールに切り替え、コンソールがアクティベートされアクティブに
なるまで**return**を押し、以下のコマンドを実行

```
./boot.sh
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

Macos上でusbメモリをフォーマットするために、ディスクユーティリティを開き、USBメモリ上で右クリックし(通常はリストの一番下の
デバイス)、消去を選択。次のオプションに従う:

```
Name: LIVE
Format: MS-DOS (FAT)
Scheme: Master Boot Record
```

それからターミナルを開き、次のコマンドを実行:

```
sudo su -
cd /Volumes/LIVE
curl -sL https://tg.st/u/asahi-debian-live.tar | tar -xf -
```

* Asahiインストーラを実行してOSまたはmin1+UEFIをインストールする必要あり


* NVMe上にEFIバイナリがありUSBメモリから起動したい場合は、countdown上でなにかキーを押してu-bootを中断し、
以下のcomamndを実行してusbから起動させる必要あり

```
run bootcmd_usb0
```

* USBメモリを接続したまま再起動すると、Debianのlivesystemが自動的に起動するはず。カーネルとinitrdを手動でロードしない場合はtabを使用。
xは0,1,2,...を試す

```
linux (hdX,msdos1)/vmlinuz
initrd (hdX,msdos1)/initrd.gz
boot
```

* パスワードなしで **root** としてログイン

* ネットワークや時間の設定方法については、**/root/quickstart.txt** ファイルを参照