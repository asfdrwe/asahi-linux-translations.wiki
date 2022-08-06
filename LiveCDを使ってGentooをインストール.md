2022/8/3時点の[Installing Gentoo with LiveCD](https://github.com/AsahiLinux/docs/wiki/Installing-Gentoo-with-LiveCD)の翻訳

---
## はじめに
Apple SiliconへのGentooのインストールは通常のamd64マシンにインストールするのと差はありません。
AsahiインストーラとAsahi Linux Minimal環境を利用して、秘伝のタレバージョンのGentoo LiveCDをブートストラップします。
これによってハンドブックにかなり忠実に従うことができます。

ハンドブックからの唯一大きくずれているのは、chadmed氏の[`asahi-gentoos support`](https://github.com/chadmed/asahi-gentoosupport) パッケージを
使用して、カーネル、GRUB、オーバーレイ、m1n1、U-Boot のインストールを自動化したことです。もちろん、手動でインストールすることも可能ですが、
システムの残りの部分を組み合わせてブートストラップするよりも時間がかかるでしょう。

この案内ではAsahi Linux のインストーラに慣れていることを前提にし、インストーラの使い方を説明することはありません。
を使用する手順を説明しません。

Asahi スクリプトを正しく動作させるためには、ESP を `/boot/efi` にマウントする必要があることに注意してください。
よって、`/etc/fstab`にマウントし、そのままにしておくとよいでしょう。

## 重要な前提情報

* カーネルをアップグレードする際には、initramfs を構築するために `genkernel` に `--all-ramdisk-modules` を渡す**必要があります**
  ブートに必要なソフト依存がいくつかあるので、initramfs にすべてのモジュールを入れなかった場合、システムがブートできない状態になります。
  もちろん、これは実際に initramfs を使用する場合にのみ適用されます。

* もし、[`asahi-audio`](https://github.com/chadmed/asahi-audio) パッケージを使用しているなら、PipeWire は `extra` と`gstreamer` 
USE フラグを付けてコンパイルする必要があります。そうしないと、PipeWire が `libsndfile` とリンクされなくなり、 FIRのロードを停止します。

* ツールチェインを clang/LLVM に変更する場合、`kmod` を gcc でビルドするように強制してください。 clangでビルドすると、システムが起動しなくなります。

## 手順1: Asahi Linux Minimalをセットアップ
Asahi Linux Minimal(最小ディスクサイズ以上、12GBで動作) をインストールし、ネットワークの設定を行います。
この環境には、iwdとNetworkManagerが付属しており、WiFiを設定することができます。
が付属しています。Ethernet接続は、起動時に自動的に処理されるはずです。

rootで `pacman -Syu`(もしくは、 AsahiLinux Desktopをインストールした場合、`sudo pacman -Syu`) を
実行して、システムをアップデートします。Asahi Linuxに再起動します。

`pacman -S git`または`sudo pacman -S git` を実行して、Git をインストールします。

## 手順2: [`asahi-gentoosupport`](https://github.com/chadmed/asahi-gentoosupport) をclone
このリポジトリは Apple Silicon で起動するための LiveCD のセットアップを自動化するものです。これをどこかにcloneして、ディレクトリに入ります。

## 手順3: 最新のLiveCDを入手
Gentoo サイトから最新の install-arm64-minimal イメージを入手します。これを行うには、おそらく `links' のようなテキストベースの
ウェブブラウザをインストールするのが最も簡単でしょう。
このイメージを `asahi-gentoosupport` を clone したディレクトリに `install.iso` という名前で保存します。
このとき、 `install.iso` という名前でなければなりません。

## 手順4: Gentoo LiveCDを起動するためにシステムを準備
`asahi-gentoos support`ディレクトリの中で `./genstrap.sh` を実行してください。これは自動的にシステムとLiveCDイメージの起動の準備をします。
* LiveCDからSquashFSを抽出
* Linux-asahi` カーネルモジュールとファームウェアを注入
* SquashFSをinitramfsで包む
* インストーラの GRUB メニューエントリを追加

## 手順5: Live Imageで再起動
マシンを再起動します。GRUBメニューが表示されたら、Gentoo Live Install Environmentを選択します。これで標準的なLiveCDが起動します。
ここから通常通りGentooをインストールし、カーネルとブートローダをインストールするタイミングで停止してください。

**注**: Asahi Linuxが設定したEFIシステムパーティションを含め、システム上の他の**どの**パーティションも絶対に**変更しないでください**。
Asahi Linuxで設定したEFIシステムパーティションは自由に変更できます。
スワップ領域を追加するために縮小するなど、Asahi Linux の **root** ファイルシステムだったパーティションに対して、何をすることも自由です。
だけれども、APFSパーティションやAsahi EFIシステムパーティションは絶対に削除**しないでください**。
警告しました...

## 手順6: Asahiのサポートファイルをインストール
`emerge -av dev-vcs/git` を実行してGitをマージし、`asahi-gentoosupport`を再度cloneしてください。`./install.sh` を
実行しプロンプトに従います。このあとは以下のとおりです:

* カーネル、ブートツール、(おそらく) パッチされたパッケージを提供する Asahi Overlay をインストール
* Apple Silicon 機器が正しく機能するために必要なブートツールとファームウェアをインストール
* Asahi Linux のカーネルソースを `asahi-sources` としてマージし、標準の `gentoo-sources` パッケージを置き換え
* 実行中のカーネルの設定を `/usr/src/linux/.config` にコピー
* カーネルを自動でビルド

Kbuild は特定の Kconfig オプションについて質問するかもしれません。今はそのデフォルトを受け入れてください。

これによりGRUB、カーネル、ブートツールを自分で設定するのを省くことができます。
このような機器ではGRUBやカーネルやブートツールを自分で設定するのは少し面倒で、起動できない Linux セットアップを残ってしまうかもしれません。

## 手順7: 楽しんでください！
通常のGentooインストール手順の残りを終了し、再起動して、楽しんでください！実行中の設定をArch/Asahi Linuxに基づいて
自分に適合するようにカーネルをカスタマイズするのは良いアイデアです。
実行中のカーネルと initramfs をフォールバックとして保存するのを忘れないでください。
何か問題が起きたときに GRUB から簡単に起動できます。