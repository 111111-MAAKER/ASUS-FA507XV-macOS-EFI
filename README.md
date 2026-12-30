# 华硕天选 4 锐龙版 FA507XV · macOS Tahoe 26 EFI

这份配置来自一台 ASUS TUF Gaming A15 FA507XV。使用 OpenCore 1.0.8 DEBUG 引导，保留原装联发科 MT7921 网卡。配置基于 [StarsAC 的同机型项目](https://github.com/StarsAC/tx4-macOS-EFI) 调整，最近一次更新为 2026 年 12 月 26 日。

**首次使用前必须填写自己的 SMBIOS 信息。** 发布包中的机器标识均为占位值。

## 实机配置

| 部件 | 型号及配置 |
| --- | --- |
| 机型 / BIOS | ASUS TUF Gaming A15 FA507XV / FA507XV.314 |
| CPU | AMD Ryzen 9 7940H |
| 内存 | 16 GB DDR5-4800，8 GB × 2 |
| 核显 | AMD Radeon 780M，1002:15BF |
| 独显 | NVIDIA GeForce RTX 4060 Laptop GPU，10DE:28E0 |
| Wi-Fi | MediaTek MT7921 Wi-Fi 6，14C3:7961 |
| 蓝牙 | MediaTek USB Bluetooth，13D3:3563，XHC0 HS05 |
| 有线网络 | Realtek PCIe GbE，10EC:8168 |
| 内置声卡 | Realtek ALC256，10EC:0256，布局 33 |
| 摄像头 | Sonix USB 摄像头 |
| macOS 所在硬盘 | TOPMORE Capricornus 2 TB NVMe，200 GiB APFS 分区 |
| Windows 所在硬盘 | WD PC SN740 512 GB NVMe |

## 实测范围

本机已完成 macOS 安装、进入桌面并登录 Apple 账户。新版声卡和蓝牙驱动写入后通过了文件校验，仍需实测扬声器、麦克风、蓝牙配对及唤醒重连。显卡硬件加速、AirDrop 和电话接力仍待确认。原生 iPhone 镜像需要 Apple 芯片或 T2，本机缺少对应硬件。

| 功能 | 本版设置 |
| --- | --- |
| 无线与蓝牙 | AirportMtkWlan、AirportMtkBtFw、AirportMtkBtPatcher 2.4.8，关闭屏蔽 WLAN 的 SSDT |
| 音频 | SimpleHDA 1.0.3 内置 ALC，shdaid=33，外置 AppleALC 已禁用 |
| 有线网络和存储 | RealtekRTL8111、NVMeFix |
| 输入及电源 | VoodooI2C、VoodooPS2、USBMap、SMCBatteryManager、BrightnessKeys |
| 引导 | MacBookPro16,2，保留 AMD 固件写入保护。模拟 NVRAM 驱动曾在本机卡住启动，已撤回 |

## 使用步骤

1. 下载发布页的 EFI 压缩包，解压后确认有 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`。先备份自己的 EFI，保留可启动的救援 U 盘。
2. 在 `PlatformInfo → Generic` 填入自己的 SystemSerialNumber、MLB、SystemUUID 和 ROM（6 字节 Data）。升级已有系统时保留原有的专属值。用 OpenCore 1.0.8 配套的 ocvalidate 校验。
3. 先用独立 FAT32 U 盘测试，将 EFI 文件夹放到根目录。按同机型项目说明使用独显直连，开机按 Esc 选择 U 盘。首次安装先选 `1401: Start once without NVIDIA driver`，返回引导菜单后再选安装或恢复卷。
4. 进入桌面后按 1401 项目说明安装匹配版本的显卡驱动。压缩包仅含引导文件和说明，macOS 系统、恢复镜像与 NVIDIA 系统驱动需要另行准备。
5. 实测通过后再迁移到内置 EFI 分区。双系统应保留原有 Microsoft 和 BOOT 目录，单独设置指向 `\EFI\OC\OpenCore.efi` 的启动项。

本配置沿用第三方显卡方案的调试参数、放宽的 SIP 和 AMFI 设置。请在使用前检查 config.plist 中的安全设置。向他人分享修改版时请再次移除机器标识。

## 项目来源

- [StarsAC 天选 4 EFI](https://github.com/StarsAC/tx4-macOS-EFI) · [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)
- [1401](https://github.com/nullmoth/1401) · [NullMoth NVIDIA](https://github.com/nullmoth/nvidia-macos-driver)
- [AirportMtkWlan 2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8) · [SimpleHDA 1.0.3](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.3)

第三方组件归各自作者所有，使用与分发遵循对应项目的许可。
