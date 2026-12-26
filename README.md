# Horizon Android 启动器简体中文补丁

基于 [GoyDevv/Horizon-Android](https://github.com/GoyDevv/Horizon-Android) v1.0.1 的**非官方**汉化补丁，不包含游戏资源，也不代表 Mojang 或 Microsoft。

## 直接下载安装包

已经在 Releases 发布 arm64-v8a 中文版 APK（39.9 MB）：

https://github.com/18286731383/horizon-android-zh/releases/latest

## 怎样得到中文 APK

1. 在仓库 **Actions** 页打开左侧的 **Build Horizon Chinese APK**
2. 点击 **Run workflow**，分支保持 `main`，不填参数
3. 等构建完成，在该次运行的 **Artifacts** 下载 `horizon-zh-apk-arm64-v8a`
4. 解压后安装 `horizon-android-public.apk`

工作流会下载官方 v1.0.1 源码、打上补丁、从 Mojang 官方地址准备引擎所需文件，再编译 arm64-v8a 公共版 APK。产物包名是 `dev.horizon.android.dev`，可与英文版并存；应用显示名为“Horizon 中文”。

## 文件

- `0001-android-launcher-zh-full.patch`：汉化代码、951 条翻译、Noto Sans SC 子集字体（含二进制）
- `0001-android-launcher-zh.patch`：文字版补丁，不含字体二进制
- `translations/`：两份翻译原稿
- `.github/workflows/horizon-zh-apk.yml`：GitHub Actions 云端构建
- `LICENSE`：上游 MIT 许可；字体 OFL 许可在补丁里

## 验证范围

已在干净的 v1.0.1 源码上验证补丁可干净应用，翻译表和字体覆盖、工作流 YAML 语法也已检查。本补丁**尚未在本机编译**，首次云端构建是否通过以 Actions 日志为准；构建失败时欢迎把日志发到 issue。

## 许可

上游代码为 MIT；字体为 SIL OFL 1.1。Minecraft 是 Mojang Synergies AB 的商标，本项目与 Mojang、Microsoft 无关。
