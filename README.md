<p align="center">
  <img src="assets/icon.png" width="96" alt="白果TV">
</p>

<h1 align="center">白果TV</h1>

<p align="center">Android TV 短剧 / 漫剧播放器 · 公开发布通道</p>

<p align="center">
  <a href="https://github.com/zqs1qiwan/v1.2.25/releases/latest"><img src="https://img.shields.io/github/v/release/zqs1qiwan/v1.2.25?label=release&style=flat-square" alt="Latest release"></a>
  <a href="https://github.com/zqs1qiwan/v1.2.25/releases/latest"><img src="https://img.shields.io/badge/Android-4.4%20%7C%208.0%2B-3DDC84?style=flat-square" alt="Android 4.4 / 8.0+"></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square" alt="GPL-3.0">
</p>

---

本仓库只存放 **白果TV 的公开安装包与更新清单**，不包含源码。

白果TV 是 Android TV 端的短剧 / 漫剧播放器：单 APK 安装后联网使用，首次启动自动完成设备注册（失败可重试或扫码导入），无需部署 Node、Docker，也无需填写服务器地址。

> 仅供个人学习与技术研究，禁止商用及各类侵权行为。应用不提供、不托管任何影视内容，所有内容来自第三方接口，请在获取后 24 小时内删除。

---

## 下载

始终推荐固定别名——它指向**最新版本**，每次发布自动更新，不用换地址：

| 设备 | 系统要求 | 下载（追踪最新版） | 历史版本留档 |
|---|---|---|---|
| 主流电视 / 盒子 | Android 8.0+（API 26） | [baiguotv-latest-android8.apk](https://github.com/zqs1qiwan/v1.2.25/releases/latest/download/baiguotv-latest-android8.apk) | [Releases](https://github.com/zqs1qiwan/v1.2.25/releases/tag/v1.2.26) 里的 `baiguotv-1.2.26-android8.apk` |
| 老电视 / 老投影仪 | Android 4.4（API 19） | [baiguotv-latest-android4.apk](https://github.com/zqs1qiwan/v1.2.25/releases/latest/download/baiguotv-latest-android4.apk) | 同上，取 `baiguotv-1.2.26-android4.apk` |

> 固定别名走 `/releases/latest/download/`，会一直跟随最新 Release；历史版本用 `/releases/download/v1.2.26/` 精确指向某次发布，只在留档或回退时用。

- 全部版本列表：<https://github.com/zqs1qiwan/v1.2.25/releases>
- 更新清单：`update.json`（Android 8+） / `update-android4.json`（Android 4.4），也走 latest，随发布更新
- 校验：每个版本附带 `SHA256SUMS`，下载后可核对文件完整性。

> 两个版本是**独立更新通道**：包名不同（`com.baiguotv.tv` / `com.baiguotv.tv.android4`），可以同时安装，互不覆盖。装哪个版本，就只会收到那个版本的升级提示。

---

## 安装

### 方式一：U 盘安装（最常见）

1. 在电脑上下载对应版本的 APK，拷到 U 盘。
2. U 盘插到电视 / 盒子的 USB 口。
3. 用系统自带的「文件管理器」打开 APK。
4. 首次安装需允许「未知来源应用」；部分电视需要在「设置 → 安全 → 安装未知应用」里单独授权。
5. 安装完成后打开，等待首次设备注册。

### 方式二：ADB 安装

```bash
adb connect <电视IP>:5555
adb install -r baiguotv-latest-android8.apk
```

Android 4.4 版本把文件名换成 `baiguotv-latest-android4.apk`。

### 方式三：电视助手 / 无线传应用

用电视厂商自带的「无线传应用」「快传」「电视助手」把 APK 推到电视端安装。

> 部分电视系统对第三方安装器有限制，APK 能下载但装不上时，换用厂商自带的应用管理器，或换一个 U 盘重新拷贝。

---

## 首次使用

1. 打开应用，等待自动注册设备身份。播放、搜索、弹幕共用同一身份。
2. 注册失败时按提示重试，或使用「扫码导入」把手机上已注册的身份导入电视。
3. 首页依次为：继续观看、收藏更新、稍后看、红果热播精选。
4. 搜索框可以直接粘贴红果 App 的分享文案 / 链接，解析后直达剧集。
5. 播放设置里可以调整清晰度、解码、弹幕、连播、自动续播等选项。

---

## 更新

- 默认手动检查：「设置 → 版本与更新」。
- 也可以开启自动检查，有新版本时按提示下载安装。
- 更新不会清除收藏、观看进度与搜索历史；跨大版本升级前建议先备份。
- 两条通道各自读取自己的 `update.json`，不会把 Android 4 的包推给 Android 8，反之亦然。

应用内更新检查地址：

```text
https://github.com/zqs1qiwan/v1.2.25/releases/latest/download/update.json
https://github.com/zqs1qiwan/v1.2.25/releases/latest/download/update-android4.json
```

---

## 数据与日志

| 内容 | 位置 |
|---|---|
| 收藏、观看进度、搜索历史 | 应用私有目录（卸载会清除） |
| 闪退日志 | `Android/data/com.baiguotv.tv/files/crash.log` |
| 诊断日志 | `Android/data/com.baiguotv.tv/files/diag.log` |

Android 4.4 版本把包名换成 `com.baiguotv.tv.android4`。

> 重装 / 换盒子前先确认观看记录是否需要保留；直接卸载会清除本机数据。

---

## 常见问题

**Q：安装时提示「解析包错误」或「应用未安装」。**
A：先确认下载的是对应系统版本：Android 8+ 用 `android8`，Android 4.4 用 `android4`。文件下载不完整也会报这个错，重新下载并核对 `SHA256SUMS`。

**Q：装上了但打不开，或首次注册一直失败。**
A：检查电视网络是否正常；退出应用重试；仍失败时用扫码导入已注册的身份。部分网络环境需要代理才能访问接口。

**Q：为什么收不到更新提示？**
A：默认是手动检查，去「设置 → 版本与更新」点检查。自动检查开启后仍没有提示，确认安装的是哪个通道，以及系统时间是否正确。

**Q：两个版本能同时装吗？**
A：可以。包名不同，数据也各自独立。老盒子装 Android 4.4 版，新盒子装 Android 8+ 版。

**Q：应用崩溃了怎么反馈？**
A：附上 `crash.log` / `diag.log`、设备型号、Android 版本、操作步骤，提交到 [Issues](https://github.com/zqs1qiwan/v1.2.25/issues)。日志里不要包含账号、Cookie 等隐私信息。

---

## 版本记录

每个版本的变更说明见 [Releases](https://github.com/zqs1qiwan/v1.2.25/releases)。安装包内的「版本与更新」也会显示当前版本的更新说明。

---

## 来源与许可

- 基于 N3urda/hongguoTV 的 Kotlin 版本独立开发，GPL-3.0。
- 源码仓库为私有仓库，本仓库只发布构建产物。
- 应用不提供、不内置、不托管任何影视内容、播放源或账号接口；所有内容来自第三方接口，使用时请遵守当地法律法规。
