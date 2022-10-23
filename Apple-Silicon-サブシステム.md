2022/10/19時点の[Apple Silicon Subsystems](https://github.com/AsahiLinux/docs/wiki/Apple-Silicon-Subsystems)の翻訳

---
これらのページは特定のプラットフォームサブシステムの特徴を詳述しています。機能別に大雑把に分類します。

### 一般的概要
* [[Apple Siliconの紹介]]
* [[アクセラレーターエンジン]]

### コプロセッサとアクセラレータ
* [[HW:AGX]] - AppleのPowerVR派生のタイルベースのdeferred renderer(訳注: [遅延レンダラ](https://ja.wikipedia.org/wiki/%E9%81%85%E5%BB%B6%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0))
* [[HW:SEP]] - Secure Enclave(セキュアエンクレーブ)、Appleの暗号・生体認証・セキュリティエンジン

### プラットフォーム制御論理
* [[HW:AIC]] - Apple Interrupt Controller, Apple割り込みコントローラ
* [[HW:WDT]] - Watchdog Timer, ウォッチドックタイマ
* [[HW:SMC]] - System Management Controller, システム管理コントローラ
* [[HW:AGX]] - AppleのPowerVR派生のタイルベースの遅延レンダラ(deferred renderer)
* [[HW:ASC]] - AppleのMailbox風ファームウェアインタフェース

### プラットフォーム初期化及びに起動
* [[SW:Boot]]
* [[SW:MachO Boot Protocol]]
* [[HW:Memory map]]
* [[HW:SMP spin up]]
* [[FW:ADT]] (Apple DeviceTree)
* [[SW:NVRAM]] 

### アプリケーションプロセッサ
* [[HW:ARM System Registers]]
* [[HW: SPRR and GXF]]
* [[HW:CPU debug registers]]
* [[HW:Apple Instructions]]

### I/O
* [[HW:APCIe]] (Apple PCIe controller, Apple PCIeコントローラ)
* [[HW:GPIO]]
* [[HW:Debug USB]]
* [[HW:USB PD]]
* [[SW:Storage]]

### 周辺機器(Peripherals)
* [[HW:Camera]] - Broadcom カメラ及びにISP