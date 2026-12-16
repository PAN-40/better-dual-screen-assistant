# Better Dual Screen Assistant
# （Retroid Pocket Duo 简体中文分支）

本项目是 [stormpanda/better-dual-screen-assistant](https://github.com/stormpanda/better-dual-screen-assistant) 的个人分支，**仅针对 Retroid Pocket Duo**（Android 16，上屏 1920×1080，下屏 1280×960）适配和使用，用于替代内置的 `com.retroidpocket.dualscreen.assistant`。

> 未在 AYN Thor 上验证，其他机型请使用上游原版。

## 相对上游的改动

- 简体中文本地化，支持「跟随系统 / English / 简体中文」。
- 下屏底栏移除「编辑」按钮，改为长按「设置」打开上屏设置应用。
- 打开下屏最近任务时，助手浮层保持显示，不再自动隐藏。

## 构建与安装

需要 JDK 17 和 Android SDK 35。

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Windows 下使用 `gradlew.bat assembleDebug`。

## 上游与许可

功能说明、截图和详细文档请参考 [上游项目](https://github.com/stormpanda/better-dual-screen-assistant) 及其 [docs/](docs/) 目录。

本项目沿用上游的 Better Dual Screen Assistant Source-Available License v1.1，详见 [LICENSE](LICENSE)。严禁商业使用及分发修改后的源码或 APK。
