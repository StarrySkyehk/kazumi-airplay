<div align="center">

<img src="docs/assets/logo.png" alt="Kazumi AR Glasses Logo" width="96" height="96" />

# Kazumi AR Glasses (iOS)

**AR 眼镜 16:9 真满屏播放 · 原生弹幕同步 · 离线 Anime4K Metal 超分**

*True 16:9 External Display (`UISceneAccessory`), Native Danmaku & Offline Anime4K Metal Upscaling for iPhone + AR Glasses*

[![Latest Release](https://img.shields.io/github/v/release/StarrySkyehk/kazumi-airplay?label=Release&color=22c55e&style=flat-square)](https://github.com/StarrySkyehk/kazumi-airplay/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/StarrySkyehk/kazumi-airplay/total?label=Downloads&color=38bdf8&style=flat-square)](https://github.com/StarrySkyehk/kazumi-airplay/releases)
[![iOS CI](https://img.shields.io/github/actions/workflow/status/StarrySkyehk/kazumi-airplay/build-ipa.yml?label=iOS%20IPA%20CI&style=flat-square)](https://github.com/StarrySkyehk/kazumi-airplay/actions/workflows/build-ipa.yml)
[![Platform](https://img.shields.io/badge/iOS-15%2B%20(AR%2027%2B)-0ea5e9?style=flat-square)](#安装方式--installation)
[![License](https://img.shields.io/github/license/StarrySkyehk/kazumi-airplay?color=a855f7&style=flat-square)](LICENSE)

[🌐 官网 / Website](https://starryskyehk.github.io/kazumi-airplay/) ·
[⬇️ 下载 IPA (v26 / 2.4.7)](https://github.com/StarrySkyehk/kazumi-airplay/releases/latest) ·
[📦 添加 SideStore 源](sidestore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json) ·
[📦 添加 AltStore 源](altstore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json) ·
[💬 Discussions](https://github.com/StarrySkyehk/kazumi-airplay/discussions) ·
[📱 提交眼镜实测](https://github.com/StarrySkyehk/kazumi-airplay/issues/new?template=device_compatibility.yml)

</div>

---

![Kazumi AR Glasses 16:9 External Display & Phone Remote Showcase](docs/assets/preview-showcase.png)

基于开源番剧播放器 [Predidit/Kazumi](https://github.com/Predidit/Kazumi)（当前已同步至上游 **`2.4.7`** / commit `889555ad`），为连接 USB-C AR 眼镜（**XREAL / Rokid / RayNeo / Viture** 等 16:9 外接显示设备）的 iPhone 用户提供**无黑边 16:9 独占全屏播放**、**原生弹幕渲染**与**离线 Anime4K Metal GPU 超分**。

---

## 适用场景与痛点对照 / Use Cases & Pain Points

| 用户常见检索痛点 / Search Pain Point | 默认系统行为 / Default iOS Behavior | Kazumi AR 解决方案 / Our Solution |
| --- | --- | --- |
| **iPhone 连 AR 眼镜有大黑边（XREAL / Rokid / RayNeo / Viture 全屏问题）** | iPhone 屏幕约为 `19.5:9` / `21:9`，系统屏幕镜像到 `16:9` 眼镜会四边留黑边，**画面利用率仅约 67%** | 基于 iOS 27 `UISceneAccessory.externalNonInteractive` 注册独占外接屏窗口，**点对点 100% 满屏输出** |
| **用传统 AirPlay / 外接播放后弹幕消失** | 系统原生外部播放接管视频层，无法叠加上层弹幕 | 眼镜窗口采用 `AVPlayerLayer` + `CADisplayLink` + CoreGraphics 双遍描边，**完整保留并同步弹幕** |
| **摘下眼镜或意外断线重插后进度归零** | 常见投屏方案断联会销毁会话，重插从头播放 | 断联自动暂停并保留上下文，**重插自动重附着当前进度**并同步写入观看历史 |
| **连接外接屏时手机端耗电发热、操作不便** | 手机屏幕与眼镜同步亮屏解码，缺乏盲操控制 | 投屏期间自动释放手机端 `mpv`（单路拉流），手机变为**纯黑手势遥控页** |
| **低分辨率番剧在眼镜大屏上显糊** | 系统缩放仅做双线性插值，边缘发虚 | 内置 **Anime4K Metal**（GLSL → Metal 动态转译）离线超分，完成后可**自动替换**已下载视频 |

---

## 核心特性 / Key Features

- **上游同步（v26 / Kazumi `2.4.7`）**：完整保留上游 `2.4.7` 全部更新（Flutter `>=3.50.1`、重设计的选集与评论面板、Bangumi 同步修复、部分规则源下载修复、M3E 动画优化等），通过 `overlay/` 无侵入叠加。
- **常驻外接屏待机页**：启动时预注册外接屏场景，无需卡“插入瞬间”点击按钮；插入眼镜自动显示待机页，在播放器顶栏点击 **AirPlay 图标（`AR 眼镜播放`）** 即可全屏起播。
- **原生弹幕全配置 + 时间校准**：支持显示区域、字号、透明度、行距、滚动时长、描边开关与宽度、字重及屏蔽规则；同步应用 **弹幕时间校准偏移**，并随倍速实时同步。
- **黑屏手势遥控页**：
  - 状态区**双击**暂停/播放、**左右滑动**调节进度（`0.4s/px` 预览）、**长按**临时 `2×` 快进（松手恢复）；
  - 独立倍速档位 `0.5× / 0.75× / 1.0× / 1.25× / 1.5× / 2.0×`；
  - 右上角**跳过 N 秒**按钮（默认 `85s`，长按可改并与手机端共用设置）。
- **在线与离线全格式兼容**：支持带 `Referer` 的在线视频流、本地 MP4 以及通过自定义 `AVAssetResourceLoader` 提供服务的本地 HLS（`playlist.m3u8` + `seg_*.ts`）。
- **离线视频一键超分（Anime4K Metal）**：位于 `设置 → 播放设置 → 超分辨率 → 离线视频一键超分`，支持 Kazumi 已下载视频 / 文件 App / 相册三种来源，支持自动替换原视频（`video.mp4`，原文件备份为 `video_backup.mp4`）。

---

## 安装方式 / Installation

本仓库仅提供**未签名 IPA**，未越狱设备使用免费个人 Apple ID 即可通过以下任意方式自签安装（7 天自动或手动续签）：

### 方式一：SideStore / AltStore 软件源订阅（推荐）

点击直接添加，或在客户端手动添加下方源地址，即可随时获取最新版本与更新提醒：

- 一键添加：**[添加到 SideStore](sidestore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json)** ｜ **[添加到 AltStore](altstore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json)**
- 源 JSON 地址：`https://starryskyehk.github.io/kazumi-airplay/altstore-source.json`

### 方式二：iloader / Sideloadly 直接下载安装

1. 前往 [GitHub Releases 最新版本](https://github.com/StarrySkyehk/kazumi-airplay/releases/latest) 下载 `Kazumi_ARGlasses_v26_iOS_2.4.7_unsigned.ipa`（页面附有 `SHA256` 校验值）。
2. 使用 **iloader**（Windows / macOS）或 **Sideloadly** 登录自己的 Apple ID 签名安装。
3. 在 iPhone `设置 → 通用 → VPN 与设备管理` 中信任开发者证书即可运行（Bundle ID：`com.example.kazumi`）。

### 方式三：自行通过 GitHub Actions 云端构建

1. Fork 本仓库后，在仓库 `Settings → Secrets and variables → Actions` 配置弹幕凭据：`DANDANAPI_APPID`、`DANDANAPI_KEY`、`KAZUMI_APPID`、`KAZUMI_KEY`（未配置时不影响视频播放，但弹幕接口会返回 401/403）。
2. 打开 **Actions** → `ios-ipa` → **Run workflow**，Runner **必须选择 `xcode-27`**（使用了 iOS 27 SDK 的 `UISceneAccessory`，选择 `macos-26` 会编译报错）。
3. 等待构建完成后下载 artifact `ios_outputs_<label>` 解压得到未签名 `.ipa`。

---

## 快速上手 / Quick Start

1. 用 USB-C 数据线将 AR 眼镜连接到 iPhone（**AR 独占满屏需要 iOS 27 及以上**；iOS 15–26 可正常使用常规播放与离线 Anime4K）。
2. 打开 Kazumi，约 2 秒后眼镜端会自动切出待机状态页（不再显示手机镜像）。
3. 进入任意番剧播放页，点击播放器顶部工具栏的 **AirPlay 图标**。
4. 眼镜端立即进入 16:9 满屏播放 + 原生弹幕；手机端变为黑色遥控页，可调节进度、倍速与弹幕开关。
5. 点击 **结束投屏** 或返回：同步当前位置并自动恢复手机端播放；拔掉眼镜即恢复默认镜像。

---

## 常见问题 / FAQ

<details>
<summary>1. 为什么要求 iOS 27 及以上才能启用 AR 眼镜 16:9 满屏？</summary>

Apple 从 iOS 27 起提供了 `UISceneAccessory.externalNonInteractive` 公开 API，允许非镜像形态的独立外接屏场景。在 iOS 26 及更早版本中本应用仍可正常安装与播放，但点击 AirPlay 按钮会提示系统版本不支持 AR 外接屏，仅离线 Anime4K 超分与常规功能可用。
</details>

<details>
<summary>2. 实时投屏时打开手机端「超分辨率」用的是 Anime4K 吗？</summary>

不是。实时投屏由系统 `AVPlayer` 硬件解码，开启超分时会走轻量级的 `AVVideoComposition`（Lanczos 放大 + Core Image 锐化）管线，若部分 HLS 源不支持则自动回退普通投屏。完整的 **Anime4K 着色器超分** 请使用 `设置 → 播放设置 → 超分辨率 → 离线视频一键超分`。
</details>

<details>
<summary>3. 哪些 AR 眼镜经过适配或可用？</summary>

理论上所有通过 USB-C DisplayPort Alt Mode 输出的 16:9 AR 眼镜与便携屏均可使用，包括 **XREAL（Air / Air 2 / One 系列）**、**Rokid Max**、**RayNeo（Air 2s / 3s）**、**Viture Pro XR** 等。欢迎通过 [AR 眼镜真机实测模板](https://github.com/StarrySkyehk/kazumi-airplay/issues/new?template=device_compatibility.yml) 提交你的设备实测报告！
</details>

<details>
<summary>4. 仓库目录结构说明</summary>

```text
.github/workflows/build-ipa.yml   # GitHub Actions 云端编译未签名 IPA（需 xcode-27）
docs/                             # GitHub Pages 官网、预览图与 AltStore/SideStore 源
overlay/                          # 叠加到上游 Predidit/Kazumi 指定提交（889555ad / 2.4.7）的改动文件
scripts/sync-overlay.sh           # 从本地 Kazumi 工作树同步补丁到 overlay/
```
</details>

---

## English Overview

**Kazumi AR Glasses (iOS)** is an open-source enhancement patch & automated iOS IPA build on top of [Predidit/Kazumi](https://github.com/Predidit/Kazumi) (`2.4.7`), built specifically for watching anime on **USB-C AR glasses (XREAL, Rokid, RayNeo, Viture)** from an iPhone.

- **Why**: Standard iOS screen mirroring shrinks a ~19.5:9 iPhone display onto a 16:9 AR visor, wasting ~33% of the screen area in black borders. Using **iOS 27 `UISceneAccessory`**, Kazumi AR claims a dedicated 16:9 external window (`AVPlayerLayer` + `CADisplayLink` native danmaku) for **100% edge-to-edge playback** while turning your iPhone into an OLED-black gesture remote (`0.5×–2.0×`, swipe seek, double-tap pause, re-plug session recovery).
- **Offline Anime4K Metal**: Includes an on-device GLSL-to-Metal `Anime4K` offline transcoder (`Settings → Super Resolution → Offline Video Upscaling`) that can automatically replace downloaded Kazumi episodes while keeping backups.
- **Install (Free Apple ID)**: Subscribe via [SideStore](sidestore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json) / [AltStore](altstore://source?url=https://starryskyehk.github.io/kazumi-airplay/altstore-source.json) (`https://starryskyehk.github.io/kazumi-airplay/altstore-source.json`), or grab the unsigned IPA from [Releases](https://github.com/StarrySkyehk/kazumi-airplay/releases/latest) for `iloader` / `Sideloadly`.

---

## 开源协议 / License

上游 [Predidit/Kazumi](https://github.com/Predidit/Kazumi) 采用 **GNU GPL-3.0** 协议，本衍生项目及补丁同样遵循 [GPL-3.0](LICENSE) 开源。
