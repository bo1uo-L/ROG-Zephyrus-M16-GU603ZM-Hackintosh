# ASUS ROG Zephyrus M16 GU603ZM Hackintosh EFI

华硕 ROG 幻 16 2022（GU603ZM）黑苹果 OpenCore EFI，macOS Tahoe 26.7.5 实测可用。
独显直连形态：RTX 3060 经 NullMoth 驱动直接输出内屏，165Hz。

> ⚠️ **使用前必读**：本仓库的 `config.plist` 中 SMBIOS 序列号、MLB、ROM、UUID 已脱敏为占位符。
> 使用前必须用 GenSMBIOS 等工具为 MacBookPro16,1 生成你自己的三码并填入，否则 iMessage/FaceTime 无法使用，且占位符可能导致系统异常。
> 黑苹果有风险，操作前完整备份，备好可启动的恢复 U 盘。本仓库按现状提供，不提供任何担保。

## 硬件配置

| 部件 | 型号 |
|---|---|
| 机器 | ASUS ROG Zephyrus M16 2022 (GU603ZM) |
| CPU | Intel Core i7-12700H（14 核） |
| 核显 | Intel Iris Xe（本 EFI 为独显直连形态，核显不参与合成） |
| 独显 | NVIDIA GeForce RTX 3060 Laptop 6GB（NullMoth 驱动） |
| 内存 | 24GB |
| 内屏 | 2560×1600 @ 165Hz（AUO B160QAN02.1） |
| 系统 | macOS Tahoe 26.7.5（x86_64） |
| SMBIOS | MacBookPro16,1 |

## 工作状态

### ✅ 正常工作
- RTX 3060 独显直连内屏，2048×1280 缩放 @ 165Hz，Metal 4
- Wi-Fi、蓝牙、隔空投送（AWDL）
- 声音、摄像头/麦克风权限弹窗（TCC 正常）
- iPhone 镜像（自制 MirrorPhone，见 [mirrorphone-macos](https://github.com/bo1uo-L/mirrorphone-macos)）
- HDMI 外接显示器（独显直出）
- Apple Music / FairPlay DRM 播放（独显直连形态）
- 触控板、键盘背光

### ⚠️ 未验证 / 已知问题
- 睡眠唤醒：独显形态下未重新验证，不建议依赖睡眠
- 硬件解码（H.264/HEVC）：未系统验证
- Fn 亮度键：未验证
- 开机苹果加载界面可能短暂花屏

## 性能优化说明

独显直连下 WindowServer 合成开销偏高（NullMoth 翻译层每帧固定成本）。
在 `/Library/GPUBundles/nvmtl/nvrm610.conf` 用户区块开启三个池化开关后，
同一动态负载下 WindowServer 每帧成本从 9.83ms 降到 5.26ms，flips/s 从 90 提升到 114：

```ini
NVMTL_IMAGE_POOL=1
NVMTL_PRIVATE_POOL=1
NVMTL_HOST_PAGES_SHARE=1
```

改完注销重新登录生效。注意：这三个开关不在 EFI 内，是系统侧配置，装完系统后手动添加。

另外两个经验：
- boot-args 里**不要**加 `amfi_get_out_of_my_way=0x1`、`amfi=0x80`、`ipc_control_port_options=0`：
  这三项全局 AMFI 旁路会导致 TCC 把第三方 App 误判为平台二进制，摄像头/麦克风权限弹窗被直接拒绝。
  NullMoth 的 NMTrust 白名单已足够让驱动加载，不需要全局放松。
- WindowServer 占用随运行时间累积，几天注销一次可恢复。

## 安装步骤（简版）

1. BIOS：关闭 Secure Boot，独显模式设为独显直连（Ultimate / dGPU only；Windows 下用 G-Helper 或 Armoury Crate 切换）
2. 下载本仓库 EFI，填入你自己生成的 SMBIOS 三码
3. 把 EFI 放入 U 盘 ESP，先用 U 盘引导验证能进系统
4. 验证无误后再写入内置硬盘 ESP
5. 进系统后安装 NullMoth 驱动（见下方致谢链接），按上文添加三个池化开关
6. 备份你的 EFI，保留恢复 U 盘

## 配套推荐：原生启动台 Launchpad Revived

> **项目地址：[github.com/nfzerox/launchbad-revived](https://github.com/nfzerox/launchbad-revived)**（作者 nfzerox，Release 直接下载）

macOS Tahoe 砍掉了经典启动台。推荐搭配 **[Launchpad Revived](https://github.com/nfzerox/launchbad-revived)**：
作者把系统 Dock 里的启动台代码静态反编译后重新编译成独立 App，动画、文件夹、拖拽、搜索、
四指捏合、F4、触发角都是原版手感；不用关 SIP、不改系统 Dock，本机 Intel 黑苹果实测可用。

![Launchpad Revived 实测](assets/launchpad.png)

## 致谢与上游

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) 及 Acidanthera 全家桶（Lilu、WhateverGreen、AppleALC 等）
- [NullMoth NVIDIA macOS Driver](https://github.com/nullmoth/nvidia-macos-driver)：RTX 3060 能在 macOS 上工作的关键
- [WhateverXe](https://github.com/b00t0x/WhateverXe)：双卡核显实验阶段使用（本 EFI 为独显形态）
- 仓库内打包的 kext 归各自作者所有，许可证见各项目主页

## 免责声明

本仓库为个人实测记录分享，与 Apple、ASUS、NVIDIA 无关。macOS 是 Apple Inc. 的商标。
使用本 EFI 造成的任何问题由使用者自行承担。
