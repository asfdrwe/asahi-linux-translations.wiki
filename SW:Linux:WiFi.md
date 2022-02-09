2021/12/21時点の[SW:Linux:WiFi](https://github.com/AsahiLinux/docs/wiki/SW:Linux:WiFi)の翻訳

まだDeepLの結果を貼っただけ

---
# WiFi対応
## MacOS では、[Glanzmann氏のメモ](https://tg.st/u/asahi.txt) に従って WiFi ファームウェアを入手してください。
 * インストーラをクローンする  
`git clone https://github.com/AsahiLinux/asahi-installer`
 * srcディレクトリに移動します。
cd asahi-installer/src`。
 * ファームウェアをtarファイルに取り込みます。
`python3 -m firmware.wifi /usr/share/firmware/wifi /tmp/linux-firmware.tar` とします。
## ファームウェアのインストール
 * [USBドライブ](https://github.com/asfdrwe/asahi-linux-translations/wiki/SW:Linux:USB-drive)または
[nvme](https://github.com/asfdrwe/asahi-linux-translations/wiki/SW:Linux:NVME)で起動したLinuxの場合 
rootfs ファームウェアのディレクトリを作成します。
`sudo mkdir -p /usr/lib/firmware`.
 * 先ほど解凍したwifiファームウェアをインストールします。
`sudo tar -C /usr/lib/firmware -xf firmware.tar`.
 * その他のネットワーク/WiFi パッケージをインストールします。
## WiFiを使えるようにする
 * [wifi/take5](https://github.com/AsahiLinux/linux/tree/wifi/take5) ブランチなど、M1 WiFI をサポートした Asahi Linux カーネルをビルドしておく必要があります。
 * [m1n1 over USB](https://github.com/asfdrwe/asahi-linux-translations/wiki/SW:Linux#%E7%9B%B4%E6%8E%A5%E8%B5%B7%E5%8B%95) でカーネルを起動する前に、以下のスクリプトを実行して、WiFi ハードウェアを有効にします。
`python3 ./proxyclient/experiments/pcie_enable_devices.py` とします。
 * 他の方法もありますが、私はDebian linuxでこの方法をとりました。
 * Linux カーネルが起動した後、通常のツールで WiFi デバイス (wlan0) を見ることができるようになるはずです。
`ip a l`
 * 通常のLinuxツールでネットワーク接続を開始することができます。
  * 設定ファイルを編集してください。

```
auto wlan0
iface wlan0 inet dhcp
    wpa-ssid YOUR_SSID
    wpa-psk YOUR_WIFI_PASSPHRASE
```

 * 次に、インターフェース（wlan0）を起動します（-v => 詳細情報）。
`sudo ifup -v wlan0`.