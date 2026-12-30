# 华硕天选 4 锐龙版 FA507XV 安装 macOS Tahoe 26

**Ryzen 9 7940H · RTX 4060 Laptop · 原装 MT7921 · Windows 双系统**

从 Windows 制作恢复 U 盘，安装 macOS，调试显卡、网络和声音，最后把 OpenCore 放到内置硬盘。本文对应 **v2026.12.26 / OpenCore 1.0.8 DEBUG**，使用 1401 3.4.1 时的界面和目录举例。

[下载 EFI 压缩包](https://github.com/111111-MAAKER/ASUS-FA507XV-macOS-EFI/releases/download/v2026.12.26/ASUS-FA507XV-macOS-EFI-v2026.12.26.zip) · [查看发布页](https://github.com/111111-MAAKER/ASUS-FA507XV-macOS-EFI/releases/tag/v2026.12.26) · [跳到故障排查](#trouble)

> [!IMPORTANT]
> 发布包只含引导文件和说明。恢复镜像、首次设置脚本和 NVIDIA 系统驱动由 1401 另行准备。**先填写自己的机器标识，再用 U 盘试启动。** 仓库首页是更新后的教程，旧压缩包内的 README 是简版。

| 现在做到哪一步 | 接下来读这里 |
| --- | --- |
| 第一次安装 | [准备工具](#prep) → [制作 U 盘](#usb) → [填写机器标识](#identity) |
| U 盘已做好 | [分区和 BIOS](#disk) → [安装和重启选项](#install) |
| 装完只有鼠标、设置界面卡住 | [首次开机](#firstboot) |
| 能进桌面 | [显卡、无线和声卡](#drivers) → [脱离 U 盘启动](#internal) |
| 改完 EFI 进不去 | [回退和排查](#trouble) |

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

### 哪些功能测过

本机完成过安装、进入桌面和 Apple 账户登录。安装时使用同机型 EFI 调整版，之后才加入原装网卡驱动、更新声卡及蓝牙。**发布版是装机后的配置快照，尚未用这一版从空盘完整重装。**

| 项目 | 实际进度 |
| --- | --- |
| 启动 | U 盘引导进过桌面。内置 OpenCore 文件及固件启动项已核对 |
| 图形 | 同机型方案走独显直连。RTX 4060 的 Metal 加速和外接屏需实测。未验证 780M 硬件加速 |
| 网络与声音 | 2.4.8 无线套件和 1.0.3 音频驱动已写入并校验。需复测蓝牙重连、扬声器和麦克风 |
| 连续互通 | 电话接力和 AirDrop 尚未确认。原生 iPhone 镜像要求 Apple 芯片或 T2，本机缺少相应硬件 |

<a id="prep"></a>
## 1. 在 Windows 里准备工具

- 准备一个可以清空的 U 盘，建议 16 GB 或更大。准备网线、电源和一个有线鼠标。安装时优先接机身网口，恢复环境需要联网下载系统。
- 按 Win + R 输入 `msinfo32`，核对系统型号和 BIOS 模式。目标是 FA507XV、UEFI 和 GPT 硬盘。再到设备管理器核实网卡型号。换过 AX210 的机器需要另一套无线驱动。
- 备份重要文件和现有 EFI 到另一块盘。启用设备加密或 BitLocker 的用户，先确保能在另一台设备上找到恢复密钥。修改启动设置可能触发恢复验证。
- 下载 [1401 Windows 版](https://github.com/nullmoth/1401/releases)、[ProperTree](https://github.com/corpnewt/ProperTree)、[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 和 [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)。后两个配置工具需要按各自说明准备 Python。OpenCore 压缩包用于取出 `Utilities/ocvalidate/ocvalidate.exe`。

> [!WARNING]
> 本版沿用第三方显卡方案放宽的 SIP 和 AMFI 设置，安全保护低于默认 macOS。使用前请查看 `config.plist` 中的 `boot-args` 和 `csr-active-config`。保留能单独启动 Windows 的入口。

<a id="usb"></a>
## 2. 用 1401 制作恢复 U 盘

1. 拔掉其他移动硬盘。解压 1401 的完整目录，运行 `1401.exe`。检查硬件，生成配置，选择 macOS 26 Tahoe，按提示创建安装 U 盘。不同版本按钮名称可能不同。
2. **写盘前按型号和容量核对 U 盘，制作工具会清空所选设备。** 本机用的是 HIKSEMI，Windows 当时分配了 H 盘。下文的 H、E、Z 和磁盘编号都只代表本机示例。
3. 制作完成后，把 U 盘原来的 `EFI` 文件夹复制到电脑上保存。再将 **U 盘上的** 原文件夹改名为 `EFI-1401-original`，把本仓库压缩包里的整个 `EFI` 文件夹复制到 U 盘根目录。保留 1401 生成的恢复镜像和工具。
4. 打开 U 盘检查下列目录。若出现 `EFI/EFI/OC`，把里面那一层 EFI 移到根目录。若缺少恢复镜像，回到 1401 完成下载和校验。

```text
U 盘根目录
├── EFI/
│   ├── BOOT/BOOTx64.efi
│   └── OC/
│       ├── OpenCore.efi
│       ├── config.plist
│       └── ACPI/、Drivers/、Kexts/、Resources/、Tools/
├── com.apple.recovery.boot/
│   ├── BaseSystem.dmg
│   └── BaseSystem.chunklist
└── NullMoth/
    ├── finish-setup.sh
    └── 1401 Mac 工具及驱动包（文件名随版本变化）
```

**这次遇到的坑**：最早的简化 EFI 能进磁盘工具，1401 自动生成的 EFI 则卡在启动文字。本机两个恢复镜像的 SHA-256 完全相同。换用 FA507XV 配置后继续安装成功。能看到磁盘工具，只能证明恢复环境启动成功。

<a id="identity"></a>
## 3. 填写自己的机器标识

用 ProperTree 打开 U 盘的 `EFI/OC/config.plist`，展开 `PlatformInfo → Generic`。机型保持 `MacBookPro16,2`，本版 USB 映射也按这个机型配置。

**已有能使用的同机型 EFI**，从自己的旧配置复制下表四项。**全新安装**，运行 GenSMBIOS 的 `GenSMBIOS.bat`，按菜单安装或更新 MacSerial，再选择生成 SMBIOS，输入 `MacBookPro16,2 1`。根据输出填写下表。

| ProperTree 字段 | 类型 | 填什么 |
| --- | --- | --- |
| SystemSerialNumber | String | 生成结果的 Serial |
| MLB | String | Board Serial |
| SystemUUID | String | SmUUID。也可用 PowerShell 的 `[guid]::NewGuid()` 生成一次并保存 |
| ROM | Data | 生成结果中的 Apple ROM，或本机内置有线网卡的固定 MAC 地址去掉分隔符，共 12 位十六进制、6 字节 |

保存后重新打开，确认两处 `CHANGE_ME` 和全零 UUID、ROM 都已替换。保留原有驱动启用状态和顺序，直接保存即可。随意执行 OC Snapshot 可能把本版刻意停用的驱动重新加入。

在 `ocvalidate.exe` 所在目录打开 PowerShell，按自己的 U 盘盘符运行：

```powershell
.\ocvalidate.exe "H:\EFI\OC\config.plist"
```

看到 `No issues found` 表示配置结构通过校验。它无法验证机器标识是否唯一，也无法确认实机能开机。将填好标识的版本单独备份，公开分享时用仓库中的占位值替换私人数据。

<a id="disk"></a>
## 4. 从 Windows 留出安装空间，设置独显直连

### 给 macOS 单独留一个目标分区

本机 Windows 在 WD 512 GB 盘，macOS 与 D、E 两个数据分区共用 TOPMORE 2 TB 盘。**抹掉 TOPMORE 整盘会同时丢失 D 和 E。**

1. 按 Win + R 输入 `diskmgmt.msc`，记录每块硬盘的型号、容量和分区顺序，拍照留存。
2. 在空间足够的数据卷上右键选择“压缩卷”。本机从 E 盘划出 200 GiB，对应输入 `204800` MB。已有足够未分配空间就跳过压缩。
3. 为方便新手在磁盘工具中认盘，建议在这段**新划出的未分配空间**上新建简单卷，用 exFAT 快速格式化，卷标设为 `MACOS_TEMP`。若已有专用空白目标卷，直接核对它的容量和名称。已有 macOS 数据的分区请先备份。
4. 记住 Windows 的 200 GiB 在 macOS 里约显示为 215 GB。稍后只抹掉刚才的临时卷。EFI、恢复分区、Microsoft 保留分区及原有数据卷都要保留。

本机曾出现 **32 GiB APFS + 168 GiB 未分配**。安装器能用的只有那 32 GiB。我们确认旧测试分区可清空后释放了它，得到连续的 200 GiB，再重新划分。其他电脑若两段空间不相邻，先停下核对布局。

### 设置启动方式

1. 在 Windows 的 Armoury Crate（奥创中心）选择独显直连 / Ultimate，按提示重启。这个步骤决定屏幕走哪块显卡。
2. 开机按 F2 进入 BIOS，按 1401 的本机提示检查 UEFI 和 Secure Boot。使用这套第三方 EFI 时关闭固件 Secure Boot，保留原有安全密钥。看不到 U 盘时再检查 Fast Boot。
3. 保存设置后先确认 Windows 能启动。插好恢复 U 盘和网线，重启连按 Esc，选择带 U 盘型号的 `UEFI: … Partition 1`。

<a id="install"></a>
## 5. 在 OpenCore 菜单里选对启动项

本版菜单倒计时 15 秒。第一次看到菜单，先按方向键选择。**独显直连负责显示线路，临时停用 NVIDIA 驱动只影响这次系统启动**，两个设置可以同时使用。

| 当前阶段 | 在 OpenCore 菜单选什么 |
| --- | --- |
| 首次安装 | 先选 `1401: Start once without NVIDIA driver`，按屏幕提示确认一次。回到菜单后继续选下一行 |
| 需要进入磁盘工具 | 选 U 盘恢复项，本机显示为 `1401`，也可能带有 `Recovery` 或 `(dmg)`。找不到可按空格展开 |
| 安装器自动重启，仍有 `macOS Installer` | 继续从 U 盘进入 OpenCore，再选内置盘的 `macOS Installer`，直到这一阶段结束 |
| 安装器条目消失，出现目标系统卷 | 选你命名的 `macOS` 或 `Macintosh HD`，进入首次设置 |
| 想回 Windows | 重启按 Esc，选原来能进 Windows 的 Windows Boot Manager |

`Start once` 是一次性工具，执行后返回菜单属于正常现象。旁边的 `Remove NVIDIA driver` 会请求移除驱动，正常安装时跳过它。

**恢复环境中的操作**

1. 打开“磁盘工具”，点击“显示 → 显示所有设备”。按物理盘型号、卷名、容量三项核对。选中缩进显示的 `MACOS_TEMP`，点击“抹掉”，名称填 `macOS`，格式选 APFS。
2. 如果只能看到整盘、界面要求重新选整盘的分区方案，或者找不到目标卷，取消操作回到 Windows 核对。不要用整盘抹掉来解决识别问题。
3. 退出磁盘工具，选择“重新安装 macOS Tahoe”，目标选刚创建的 `macOS`。保持联网、接通电源，安装期间保留 U 盘。遇到重启按上表继续。
4. 如果又回到“磁盘工具 / 重新安装”页面，大概率选回了 U 盘恢复项。重启选内部安装项或系统卷，保留已写入的数据。

<a id="firstboot"></a>
## 6. 首次进系统只有鼠标怎么办

本机曾在跑完启动文字后黑屏，只显示鼠标，等待 10～15 分钟也没有出现设置界面。1401 对 Tahoe 首次设置界面无法绘制的情况提供了恢复脚本。

**能看见设置界面时**，先走正常流程。建议先完成本地账户设置，Apple 账户、屏幕使用时间等可选步骤稍后再设。本机曾在“屏幕使用时间”点继续后卡住。能点“稍后设置”时先跳过，确认没有安装进度后再尝试正常重启并选择系统卷。

**仅当全新系统已经启动过、尚未创建本地用户，而且一直黑屏只有鼠标时**，先拔掉外接显示器，只保留内屏，等待两分钟按一次回车。仍无变化再按以下步骤处理。

1. 通过 U 盘回到恢复环境，打开顶部“实用工具 → 终端”。
2. 输入 `ls /Volumes` 看 U 盘实际卷名。本机是 `1401`。只输入下方代码块内的一行。若卷名不同，替换路径里的 `1401`。

```bash
/bin/bash "/Volumes/1401/NullMoth/finish-setup.sh"
```

3. 确认脚本选中刚安装的 Data 卷。如有多个安装且无法确认，按 Ctrl+C 停止。按提示设置小写英文短用户名、显示名和两次本地密码。密码输入时屏幕不会显示字符。
4. 出现 `done` 后重启选 `macOS`。如果出现 `already has an account` 或 `already finished`，请用已有账户登录。出现 `No such file` 先核对卷名和 1401 制作的 U 盘目录。
5. 此脚本会创建管理员、跳过设置并默认开启自动登录，保存的密码可被有磁盘读取权限的人还原。使用独立临时密码。进入桌面、显卡正常后，在“系统设置 → 用户与群组”关闭自动登录并更换密码。

<a id="drivers"></a>
## 7. 进入桌面后按顺序测试驱动

### RTX 4060 独显

打开 U 盘 `NullMoth` 目录。本机使用 `1401-Mac-3.4.1.zip`，解压后打开 1401 Mac 应用，按应用提示安装匹配的 NVIDIA 驱动并重启。若 U 盘里缺少应用，从 [NullMoth 3.4.1 发布页](https://github.com/nullmoth/nvidia-macos-driver/releases/tag/v3.4.1) 获取对应版本。使用 U 盘引导时，核对应用操作的是当前 U 盘的 EFI。

重启正常选系统卷。打开“系统信息 → 图形卡/显示器”，检查显卡名称、显存和 Metal 支持，再播放视频、拖动窗口、测试亮度及睡眠唤醒。若安装后黑屏，可先用一次性停用工具恢复显示。

### MT7921 无线网卡和蓝牙

发布包已启用下列三项。先测试联网和配对，避免叠加安装其他蓝牙补丁。

| 驱动 | 用途 |
| --- | --- |
| AirportMtkWlan.kext 2.4.8 | Tahoe 版 Wi-Fi，PCI ID `14C3:7961` |
| AirportMtkBtFw.kext 2.4.8 | 蓝牙固件，USB ID `13D3:3563` |
| AirportMtkBtPatcher.kext 2.4.8 | 蓝牙兼容补丁，排在 Lilu 后面 |

本机最初 Wi-Fi 和蓝牙都无法使用。原配置启用了隐藏网卡的 `SSDT-Disable_Network_GPP6.aml`，本版已停用它，并开启 `DisableIoMapper`。蓝牙走内部 USB，映射为 `XHC0 → HS05`、类型 255。Tahoe 参数为 `bt_pcie_srs=1 bt-transport-override=0`。

蓝牙曾再次消失，我们从 2.4.7 升到 2.4.8。先完整关机再开机，分别测试搜索、配对、播放和唤醒重连。若自己的蓝牙接在其他 USB 端口，需要按实际拓扑重做映射。不要照搬其他主板的 HS10 重置参数。

### ALC256 内置扬声器与麦克风

本机曾出现视频无声、说话录不到的情况。现用 SimpleHDA 1.0.3 内置 ALC，外置 AppleALC 条目已停用，布局为 `shdaid=33`。音频控制器路径为 `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)`。

1. 拔掉 USB 耳机接收器，断开蓝牙音频和外接显示器。在“系统设置 → 声音 → 输出”选内置扬声器，取消静音后播放视频。
2. 在“输入”选择内置麦克风，对着电脑说话，观察输入电平。再用“语音备忘录”录音回放。只有某个应用无声时，检查“隐私与安全性 → 麦克风”权限。
3. 分开测试耳机孔和外接屏音频。显示器的 HDMI/DP 声音走显卡音频通道，单改 ALC256 布局无法验证这条通道。

### 其余硬件

依次测试 RealtekRTL8111 有线网口、NVMeFix 存储、VoodooI2C 触摸板、VoodooPS2 键盘、BrightnessKeys 亮度键、SMCBatteryManager 电量显示。USBMap 用同机型映射，建议逐个测试 USB-A、USB-C、摄像头及睡眠唤醒。

<a id="internal"></a>
## 8. 固化 EFI，拔掉 U 盘也能启动

此时 macOS 已在内置 APFS 卷上，U 盘负责开机引导。固化只需要复制验证过的 OC 目录、设置固件启动项。**用当前已能启动的 U 盘版本，包含你填写的机器标识和装驱动后的改动。**

### 8.1 在 Windows 找到目标 EFI 分区

用管理员 PowerShell 运行下列只读命令，记录目标硬盘编号、型号及 EFI 系统分区编号。ESP 就是 EFI 系统分区，通常为几百 MB 的 FAT32 分区。

```powershell
Get-Disk | Format-Table Number,FriendlyName,PartitionStyle,Size
Get-Partition | Sort-Object DiskNumber,Offset | Format-Table DiskNumber,PartitionNumber,DriveLetter,Type,IsSystem,Size
bcdedit /enum firmware
```

本机 **TOPMORE 2 TB 的分区 1** 是 300 MiB 的 ESP，分区 5 才是 200 GiB 的 macOS。WD 512 GB 上也有一个同样大小的 ESP。只看容量会认错盘。若目标盘没有现成 ESP，先保留 U 盘启动，另行规划分区。

### 8.2 备份并复制

在管理员终端运行 `diskpart`，逐行输入下面的命令。把 N 换成目标硬盘编号，把 M 换成该盘的 EFI 分区编号。先看两次详情，确认型号和分区类型再分配空闲盘符 Z。

```text
list disk
select disk N
detail disk
list partition
select partition M
detail partition
assign letter=Z
exit
```

回到管理员 PowerShell。先查看目录，再备份。**下列命令假设 H 是已经验证过的启动 U 盘，Z 是刚挂载的内置 ESP。** 如果盘符不同，先替换。

```powershell
Get-ChildItem Z:\EFI -Force
Get-ChildItem H:\EFI\OC -Force
```

本机曾出现 DiskPart 已分配 Z，`Get-Partition -DriveLetter Z` 却查不到的情况。运行 `mountvol Z:\ /L`，再运行 `(Get-Partition -DiskNumber N -PartitionNumber M).AccessPaths`（替换 N 和 M）。核对两个结果中的卷 GUID 一致，无法确认时停止写入。

确认两个路径后运行下面整段。它会保留旧 OC，并用 SHA-256 检查复制结果。出现红色错误时先停下，继续用 U 盘启动。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $source = 'H:\EFI\OC'
    $target = 'Z:\EFI'
    $stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
    $backup = Join-Path $env:USERPROFILE "EFI-backup-$stamp"
    $stage = Join-Path $target "OC-new-$stamp"
    $previous = Join-Path $target "OC-old-$stamp"
    $active = Join-Path $target 'OC'
    if ($source.Substring(0,2) -eq $target.Substring(0,2) -or
        -not (Test-Path -LiteralPath $target -PathType Container)) {
        throw 'Check the internal EFI partition'
    }
    foreach ($path in @($backup, $stage, $previous)) {
        if (Test-Path -LiteralPath $path) { throw "Already exists: $path" }
    }
    if (-not (Test-Path "$source\OpenCore.efi") -or -not (Test-Path "$source\config.plist")) {
        throw 'Check the USB drive letter'
    }
    Copy-Item -LiteralPath $target -Destination $backup -Recurse -Force
    Copy-Item -LiteralPath $source -Destination $stage -Recurse -Force
    foreach ($file in Get-ChildItem -LiteralPath $source -Recurse -File -Force) {
        $copy = Join-Path $stage $file.FullName.Substring($source.Length + 1)
        if ((Get-FileHash -LiteralPath $file.FullName).Hash -ne (Get-FileHash -LiteralPath $copy).Hash) {
            throw "Copy failed: $copy"
        }
    }
    if (Test-Path $active) {
        Rename-Item -LiteralPath $active -NewName (Split-Path $previous -Leaf)
    }
    try {
        Rename-Item -LiteralPath $stage -NewName 'OC'
    } catch {
        if (Test-Path $previous) { Rename-Item -LiteralPath $previous -NewName 'OC' }
        throw
    }
    Write-Output "Backup saved to $backup"
}
```

这一步只更新 `Z:\EFI\OC`，保留内置盘原有的 `EFI\Microsoft` 和 `EFI\BOOT`。看到 `Backup saved to` 后记下备份位置。备份包含个人机器标识，请勿上传。

### 8.3 让 BIOS 找到 OpenCore

1. 再运行 `bcdedit /enum firmware`。找同时指向 `partition=Z:` 和 `\EFI\OC\OpenCore.efi` 的条目。本机已有一项叫 `New Boot Entry`，确认路径后将它改名为 `macOS (OpenCore)`，保留了原启动顺序。
2. 已有正确条目可直接使用原名。若要改名，管理员 PowerShell 输入 `bcdedit /set "{这里换成该项的实际GUID}" description "macOS (OpenCore)"`。只对核实过的 OpenCore 条目操作，切勿把 Windows Boot Manager 指到 OpenCore。
3. 完成后在管理员终端输入 `mountvol Z:\ /D` 移除临时盘符。若没有对应条目，重启按 F2，在 BIOS 的 Boot 页面寻找 Add New Boot Option，选择目标盘的 ESP，浏览到 `\EFI\OC\OpenCore.efi`，命名并保存。固件没有此选项时，可用支持编辑 UEFI 启动项的 DiskGenius 在 Windows 中添加同一路径。
4. 关机拔掉 U 盘，开机按 Esc，选 `macOS (OpenCore)`，再选 macOS。进桌面后重启一次，按 Esc 测试原 Windows Boot Manager。两边都成功后再决定是否调整默认启动顺序。保留救援 U 盘。

<a id="trouble"></a>
## 9. 故障排查与回退

| 现象 | 先做什么 |
| --- | --- |
| Esc 菜单没有 U 盘 | 直接插机身 USB 口，检查 FAT32 分区根目录下的 `EFI/BOOT/BOOTx64.efi` 和 BIOS 的 Fast Boot |
| 进 OpenCore 却找不到安装项 | 按空格，核对 `com.apple.recovery.boot` 的位置、两个文件名和大小 |
| 总回到恢复环境 | 找内置盘的 `macOS Installer` 或已安装的系统卷，见[重启选项](#install) |
| 首次开机黑屏只有鼠标 | 按[首次开机](#firstboot)处理。已有账户时跳过创建账户脚本 |
| 卡在 `OpenVariableRuntimeDxe.efi ... being loaded` | 本机尝试模拟 NVRAM 后出现过，恢复上一次能启动的完整 EFI。本版已撤回该驱动，保留 AMD 的 `DisableVariableWrite` 保护 |
| 拔掉 U 盘后只进 Windows | 按 Esc 手动选 OpenCore。找不到就插回 U 盘，重查目标 ESP 和启动项路径 |
| Wi-Fi 正常但蓝牙消失 | 完全关机再开机，检查内部 USB 映射和三项驱动是否同版，见[驱动排查](#drivers) |
| Mac 无法拨电话 | 核对两端 Apple 账户、FaceTime 电话号码和同一局域网。iPhone 的“设置 → App → 电话 → 在其他设备上通话”中允许这台 Mac，Mac 的 FaceTime 设置中开启来自 iPhone 的通话。[Apple 通话说明](https://support.apple.com/zh-cn/102405) |
| iPhone 镜像打不开 | 本机不具备苹果要求的 T2 或 Apple 芯片。只需投屏时可另测 AirPlay。[Apple 镜像要求](https://support.apple.com/zh-cn/120421) |

**如何回退**：先用救援 U 盘或原 Windows Boot Manager 进入系统。按第 8 节重新挂载同一个 ESP，把当前 `EFI\OC` 改为不重复的故障备份名，再把上一次能启动的 `OC-old-时间` 改回 `OC`。也可以从用户目录的 `EFI-backup-时间` 中取出 OC。确认 `EFI\OC\OpenCore.efi` 和 `EFI\OC\config.plist` 都存在，再卸载临时盘符重启。

**想反馈问题时**，写明机型、BIOS、系统版本、从 U 盘还是内置盘引导、最后选了什么、改过哪些驱动。卡在文字阶段请拍清最后一屏。能进桌面时，以下命令可分别检查系统版本、已加载的扩展、音频和图形设备。

```bash
sw_vers
kmutil showloaded | grep -Ei 'AirportMtk|SimpleHDA|AppleALC|Lilu|NVRM|NVAccel'
system_profiler SPAudioDataType SPDisplaysDataType
```

本版开启了 OpenCore 调试日志。引导分区根目录中的 `opencore-*.txt` 可帮助确认选中的启动卷和驱动注入结果。日志停在 `EXITBS:START` 时，仍需结合屏幕现象判断后续情况。发帖前遮住序列号、MLB、UUID、网卡地址和账户信息。

## 项目来源

- [StarsAC 天选 4 EFI](https://github.com/StarsAC/tx4-macOS-EFI) · [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)
- [1401](https://github.com/nullmoth/1401) · [NullMoth NVIDIA](https://github.com/nullmoth/nvidia-macos-driver)
- [AirportMtkWlan 2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8) · [SimpleHDA 1.0.3](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.3)

第三方组件归各自作者所有，使用与分发遵循对应项目的许可。
