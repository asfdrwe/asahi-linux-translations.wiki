2021/5/28時点の[HW:APCIe](https://github.com/AsahiLinux/docs/wiki/HW:APCIe)の翻訳

---
PCIeホスト・ブリッジには少なくとも一部のSynopsys DesignWare由来のロジックが含まれています。 
PCIEコンフィグスペースのオフセット0x8f8/0x8fcにエンコードされているリリースバージョンはバージョン530*-ea15（5.30a-ea15）を示しています。

## ADT バインディング

| プロパティ | 値 | 意味 |
|-------------------|------------------|-------------------|
| compatible        | apcie,t8103      | 互換性のある文字列 |
| #address-cells    | 3                | 通常のPCI DT: `<BAR type><addr>len>` |
| #size-cells       | 2                | 通常のPCI DT     |
| interrupt-parent  | -                | AICの親ハンドル    |
| interrupts        | (0x2b7, 0x2ba, 0x2bd) | 管理用の割り込み。AERかも？ |
| msi-parent-controller | -            | AICの親ハンドル   |
| #msi-vectors      | 32               | MSI用のAICのIRQの数 |
| msi-address       | 0xfffff000       | MSI-X address BARにこれをプログラム |
| msi-vector-offset | 0x2c0            | (これ + msi_id)をMSI-X device BAR内のMSI-X value fieldへ |
| #ports            | 3                | DARTバインディングの数 |
| apcie-common-tunables | 0x2c, 0x4, 0xff, 0x0, 0x1, 0x0, 0x54, 0x4, 0xffffffff, 0x0, 0x140, 0x0 | ?
| apcie-axi2af-tunables | todo | ? |
| apcie-phy-tunables | todo | ? |
| apcie-phy-ip-pll-tunables | todo | ? |
| apcie-phy-ip-auspma-tunables | todo | ? |

### レジスタ

| アドレス | 長さ | 意味 |
|-------------|-------------|----------------------------|
| 0x690000000 | 0x10000000  | ECAM space
| 0x680000000 | 0x40000     | Ctrl
| 0x680080000 | 0x90000     | Phy config
| 0x6800c0000 | 0x20000     | ?
| 0x68c000000 | 0x4000      | ?
| 0x3d2bc000  | 0x1000      | ?
| 0x681000000 | 0x8000      | port0 link / control registers
| 0x681010000 | 0x1000      | port0
| 0x680084000 | 0x4000      | port0 phy
| 0x6800c8000 | 0x16610     | port0
| 0x682000000 | 0x8000      | port1 link / control registers
| 0x682010000 | 0x1000      | port1
| 0x680088000 | 0x4000      | port1 phy
| 0x6800d0000 | 0x6000      | port1
| 0x683000000 | 0x8000      | port2 link / control registers
| 0x683010000 | 0x1000      | port2
| 0x68008c000 | 0x4000      | port2 phy
| 0x6800d8000 | 0x6000      | port2

## 既知のレジスタの意味

|    空間   |    オフセット   |      名前      | 意味または値       |
|-------------|--------------|----------------|------------------------|
| Ctrl        | 0x28         | Refclk         | 1 << 4 は良好
| Ctrl        | 0x50         | ?              | PCIeを有効にするために1を書き込む
| Ctrl        | 0x58         | ?              |  0x50の書き込み後に1を読み出す
| Phy config  | 0x0          | ?              | ビット0x1と0x2を書き込むとそれぞれ0x4と0x8が切り替わる
| portX link  | 0x100        | pcielint　
| portX link  | 0x208        | linksts        |ビット0x1はリンクが有効であることを意味。0x804への書き込みが必要
| portX link  | 0x210        | linkcdmsts
| portX link  | 0x800        | ?              | initializeRootComplex()で読み込む
| portX link  | 0x804        | ?              | enablePortHardware()で読み込む
| portX phy   | 0x0          | PhyGlueLaneReg / RefClockBuffer | ビット0x1と0x2を書き込むと、ビット0x4と0x2がそれぞれトグルされる

## 調整項目
以下の調整項目はポートごとにPCIeブリッジデバイスのコンフィグ空間で動作します。

### pcie-rc-tunables
2020 M1 miniでは、この一連のレジスタ書き込みはその他のレジスタと同様に標準化されたケイパビリティ構造のいくつかのビットを変更します。
| レジスタ | ケイパビリティ | 効果 |
|----------|------------|--------|
| 0x194    | L1 PM Substates | Port Common_Mode_Restore_Timeをクリア |
|          |                 | Port T_POWER_ON Scaleをクリア |
|          |                 | Port T_POWER_ON Valueをクリア|
| 0x2a4    | Data Link Feature | データリンク機能エクスチェンジイネーブルをクリア|
| 0xb80    |             | （拡張）ケイパビリティ構造の一部ではない |
| 0xb84    |             | （拡張）ケイパビリティ構造の一部ではない |
| 0x78     | PCI Express |  Max_Read_Request_Sizeをクリア|

### pcie-rc-gen3-shadow-tunables
| レジスタ | ケイパビリティ | 効果 |
|----------|------------|--------|
| 0x154    | Secondary PCI Express | ダウンストリームポート8.0GT/sトランスミッタープリセットの設定 |
|          |                       | アップストリームポート8.0GT/sトランスミッタープリセットの設定 |
| 0x890    |            | （拡張）ケイパビリティ構造の一部ではない |
|          |            | Synopsys DesignWareのPCIe GEN3_RELATEDレジスタと思われる |
| 0x8a8    |            | （拡張）ケイパビリティ構造の一部ではない |
|          |            | Synopsys DesignWareのPCIe GEN3_EQ_CONTROLレジスターのようだ |

### pcie-rc-gen4-shadow-tunables
| レジスタ | ケイパビリティ | 効果 |
|----------|------------|--------|
| 0x178    | Physical Layer 16.0 GT/s | ダウンストリームポート 16.0 GT/s トランスミッタープリセットの設定 |
|          |                          | アップストリームポート 16.0 GT/s トランスミッタープリセットの設定 |
| 0x890    |            |  |
|          |            | （上記参照) |
| 0x8a8    |            |  拡張）ケイパビリティ構造の一部ではない|
|          |            | （上記参照) |

つまり、文書化されたレジスタの変更はいくつかの(バグのある？)機能を無効にすると同時に、レーンのイコライジングの調整も行うようです。xnuドライバで特定のシリコンrevを指定しなくても、未来のシリコンのrespinでこの機能を再び有効にしたいとAppleは考えているのではないでしょうか？

## DT バインディング

ここではDT バインディングがどのように見えるかを説明します:
```
                pcie0: pcie@690000000 {
                        compatible = "apple,t8103-pcie";
                        reg = <0x6 0x90000000 0x0 0x1000000>,
                              <0x6 0x80000000 0x0 0x4000>,
                              <0x6 0x81000000 0x0 0x8000>,
                              <0x6 0x82000000 0x0 0x8000>,
                              <0x6 0x83000000 0x0 0x8000>;
                        reg-names = "config", "rc", "port0",
                                    "port1", "port2";

                        interrupt-parent = <&aic>;
                        interrupts = <AIC_IRQ 695 IRQ_TYPE_LEVEL_HIGH>,
                                     <AIC_IRQ 698 IRQ_TYPE_LEVEL_HIGH>,
                                     <AIC_IRQ 701 IRQ_TYPE_LEVEL_HIGH>;

                        msi-controller;
                        msi-parent = <&pcie0>;
                        msi-ranges = <704 32>;

                        iommu-map = <0x100 &dart0 1 1>,
                                    <0x200 &dart1 1 1>,
                                    <0x300 &dart2 1 1>;
                        iommu-map-mask = <0xff00>;                       

                        clocks = <&pcie_core_clk>, <&pcie_aux_clk>,
                                 <&pcie_ref_clk>;
                        pinctrl-0 = <&pcie_pins>;
                        pinctrl-names = "default";

                        bus-range = <0 7>;
                        #address-cells = <3>;
                        #size-cells = <2>;
                        ranges = <0x43000000 0x6 0xa0000000 0x6 0xa0000000
                                  0x0 0x20000000>,
                                 <0x02000000 0x0 0xc0000000 0x6 0xc0000000
                                  0x0 0x40000000>;

                        clocks = <&pcie_core_clk>, <&pcie_aux_clk>,
                                 <&pcie_ref_clk>;
                        pinctrl-0 = <&pcie_pins>;
                        pinctrl-names = "default";

                        device_type = "pci";

                        pci@0,0 {
                                device_type = "pci";
                                reg = <0x0 0x0 0x0 0x0 0x0>;
                                reset-gpios = <&gpio 152 0>;
                                max-link-speed = <2>;

                                #address-cells = <3>;
                                #size-cells = <2>;
                                ranges;
                        };

                        pci@1,0 {
                                device_type = "pci";
                                reg = <0x800 0x0 0x0 0x0 0x0>;
                                reset-gpios = <&gpio 153 0>;
                                max-link-speed = <2>;

                                #address-cells = <3>;
                                #size-cells = <2>;
                                ranges;
                        };

                        pci@2,0 {
                                device_type = "pci";
                                reg = <0x1000 0x0 0x0 0x0 0x0>;
                                reset-gpios = <&gpio 33 0>;
                                max-link-speed = <1>;

                                #address-cells = <3>;
                                #size-cells = <2>;
                                ranges;
                        };
                };
```

`apple,msi-base-vec`と`apple,msi-num-vecs`のプロパティを除いて、これらはすべて標準的なバインディングです。 `apple,msi-base-vec`と`apple,msi-num-vecs`のプロパティは既存のパターンに従っており、例えば、`arm,msi-base-spi`や`loongson,msi-base-vec`に適合します。

いくつかの未解決の問題:

* どのレジスタブロックを公開するか？ ADTには全部で17個のレジスタセットが存在。 m1n1がこれらを読み込んで適用すること及びにこれらがAPCIeハードウェアブロックの一部ではないことから、『ヒューズ(fuses)』レジスタセットを除外することには意味あり。 上記の例では、Corelliumと同じレジスタセットを公開しているが、長さはADTにあるものに調整。 これはPCIeリンクを立ち上げるために必要な最小限のセット。 `Reg-names`の使用は後からセットを追加できることを意味
* WiFi/BT PCIeデバイスはどのようにして有効にするのか?  このデバイスはPCIeデバイスとして表示される前にSMCを通じて明示的に有効にする必要あり。 これはAppleが『機内モード(Airplane Mode)』をどのように実装しているを示し、このためにADTには別の『amfm』ノードがあることを示している。 そのため、この処理を行う rfkill デバイス/ノードを用意することは意味あり。 うまくいけば、PCIeリンクを（再）トレーニングできるように、APCIeデバイスがオンになったときに割り込みを取得

この提案されたバインディングはu-bootとOpenBSDで正常に実装/テストされています。 しかし、このすべてを動作させるためには、クロックとpinctrl/gpioとDARTのバインディングがまだ必要です。