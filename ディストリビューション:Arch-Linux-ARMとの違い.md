2022/3/16時点の[Distro:Differences from Arch Linux ARM](https://github.com/AsahiLinux/docs/wiki/Distro:Differences-from-Arch-Linux-ARM)の翻訳

まだDeepLの結果を貼っただけ

---
Asahi Linux プロジェクトは、Apple Silicon マシンの Linux サポートの最前線を紹介することを目的とした、設定済みの OS イメージを提供しています。私たちは [Arch Linux ARM](https://archlinuxarm.org/) をベースとして、私たち自身のパッケージリポジトリを追加することでこれを実現しています。このリビングドキュメントでは、私たちのイメージと vanilla ALARM との相違点を示します。

## ビルド

画像は [asahi-alarm-builder](https://github.com/AsahiLinux/asahi-alarm-builder/) レポのスクリプトを使用してビルドします。このスクリプトは公式の Arch Linux ARM generic rootfs パッケージから始まり、それをカスタマイズしていきます。

### イメージの形式

これらのイメージは、オンラインの Asahi Linux Installer で直接インストールするためのもので、特定のフォーマットに従って ZIP アーカイブにパッケージングされています。詳しくは [[Installer:OS Packages]] をご覧下さい。

## レポ

asahiレポには、Apple Siliconのサポートパッケージ、まだサポートがアップストリームされていないパッケージや継続的に開発されているパッケージのブリーディングエッジ版やパッチ版、Asahi Linuxのブランディングなどを入れて出荷しています。

これらのコンポーネントのほとんどはある程度オプションであり、Arch Linux ARM と大きく乖離することはないと考えています。

### ミラーリスト

現在のミラーリスト

* [https://cdn.asahilinux.org/$arch/$repo](https://cdn.asahilinux.org/aarch64/asahi) (Worldwide CDN kindly sponsored by [bunny.net](https://bunny.net/))
* [https://de.mirror.asahilinux.org/$arch/$repo](https://de.mirror.asahilinux.org/aarch64/asahi) (ドイツ)
* [https://jp.mirror.asahilinux.org/$arch/$repo](https://jp.mirror.asahilinux.org/aarch64/asahi) (日本)

jp.mirror.archlinuxarm.org](https://archlinuxarm.org/about/mirrors) のスポンサーになっていますが、ここでは Arch Linux ARM パッケージを再ミラーリングしていません (実際は上記のジャパンミラーと同じサーバーです)。

## ブートチェーン

Asahi Linux のリファレンスイメージは、U-Boot と GRUB を使った「フルファット」ブートチェーンを使用しています。

SecureROM → iBoot1 → iBoot2 → m1n1 (stage 1) → m1n1 (stage 2) → U-Boot → GRUB (UEFI) → Linux → initramfs → Arch

*SecureROM*と*iBoot1*はシステムの中核となるファームウェアであり、弊社では管理しておりません。*iBoot2* と *m1n1 (stage 1)* は Asahi Linux Installer によって提供され、通常、初期インストール後に変更されることはありません。m1n1 (stage 2)*以降については、Pacmanパッケージとして出荷・更新されます。

## Asahi Linux Core (アサヒリナックスコア)

Arch Linux ARM の軽量版リミックスです。

### [linux-asahi](https://github.com/AsahiLinux/PKGBUILDs/tree/main/linux-asahi)

私たちのメインカーネルパッケージです。通常、[AsahiLinux/linux](https://github.com/AsahiLinux/linux) の `asahi` ブランチからビルドされます。頻繁に更新され、しばしば最先端のカーネル (linux-next) をベースにしています。カーネルの設定は [こちら](https://github.com/AsahiLinux/PKGBUILDs/blob/main/linux-asahi/config)です。

このカーネルは、外部デバイスを使えるようにするために、USB デバイスドライバの多くの品揃えを構築していますが、Apple マシンに有用な PCI/SPI/I²C/SPMI/etc ドライバのみです (PCI ドライバは Thunderbolt が動けば有効になります)。Apple 以外のシステムで起動することは想定していません (ただし virtio ドライバはあるので、qemu VM で試したい人がいれば動くかもしれません - もしこれが必要で動かない場合は IRC で叫んでください)。

ほとんどのドライバはモジュールとしてビルドされていますが、コアなもの、`apple_wdt`、フレームバッファを早期に動作させるための `simpledrm` の依存性などは別です (Note: これは、DCP ドライバがほとんどのユーザにとって `simpledrm` よりも優先されるまでの一時的なハックで、その時点でフレームバッファのデバイスから GPIO バックライト機能を取り除き、`gpio-Macsmc` と deps をモジュールに変更します)。

まだ有効になっていない .config オプションが必要な場合は、IRC や issue [here](https://github.com/AsahiLinux/PKGBUILDs) で遠慮なくリクエストしてください。

### [asahilinux-keyring](https://github.com/AsahiLinux/PKGBUILDs/tree/main/asahilinux-keyring)

プロジェクトが配布するパッケージとレポのためのキーホルダーパッケージです。現在の署名者

* `Hector Martin Cantero <marcan@marcan.st>` (FC18F00317968B7BE86201CBE22A629A4C515DD5)
  * Linux カーネルプルリクエストのタグ署名に使用されているキーと同じです。署名のサブキーは、タッチモードが必須の冗長なYubiKeyに保持されています。マスターキーは2つのサイトにバックアップされ、非常に強力なパスフレーズで保護されており、オフラインのマシンでしかロックを解除できません。

Asahi イメージは Arch Linux の ARM レポとキーリングも継承しています。

### [m1n1-uboot](https://github.com/AsahiLinux/PKGBUILDs/tree/main/m1n1-uboot)

Apple Silicon マシンのブートローダスタック (デバイスツリーを含む)。から構築しました。

* 朝日リナックス/m1n1](https://github.com/AsahiLinux/m1n1)
* AsahiLinux/u-boot](https://github.com/AsahiLinux/u-boot)
* [AsahiLinux/devicetrees](https://github.com/AsahiLinux/devicetrees)

このパッケージは、コンポーネントを `/usr/lib/asahi-boot` に別々にインストールし、通常、アップグレード後の手順として、結合されたバイナリを `/boot/efi/m1n1/boot.bin` にコピーします (このディレクトリが存在しない場合を除きます)。

注意: コンポーネントは最終的なイメージを構築するために単に結合されるだけです (`cat m1n1.bin dtb/*.dtb u-boot-nodtb.bin > m1n1-uboot.bin`) 。このため、ユーザが選択した場合、実験用に簡単に置き換えることができます。TODO: パッケージのアンインストールやEFIパーティションのアンマウントをせずに、アップグレード後のステップを無効にする方法を提供します。

### [mkinitcpio](https://github.com/AsahiLinux/PKGBUILDs/tree/main/mkinitcpio)

アップストリーム `mkinitcpio` にいくつかのマイナーなパッチを当てました。アップストリームされたら、おそらくすぐに消えるでしょう。

### [asahi-scripts](https://github.com/AsahiLinux/PKGBUILDs/tree/main/asahi-scripts)

Apple Silicon マシンのメンテナンスと自動化のためのスクリプトです。AsahiLinux/asahi-scripts](https://github.com/AsahiLinux/asahi-scripts) からビルドしています。

* `/usr/bin/update-grub`: GRUB の設定を生成し、EFI システムパーティションに GRUB をインストール・更新します。
  * 正しいパーティション UUID を探します。
  * パーティションインデックスの代わりにUUIDでルートパーティションを検索するGRUBコアイメージを生成しインストールします（注：Debian/Ubuntuも似たようなことをします）。
  * `grub-mkconfig` を実行します。
* `/usr/bin/first-boot` と `first-boot.service`: usr/bin/first-boot` と `first-boot.service`: プリベークイメージの初回起動時に自動タスクを実行します。
  * rootfs の UUID をランダム化します。
  * EFIシステムパーティションのFATボリュームIDをランダム化します。
  * etc/fstab` を再作成します。
  * アップデイトグラブの実行（上記参照）
  * Pacman のキーリングを初期化します（通常は ALARM で手動で行います）。
* `/usr/bin/update-vendor-firmware` と `update-vendor-firmware.service`: usr/bin/update-vendor-firmware` and `update-vendor-firmware.service`: EFI システムパーティションからベンダーファームウェアを取得し、各起動時に /lib/firmware にインストール、または必要ならばアップグレードを行います。これは、WiFi を箱から出して動作させるために必要で、将来的にはより多くのドライバが必要になります。
* `systemd-udev-trigger-early.service`: * `systemd-udev-trigger-early.service`: NVMe モジュールが `update-vendor-firmware.service` の実行前にロードされ、EFI パーティションをマウントできるようにしますが、他のサブシステムがまだ使用できないファームウェアを要求しないようにするヘルパーサービスです。これは実際には他のブートプロセスと並行して実行されますが、 `update-vendor-firmware.service` は EFI パーティションがマウントされるのに依存し (マウントされるまで待ちます)、それが完了するまで `systemd-udev-trigger.service` をブロックします (これにより他のモジュールが早期にオートロードされるのを防いでいます)。
* `/lib/initcpio/install/asahi`: Apple Silicon システムで必要なモジュールを追加するための `mkinitcpio` フックです。これは、`mkinitcpio` の自動モジュール選択ロジックが、デバイスツリーにのみ表現され、モジュールの依存関係として表現されない、動的なデバイスプロバイダの依存関係に従えないために必要です (例えば、 `nvme_apple` とその直接の依存関係である `apple-rtkit` と `apple-sart` は取り込んでも、実際にNVMe デバイスを調べるために必要となる `apple-mailbox` は取り込めないでしょう) 。これは `mkinitcpio` 時のモジュールのフィルタリングと選択だけに関係することに 注意してください。udev は実行時にモジュールのエイリアスをデバイスにマッチさせる 方法を知っているので、必要なモジュールは *適切にロードされます*。

### プリインストールされているアップストリームパッケージ

* `grub`: UEFI モードで使用される Linux ブートローダ。これは U-Boot UEFI サービスを使っているので、GRUB 自身に Apple Silicon 特有のパッチは必要ありません。
* `iwd`: WiFiに接続できるようにするためのものです。

### 調整/ハック

* `/etc/grub.d/30_uefi-firmware` を削除しました (時々壊れたりノイズを発生させるようで、これらのプラットフォームでは役に立ちません)。TODO: 何が問題なのか正確に把握して、アップストリームで修正する。シェルスクリプトでバイナリデータをパースしようとしているようだ...。
* `sshd.service` はセキュリティ上の理由からデフォルトでは無効になっています。セキュリティ上の理由から `sshd.service` はデフォルトでは無効になっています。 `alarm` と `root` ユーザのパスワードを変更した後に、手動で有効にしてください。
* 標準の `systemd-firstboot.service` には、初回起動時のプロンプトを無効にするオーバーライドがあります (`/etc/systemd/systemd-firstboot.service.d/no-prompt.conf`) UX がひどく、長くかかるとユニットのタイムアウトがキックされるので、無効にします。ユーザーは、タイムゾーンを後で手動で設定する方がよいでしょう。マシンIDをランダム化するためのツールはまだ実行されています。

## Asahi Linux Plasma

KDE Plasma 環境と、Apple Silicon 上ですぐに使えるパッケージがプリインストールされたイメージです。

(TODO)
