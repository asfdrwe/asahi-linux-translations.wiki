2021/1/16時点の[SW:Linux:X11](https://github.com/AsahiLinux/docs/wiki/SW:Linux:X11)の翻訳

まだDeepLの結果を貼っただけ

---
# X11の実行
 * カーネルを次のようにビルドすると、非加速型の X11 を実行できます。
CONFIG_DRM_FBDEV_EMULATION=y` です。
 * そのカーネルを起動した後、関連する xserver fbdev をインストールします (debian の場合)。
`sudo apt install xserver-xorg-video-fbdev` をインストールします。
 * その後、Xを起動してみてください。
`startx`
 * もし問題があれば、Xserverのログからエラーメッセージを探します。
`less /var/log/Xorg.0.log`.
 * X が起動したと仮定すると、ウィンドウマネージャを設定する必要があります。
 * 私は非常に軽いキーボードベースのfluxboxをインストールしました。
ラップトインストールフラックスボックス`
 * シンプルなグラフィカルなログイン画面を得るために
`apt install xdm`
 * Xターミナル **konsole** をインストールしました。
`apt install konsole`
 * ウェブブラウザは、Chromeが特別なカーネルページングサポートを必要とするため、Firefoxをインストールしてください（現時点では利用できません）
`sudo apt install firefox-esr`.

(![Macbook Air 2020で動くX11](https://raw.githubusercontent.com/amworsley/asahi-wiki/main/images/mba-xorg-fbdev.png))