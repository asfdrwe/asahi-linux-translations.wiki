2022/3/20時点の[Fedora](https://github.com/AsahiLinux/docs/wiki/Fedora)の翻訳

訳注: このページの内容は失敗するとM1 Macが起動しなくなったりリカバリーできなくなる可能性があります。

---
# Debian インストーラを使って Fedora をインストール
[撮影動画] (https://tg.st/u/m1-fedora.mp4)

* 1tr（シャットダウン、電源ボタン20秒長押し、オプション選択）またはmacosから以下を実行

```
curl -sL tg.st/d｜sh
```

* インストーラーの流れに沿って、手順を読みながら進める

* Fedora でセットアップウィザードを完了する

* シェルを開いて以下のコマンドを実行

```
df -h /
resize2fs /dev/nvme0n1p5 # or whatever your root device is
tar -C /lib/firmware -xf /boot/efi/vendorfw/firmware.tar
reboot
```

* 再起動後、ログインし、「設定」→「ネットワーク」で無線LANの設定を行う

# アップデート後、システムが起動しない
Sandor氏がアップデート後にシステムが起動しなくなるという問題を指摘しました。もしそうなった場合は、再起動して、grubの中でShiftキーを押しながら、
grubの中の『Asahi』という最初のエントリを選択する必要があります。それからシステムは起動します。今後この問題を避けるためには、rootで
以下のコマンドを実行し、fedoraカーネルをdeinstallし、今後更新しないようにする必要があります。

```
rpm -qa | grep kernel-core | xargs yum remove -y
```

新規にインストールする場合、この問題は修正されています。

# どのようにこのイメージはビルドされたのですか
Fedora-Workstation-35-1.2.aarch64.raw.xz をダウンロードし、解凍して全パーティションをloopback mountしました。
次にminiのDebianライブスティックを起動し、root用のパーティションを作成し(ESPはすでに存在)、それらをmount して、loopbackから
ファイルをコピーしました。オリジナルのrawイメージはbtrfsを使用していました。遅く好きではないのでext4を使用しました。それから
カーネル、モジュール、設定、system.mapをコピーして、dracutを使ってinitrdを作りました。それから /etc/fstab を修正して、
grub を修正して、正しいパスから grub.cfg を拾えるようにしました。それからライブファイルシステムを使ってパーティションを10GBにリサイズし、
空き容量を0にしました。最後に、root パーティションからディスクイメージを、/boot/efi から tar を作成しました。また、
アップデート中に新しいfedoraカーネルがインストールされないように、kernel-coreパッケージを削除しました。