2022/7/5時点の[Installing Gentoo with LiveCD](https://github.com/AsahiLinux/docs/wiki/Installing-Gentoo-with-LiveCD)の翻訳

まだDeepLの結果を貼っただけ

---
## はじめに
Apple SiliconへのGentooのインストールは、通常のamd64マシンにインストールするのと大差ありません。
AsahiインストーラとAsahi Linux Minimal環境を利用して、秘密のソースバージョンのGentoo LiveCDをブートストラップします。
Gentoo LiveCD イメージをブートストラップします。

ハンドブックからの唯一の大きな逸脱は、[chadmed's `asahi-gentoos support`](https://github.com/chadmed/asahi-gentoosupport) パッケージを使用して、カーネル、GRTのインストールを自動化したことです。
カーネル、GRUB、オーバーレイ、m1n1、U-Boot のインストールを自動化するためです。もちろん、手動でインストールすることも可能です。
しかし、システムの残りの部分を組み合わせてブートストラップするよりも時間がかかるでしょう。

このガイドでは、あなたが Asahi Linux のインストーラに慣れていることを前提に説明しますし、インストーラの使い方を説明することはありません。
を使用する手順を説明しません。

Asahi スクリプトを正しく動作させるためには、ESP を `/boot/efi` にマウントする必要があることに注意し てください。
そのため、`/etc/fstab`にマウントし、そのままにしておくとよいでしょう。

## ステップ1：Asahi Linux Minimalのセットアップ
Asahi Linux Minimal をインストールし、ネットワークの設定を行います。この環境には、iwdとNetworkManagerが付属しており、WiFiを設定することができます。
が付属しています。Ethernet接続は、起動時に自動的に処理されるはずです。

sudo pacman -Syu` を実行して、システムをアップデートします。朝日リナックスで再起動します。

sudo pacman -S git` を実行して、Git をインストールします。

## Step 2: [`asahi-gentoosupport`](https://github.com/chadmed/asahi-gentoosupport) をクローンします。
このレポは Apple Silicon で起動するための LiveCD のセットアップを自動化するものです。これをどこかにクローンして、ディレクトリに入ります。

## Step 3: 最新のLiveCDを入手する
Gentoo サイトから最新の install-arm64-minimal イメージを入手します。これを行うには、おそらく `links' のようなテキストベースのウェブブラウザをインストールするのが最も簡単でしょう。
のようなテキストベースのウェブブラウザをインストールするのが最も簡単でしょう。このイメージを `asahi-gentoosupport` を clone したディレクトリに `install.iso` という名前で保存します。
このとき、 `install.iso` という名前でなければなりません。

## ステップ4: Gentoo LiveCDを起動するためにシステムを準備する
asahi-gentoos support`ディレクトリの中で `./genstrap.sh` を実行してください。これは自動的にシステムとLiveCDイメージの起動の準備をします。
* LiveCDからSquashFSを抽出します。
* Linux-asahi` カーネルモジュールとファームウェアをインジェクトします。
* SquashFSをinitramfsでラッピングします。
* インストーラの GRUB メニューエントリを追加する。

## ステップ5：ライブイメージで再起動する
マシンをリブートします。GRUBメニューが表示されたら、Gentoo Live Install Environmentを選択します。これで標準的なLiveCDが起動します。
ここから通常通りGentooをインストールし、カーネルとブートローダをインストールするタイミングで停止してください。

## Step 6: 朝日新聞のサポートファイルをインストールする
emerge -av dev-vcs/git` を実行してGitをマージし、`asahi-gentoosupport`を再度クローンしてください。./install.sh` を実行し、プロンプトに従います。これで
* カーネル、ブートツール、(おそらく) パッチされたパッケージを提供する Asahi Overlay をインストールします。
* Apple Silicon マシンが正しく機能するために必要なブートツールとファームウェアをインストールします。
* 朝日 Linux のカーネルソースを `asahi-sources` としてマージし、標準の `gentoo-sources` パッケージを置き換えます。
* 実行中のカーネルの設定を `/usr/src/linux/.config` にコピーする。
* カーネルを自動でビルドする

Kbuild は特定の Kconfig オプションについて質問するかもしれません。今はそのデフォルトを受け入れてください。

これは、GRUB、カーネル、ブートツールを自分で設定するのを省くことができます。
このようなマシンでは、GRUB、カーネル、ブートツールを自分で設定するのは少し面倒で、起動できない Linux セットアップを残すかもしれません。

## Step 7: 楽しんでください!
通常のGentooインストール手順の残りを終了し、再起動して、楽しんでください。カーネルをカスタマイズするのは良いアイデアです。
をカスタマイズするのが良いでしょう。実行中のカーネルと initramfs をフォールバックとして保存するのを忘れないでください。
をフォールバックとして保存しておくことを忘れないで下さい、何か問題が起きたときに GRUB から簡単に起動できるようになります。