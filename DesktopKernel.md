2022/2/9時点の[DesktopKernel](https://github.com/AsahiLinux/docs/wiki/DesktopKernel)の翻訳

---
このページでは、最新の機能を備えたデスクトップカーネルを構築する方法を説明します。また、ASAHI のすべての
機能を利用するために必要なすべてのカーネルオプションと、どれを無効にした方が良いかをリストアップしています。

# 現在のデスクトップカーネル

```
# Install Build Dependencies
sudo apt install -y gcc-aarch64-linux-gnu device-tree-compiler

git clone --depth 1 https://github.com/AsahiLinux/linux -b smc/work
cd linux
curl -s https://tg.st/u/9ce9060dea91951a330feeeda3ad636bc88c642c.patch | git am -
curl -s https://tg.st/u/5nly | git am -
curl -s https://tg.st/u/0wM8 | git am -
curl -s https://tg.st/u/m1-config-smc-2022-02-06 > .config

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j64 Image.gz modules dtbs
```

debian パッケージをビルドする場合

```
make -j $(( 2* `nproc`)) V=0 bindeb-pkg
```

# カーネルオプション

すべての機能を得るためには以下のカーネルオプションが必要です。FIXME: 無線LANのオプションがいくつか抜けているようです。

```
CONFIG_APPLE_ADMAC=y
CONFIG_APPLE_AIC=y
CONFIG_APPLE_DART=y
CONFIG_APPLE_MAILBOX=y
CONFIG_APPLE_PMGR_PWRSTATE=y
CONFIG_APPLE_RTKIT=y
CONFIG_APPLE_SART=y
CONFIG_APPLE_WATCHDOG=y
CONFIG_ARCH_APPLE=y
CONFIG_BRCMFMAC=m
CONFIG_BRCMFMAC_PCIE=y
CONFIG_COMMON_CLK_APPLE_NCO=y
CONFIG_DRM_SIMPLEDRM=y
CONFIG_FW_LOADER_USER_HELPER=n
CONFIG_FW_LOADER_USER_HELPER_FALLBACK=n
CONFIG_HID_APPLE=y
CONFIG_HID_MAGICMOUSE=y
CONFIG_I2C_APPLE=y
CONFIG_NVME_APPLE=y
CONFIG_PCIE_APPLE=y
CONFIG_PCIE_APPLE_MSI_DOORBELL_ADDR=0xfffff000
CONFIG_PINCTRL_APPLE_GPIO=y
CONFIG_SND_SIMPLE_CARD=y
CONFIG_SND_SOC_APPLE_MCA=y
CONFIG_SND_SOC_CS42L42=y
CONFIG_SND_SOC_TAS2770=m
CONFIG_SPI_APPLE=y
CONFIG_SPI_HID_APPLE_CORE=y
CONFIG_SPI_HID_APPLE_OF=y
CONFIG_USB_DWC3=y
CONFIG_USB_DWC3_PCI=y
CONFIG_NLMON=m
CONFIG_CFG80211_WEXT=y
CONFIG_MMC_SDHCI_PCI=y
```

以下のカーネルオプションは無効にしてください。そうしないと、正しいファームウェアのロードにタイムアウトが発生して永遠に時間がかかります。

```
CONFIG_FW_LOADER_USER_HELPER_FALLBACK
CONFIG_FW_LOADER_USER_HELPER
```