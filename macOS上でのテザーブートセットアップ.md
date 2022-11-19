2022/11/13時点の[Tethered boot setup on macOS](https://github.com/AsahiLinux/docs/wiki/Tethered-boot-setup-on-macOS)の翻訳

まだdeeplの結果を貼っただけ

---
# macOSホストでのテザーブートセットアップ

このガイドでは、macOS ホストでのテザーブートの前提条件のセットアップについて、より詳しく説明します。

## macOS ホスト

ホストの要件

* 最近の MacOS が動作する Apple のコンピュータ。
  * ソフトウェアのインストールやコンパイルに十分なディスクスペースがあること。
  * ホストに空き USB ポートがあること
  * USB-A/USB-C または USB-C/USB-C ケーブル
  * 前提条件のインストール](#installing-prerequisite-software)

でテストしています。

* iMac 27' late 2015でmacOs Big Sur 11.7(20G817)が動作しています。

## シリアルポートの設定

macOs の m1n1 UART デバイス名は、Linux ホストのもの (Linux では `/dev/m1n1` と `/dev/m1n1-sec`) とは違います。一般的には以下のようなデバイス名です。

* `/dev/cu.usbmodemP_01` は m1n1 propy クライアントが使用するプライマリ UART デバイスです。
* `/dev/cu.usbmodemP_03` は、テザリングされたマシンが起動したときに、m1n1ハイパーバイザーに接続するためのセカンダリUARTデバイスです。

デバイス名はあなたのマシンや設定によって変わる可能性があるので注意してください。

## m1n1 バックドアを起動する

シャットダウン(電源オフ)して、ターゲットマシーンに USB ケーブルを接続し、ホスト上で以下のコマンドを実行します。

``shell
~/asahi/m1n1/proxyclient/tools/picocom-sec.sh
```

ここで、テザリングされたマシンを起動します。picocom-sec.sh` スクリプトはデバイスを待ち、デバイスが現れると接続し、m1n1ハイパーバイザーのバックドアをトリガーします。

``コンソール
picocom v3.1

ポート番号は: /dev/cu.usbmodemP_03
フローコントロール: なし
ボーレート : 500000
:
:
```

これで、m1n1ハイパーバイザーはm1n1プロキシクライアントツールからコマンドを受け付けることができるようになりました。

``shell
$ python3 ~/asahi/m1n1/proxyclient/tools/shell.py
:
:
TTY> Waiting for proxy connection... . 接続されました!
ADT (0x00058000 bytes)の取得中....
m1n1 base: 0x802848000
楽しんでください。
>>>
```

### 実際のデバイス名の検索

pyserial` をインストールし、以下のコマンドを実行します (ターゲットマシンがホストに接続されていることを確認します)。

``shell
while : ; do pyserial-ports ; sleep 1 ; done
```

テザリングされたマシンをコールドブートして(電源オフの状態から)、新しいデバイスが現れるのを待ちます。デバイス名をメモしてください(番号の小さい方がメインのm1n1 UARTデバイス、もう一方がm1n1であるべきです。)。

## Installing prerequisite software (前提条件となるソフトウェアのインストール)

### Homebrewのインストール

macOS ホストにソフトウェアをインストールする最も好ましい方法は、`homebrew` パッケージマネージャを使用することで、これは単純な chell コマンドを実行する問題です。

ターミナルウィンドウを開き (`[Cmd]`+`[Space]` キーを押し、`iterm` と入力して `[Enter]` を押す)、以下のコマンドを入力してください (不明な場合は [Homebrew web site] (brew.sh) を参照してください)。

``shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"。
```

### Python >= 3.9 のインストール

macOS は Python 3.8 をバンドルしていますが、ホスト上で動作する m1n1 スクリプト部分と、テザリングされたマシン上の m1n1 ハイパーバイザーを puppete するために、Python 3.9 以降が必要です。

``shell
brew install python3
```

目的の python 実行ファイルにアクセスできることと、必要最小限のバージョンを取得できることを確認します。

``shell
$ type python3
python3 は /usr/local/bin/python3 です。
$ python3 --バージョン
Python 3.10.8
```

### LLVMのインストール

m1n1とその依存関係、およびカーネルのビルドにはCコンパイラが必要です。LLVMはAsahiの推奨コンパイラです。

シェル
brew install llvm
```

### pyserialのインストール

pyserial は m1n1 に必要で、m1n1 の起動時に macOS から公開されるシリアルポートデバイスの名前を特定するのに役立ちます。

```shell
pip3 install pyserial construct serial.tool.
```

pyserial-ports` がインストールされていることを確認します。

```shell
$ type pyserial-ports
pyserial-portsは /usr/local/bin/pyserial-ports です。
```

### picocomのインストール

m1n1プロキシとの通信を確立するには、シリアルポート通信ソフトウェアが必要です。シリアルターミナルとして使用するために、homebrewで利用可能な `picocom` のインストールを推奨します。

シェル
brew install picocom
```

### img4tool のインストール (オプション)

Homebrew Tap を使うか、手動でインストールしてください。

#### Homebrew タップを使う

Homebrewでのインストールを容易にするためにタップを作成しました。タップを追加してインストールするだけです。

シェル
brew タップ aderuelle/homebrew-tap
brew img4tool をインストールします。
```

#### 手動でインストール

macOS の純正カーネルを起動するつもりなら、ターゲットマシン上にインストールされた macOS の kernlecache から実際のカーネルファイルを抽出するためにこれらのツールが必要になります。macOS 用のプリコンパイルバージョンがない場合は、コンパイルする必要があります。

このステップでは、ホームディレクトリに `asahi` フォルダを作成し、そこにすべてをクローンします。さらに、システムの残りの部分を混乱させないために、すべてを `~/asahi/deps` フォルダにインストールします。

まず、`libgeneral`をクローンし、ビルドしてインストールします。

シェル
cd ~/asahi
git clone https://github.com/tihmstar/libgeneral.git
cd libgeneral
./autogen.sh
./configure --prefix=/Users/alexis/asahi/deps
make && make install
```

次に、`img4tool`をクローンし、ビルドしてインストールします。

```シェル
cd ~/asahi
git clone https://github.com/tihmstar/img4tool.git
cd img4tool
./autogen.sh
PKG_CONFIG_PATH=~/asahi/deps/lib/pkgconfig ./configure --prefix=~/asahi/deps
make && make install
```

img4tool` のバイナリにアクセスできるように `PATH` 変数を更新します。

シェル
エクスポートPATH=~/asahi/deps/bin:$PATH
```


