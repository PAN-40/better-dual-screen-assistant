<p align="center">
  <img src="docs/assets/showcase.png" alt="Better Dual Screen Assistant Showcase" />
</p>

# Better Dual Screen Assistant（简体中文分支）

[上游项目](https://github.com/stormpanda/better-dual-screen-assistant) 的个人分支，由 [panyicheng40](https://github.com/panyicheng40) 维护。

**Better Dual Screen Assistant**（`com.stormpanda.betterdualscreenassistant`）是一款用户可自行安装的增强版双屏助手，用于取代 **AYN Thor** 与 **Retroid Pocket Duo** 内置的系统 `DualScreenAssistant`（`com.odin.dualscreen.assistant` / `com.retroidpocket.dualscreen.assistant`）。它保留原厂助手的视觉与交互，同时提供可切换的界面风格、快捷开关面板、硬件监控、录屏截图、游戏 FPS 统计、上屏设置应用、主题注入以及带自动卸载恢复的特权辅助服务。

## 本分支相对上游的改动

- **简体中文本地化**：新增完整的 `values-zh-rCN/strings.xml`，应用内语言支持「跟随系统 / English / 简体中文」；移除韩语、俄语、繁体中文语言资源。
- **下屏浮层底部栏调整**：移除「编辑」按钮；**长按「设置」**即可打开上屏设置应用并保持下屏浮层显示；「任务」按钮仍可通过设置开关控制显示。
- **最近任务不隐藏浮层**：在下屏打开最近任务（Tasks）时，助手浮层保持可见，不再自动隐藏。
- **语言配置修复**：`AppLanguage` 枚举与 `locales_config.xml` 同步为 `en`、`zh-CN`，应用内语言切换和系统应用语言设置保持一致。

其余功能与上游保持一致。

## 支持的设备

| 设备 | 平台 / Android | 上屏 | 下屏 | 替换的内置应用 | 默认界面风格 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AYN Thor** | Snapdragon 8 Gen 2（`kalama`），Android 13（SDK 33） | `displayId = 0`，1920×1080 | `displayId = 4`，1240×1080，OLED 熄屏 | `com.odin.dualscreen.assistant` | AYN Smooth |
| **Retroid Pocket Duo** | `CQ7790S`（`sun`），Android 16（SDK 36） | `displayId = 0`，1920×1080 | `displayId = 2`，1280×960，`bl_power` 背光熄屏 | `com.retroidpocket.dualscreen.assistant` | Retroid Pixel |

- 两种界面风格（**AYN Smooth** / **Retroid Pixel**）在两类设备上均可任意切换；`DeviceProfile` 会自动适配显示 ID、熄屏方式、厂商按键映射、风扇与 `IOverviewProxy` / `ILauncherProxy` 等接口。
- 需要 Android 13 及以上（`minSdk 33`）。

## 主要功能

### 下屏助手浮层

- **模式页**：双屏 / 仅上屏 / 仅下屏切换，互换上下屏任务，双屏联动或分屏的亮度与音量滑杆（AYN Thor 另含摇杆 LED 亮度）。
- **设置页**：
  - 帧率面板：60Hz / 120Hz 切换与精准游戏 FPS 计数器。
  - 可自定义排序的快捷开关网格（支持触摸与 `L1` / `R1` 翻页）：
    - 厂商开关：按键焦点锁定、性能模式、风扇（关 / 静音 / 智能 / 运动 / 自定义）、清理内存、手柄样式、充电分离、振动、LED 灯、强制横屏、主题模式等。
    - 系统开关：Wi-Fi、蓝牙、勿扰、飞行模式、投屏。
    - 工具：触控锁定、截图（上屏 / 下屏 / 双屏拼接）、录屏（含内录与麦克风混音）、扳机模式、80% 充电上限、鼠标模式、按键映射、常亮、Home 锁定、清理全部任务、ClusterTune 等。
    - 第三方插件开关（零 SDK 插件 API）。
  - 实时硬件监控：SoC 温度（°C / °F）、风扇转速、CPU / GPU 频率、电池功耗、内存占用。
- **底栏**：模式、可选的任务按钮、设置；状态栏显示时间、蓝牙、网速、Wi-Fi 与电量。
- 通过特权窗口类型 `2021` 显示，不会被系统敏感界面（文件、设置、权限弹窗等）隐藏。

### 上屏设置应用（MainActivity）

- 手柄优先的双栏布局：方向键 / 左摇杆移动，`L1` / `R1` 切换分类，`L2` 微调滑杆，改动实时预览到下屏。
- 快捷开关的可视化排序（触摸或手柄抓取移动）与分类管理。
- 外观：AYN Smooth / Retroid Pixel、Retroid 可读性增强、内置与自定义配色、HSV 取色器、Megingiard 配色同步。
- Android 13–16 Monet 系统主题注入（`FabricatedOverlay`）。
- 插件管理、广播意图（Broadcast Intents）、更新检查、关于与许可信息。

### 特权服务与恢复机制

- 启动时通过 `PServerBinder`（AYN Thor）或 `PrivilegedHelperMain`（`UID 0` daemon）完成特权操作。
- 不修改磁盘上的内置 `DualScreenAssistant` 状态：瞬时冻结其进程，卸载或关闭「取代原厂助手」时自动恢复双屏、亮度、触控与系统主题，并重新启动原厂服务。
- 支持 Direct Boot；在应用被清理或强制停止后由守护进程自动拉起前台服务。

### 语言与自动化

- 应用内语言：跟随系统、English、简体中文。
- 支持广播意图自动化与第三方插件 API，详见文档。

## 文档

上游的详细技术文档位于 [`docs/`](docs/)：

| 文档 | 内容 |
| :--- | :--- |
| [安全与隐私](docs/SECURITY.md) | 与原厂助手的安全对比、特权实现说明 |
| [功能规格](docs/FUNCTIONAL_SPECIFICATION.md) | 按键状态机、浮层界面、快捷开关与设置应用说明 |
| [技术架构](docs/TECHNICAL_ARCHITECTURE.md) | 特权执行链路、窗口管理不变量与双设备差异 |
| [系统集成参考](docs/SYSTEM_INTEGRATION_REFERENCE.md) | Settings 键、SharedPreferences、系统属性与厂商 Binder 服务 |
| [AYN Thor 硬件参考](docs/devices/AYN_THOR.md) / [Retroid Pocket Duo 硬件参考](docs/devices/RETROID_POCKET_DUO.md) | 机型硬件与固件细节 |
| [界面与主题](docs/UI_AND_THEMING.md) | 720dp 视口、自定义控件与主题系统 |
| [插件 API](docs/PLUGIN_API.md) | 第三方插件开发说明 |
| [广播意图](docs/BROADCAST_INTENTS.md) | 自动化广播接口 |
| [构建与发布](docs/BUILD_AND_RELEASE.md) | 签名、脚本与发布流程 |

> 文档内容主要来自上游项目，个别界面细节（如底栏按钮、语言列表）以本分支代码为准。

## 构建与安装

环境要求：JDK 17、Android SDK Platform 35（AGP 8.13.2、Kotlin 2.2.21）。

```bash
# Linux / macOS
./gradlew assembleDebug

# Windows
gradlew.bat assembleDebug
```

产物位于 `app/build/outputs/apk/debug/app-debug.apk`，安装到设备：

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

- 签名可在 `local.properties` 中通过 `bdsa.keystore.file`、`bdsa.keystore.password`、`bdsa.keystore.alias`、`bdsa.keystore.key.password` 配置；未配置时使用调试签名。
- `scripts/debug.sh` 与 `scripts/release.sh` 需在 macOS 下使用（zsh）；Windows 下建议直接运行 Gradle 任务。
- 安装后需在应用内开启「取代原厂助手」并授予所需权限。

## 许可与致谢

本项目沿用上游的 **Better Dual Screen Assistant Source-Available License v1.1**：允许查看源码、编译并在自有设备上进行个人非商业使用；禁止商业利用、重新分发修改后的源码或 APK。详见 [LICENSE](LICENSE)，第三方字体与组件声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

感谢上游作者 [stormpanda](https://github.com/stormpanda) 及所有贡献者。
