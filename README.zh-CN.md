# GTA6VR by PureDark

[English](README.md) · **简体中文**

GTA6VR 让你用 OpenXR 头显体验《侠盗猎车手 VI》的单人模式。默认采用 **Enhanced AFW（Alternate Frame Warping）**，可呈现**几乎毫无瑕疵的立体 3D 画面**。

你可以从腰间拔出手枪，伸手到肩后取出长枪，或握住方向盘开车。也可以用游戏手柄游玩，转动头部瞄准。

**GTA6VR 计划近期开源。** 模组仍在开发中，目前的 Windows 版本适配 Xbox 版游戏 1.0.2.1。本仓库提供功能介绍、菜单截图和测试视频。

## 近战演示

[![一拳打飞路人、一拳掀飞汽车、单手把人举起](media/melee-highlights.webp)](media/melee-tests.mp4)

## 安装

**[从 Releases 下载最新版 GTA6VR 压缩包](https://github.com/PureDark/PD-GTA6VR/releases/latest)**

**GTA6VR 需要使用 Native 渲染。** 已停止支持 Legacy 渲染。

| 启动器 | 测试版本 | 推荐理由 |
| --- | --- | --- |
| **[CNF 2.0](https://git.gtahub.st/recklessfish/CNF-Larp/releases/tag/v2027.01.01.10.14)** | **v2027.01.01.10.14** | **首选**，实测帧率最高。请使用此版本。 |
| [Darner](https://git.gtahub.st/TrustNo1/Darner) | **v2026.12.30.01** | **次选**，测试次数最多，画质最稳定。 |
| [LMB](https://github.com/larp-more-better/larp-more-better) | **v0.9.1** | 第三选择。 |

### 使用 CNF 2.0

1. 首次使用时，运行 CNF 的 **`configure.cmd`**，选择游戏目录里的 `game_scarlett_master.exe`。
2. 把 GTA6VR 压缩包解压到 **CNF 根目录**，确保 `mods`、`Start-GTA6VR-Native.cmd` 和 `bin` 在同一层。
3. 运行 **`Start-GTA6VR-Native.cmd`** 启动游戏。
4. 如果 VR 未开启，按 **End**，打开 **VR → OpenXR**。进入 VR 后，同时按左手柄 **X + Y** 打开菜单，Valve Index 用左手柄 **A + B**。

启动脚本会自动检查 GitHub 更新。收到提示后按 **Y** 更新，或按 **Enter** 继续使用当前版本。

建议把头显刷新率设为 **72 Hz**，并将补帧前的基础帧率保持在 **30 FPS 以上**。

### 将存档转移到 CNF（可选）

1. 先用 CNF 进入一次游戏，然后正常退出。
2. 将 [**Transfer-Saves-to-CNF.cmd**](https://github.com/PureDark/PD-GTA6VR/releases/download/v0.2.84/Transfer-Saves-to-CNF.cmd) 下载到 **CNF 根目录**，与 `bin` 同级。
3. 双击脚本，粘贴原启动器的 **`saves`** 文件夹路径（例如 `D:\Darner\data\7952987A\saves`），按 **Enter**。核对导入内容后，输入 **Y** 并按 **Enter** 确认。

脚本会先备份 `%LOCALAPPDATA%\cnf\GameSave`，再更新对应存档位。若只想把个别剧情存档导入**空存档位**，可在游戏内按 **F11 → System → Import saves**。

## VR 玩法

使用双手柄配合 **VRIK**，或使用游戏手柄配合**头瞄模式**。

| 功能 | 操作 |
| --- | --- |
| 移动 | 行走、蹲下、侧身和攀爬。 |
| 双手互动 | 抓取、投掷、吃东西和喝饮料。 |
| 近战 | 出拳、扇耳光或推人。向前拨一下**右摇杆**踢腿，连拨两下飞踢。 |
| 驾驶 | 握住方向盘、车把，或用**左摇杆**转向。自动驾驶支持巡航和跟随 GPS 路线。 |
| 飞行 | 按右手柄 **B** 向左偏航，按 **A** 向右偏航。 |
| 腕部 HUD | 在任一手腕显示生命值、体力和专注值。 |
| 修改器 | 重玩剧情任务、生成载具、获取武器、传送或改变天气。 |

### 拔枪与收枪

第一人称步行时，右手伸到任意一侧的腰间或肩后，按**握把键**拔枪。

- 将**手枪**移回同侧腰间，再按一次**握把键**收枪。
- 将**长枪**放回同侧肩后即可收枪。

[![右腰取第一把手枪，左腰取第二把。左肩对应武器轮盘左格，右肩对应下格。](media/weapon-draw-zones.zh-CN.svg)](media/weapon-draw-zones.zh-CN.svg)

## 画面与性能

- **立体渲染**默认使用 Enhanced AFW，VR 下也可选择 Native Stereo。
- **剧院模式**可在悬浮大屏上体验立体 3D，随时切回沉浸式 VR。
- **头显**支持自定义单眼分辨率和晚期重投影。
- **超分辨率**支持 DLSS、FSR 3.1、FSR 4 和 XeSS。注视点可固定，也可跟随视线移动。
- **帧生成**支持 FSR、DLSS、XeSS、ANR 和 **PD Frame Synthesis（PDFS）**。
- **桌面 3D**支持左右分屏、上下分屏和 LeiaSR。

## 菜单与快捷键

| 默认快捷键 | Touch / Touch Plus | Valve Index | 键盘 |
| --- | --- | --- | --- |
| 视角回正（短按） | **左手 X + 按下右摇杆** | **左手 A + 按下右摇杆** | **Ctrl + Alt + Home** |
| 切换第一、第三人称（长按 0.7 秒） | **左手 X + 按下右摇杆** | **左手 A + 按下右摇杆** | — |
| 打开或关闭菜单 | **左手 X + Y** | **左手 A + B** | **End** |

可在 **VR → 手柄绑定** 中修改按键。

*菜单预览使用示例数据，点击图片可放大。*

[![GTA6VR 总览，显示 OpenXR、立体渲染和运行状态](media/menu/zh-CN/overview.png)](media/menu/zh-CN/overview.png)

| 头部与手部追踪 | 头显输出与分辨率 |
| --- | --- |
| [![OpenXR 追踪、VRIK 和头瞄模式](media/menu/zh-CN/tracking.png)](media/menu/zh-CN/tracking.png) | [![单眼分辨率与桌面镜像设置](media/menu/zh-CN/display.png)](media/menu/zh-CN/display.png) |

| Touch Plus · 步行 | Valve Index · 步行 |
| --- | --- |
| [![Quest 3 Touch Plus 步行按键](media/menu/zh-CN/touch.png)](media/menu/zh-CN/touch.png) | [![Valve Index 步行按键](media/menu/zh-CN/index.png)](media/menu/zh-CN/index.png) |

| 近战与投掷 | 修改器 · 剧情任务 |
| --- | --- |
| [![出拳速度、攻击距离、握力与投掷辅助](media/menu/zh-CN/melee.png)](media/menu/zh-CN/melee.png) | [![第一章任务列表，已选中序幕，可开始重玩](media/menu/zh-CN/missions.png)](media/menu/zh-CN/missions.png) |

| 修改器 · 常用 | 修改器 · 载具 |
| --- | --- |
| [![修改器常用功能与快捷开关](media/menu/zh-CN/trainer.png)](media/menu/zh-CN/trainer.png) | [![搜索、收藏和生成载具](media/menu/zh-CN/vehicles.png)](media/menu/zh-CN/vehicles.png) |

| 注视点超分辨率 | PD 帧合成 |
| --- | --- |
| [![超分辨率画质与眼动追踪区域](media/menu/zh-CN/upscaling.png)](media/menu/zh-CN/upscaling.png) | [![PDFS 帧生成与目标帧率](media/menu/zh-CN/pdfs.png)](media/menu/zh-CN/pdfs.png) |

## 致谢

- [GHST Trainer](https://github.com/ghstace/ghst-trainer)
- [Kerosene](https://github.com/ACDevkit/Kerosene)
- [VI-vr-port](https://git.gtahub.st/dariulone/VI-vr-port)
