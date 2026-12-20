<p align="center"><img src="https://raw.githubusercontent.com/EggFine/HyperGO/main/docs/images/banner-light.webp" alt="HyperGO：HyperOS 4 系统增强与定制" width="100%"></p>

**HyperGO** 是专为 HyperOS 4 原生适配的 LSPosed 系统增强与定制模块，设置界面提供 Miuix（澎湃风格）与原生 Material 3 两套风格。

源码、问题反馈与完整说明：[github.com/EggFine/HyperGO](https://github.com/EggFine/HyperGO)

> HyperGO 是第三方开源项目，与小米公司无关。HyperOS、MIUI 是小米公司的商标。

## 实机效果

<p align="center"><img src="https://raw.githubusercontent.com/EggFine/HyperGO/main/docs/images/showcase-light.webp" alt="实机截图：双排信号图标设置页、桌面、超级岛" width="100%"></p>

## 功能

| 分类 | 包含 |
| :-- | :-- |
| **状态栏** | 时钟与字体、移动网络与 5G、双排信号图标、WLAN 图标、电池与电量、实时网速、图标显隐与排序、左移与组合图标、超级岛与状态栏手势 |
| **系统界面** | 通知与控制中心、手势与最近任务、妙享背屏与负一屏 |
| **互联与 AI** | 澎湃 AI 与传送门、蓝牙与音频增强、CarWith 车载互联、HyperConnect 跨端互通 |
| **系统应用** | 应用包管理组件、小米应用商店、系统更新、下载管理、小米浏览器、主题壁纸、短信与通讯录、通话与 VoIP 录音、基带与双卡网络、手机管家 |
| **系统框架** | 核心破解与安装、显示与安全限制、后台与温控优化、系统设置增强、文件与存储限制、分享与全局搜索、云控反诈与遥测 |

另有熔断保护（Hook 出错达到阈值时自动停用该功能）、DexKit 抗混淆定位、为 Rust 与 Flutter 构建的系统桌面提供原生层 Hook，以及配置导出与恢复。

## 运行要求

| 项目 | 要求 |
| :-- | :-- |
| 系统 | HyperOS 4（其他版本可能部分功能无效或出现异常） |
| Android | 15 及以上 |
| 架构 | 仅 arm64-v8a |
| 框架 | 支持现代 libxposed API（API 101 及以上）的 LSPosed |

## 使用

1. 安装后在 LSPosed 管理器中启用 HyperGO。
2. 勾选需要的作用域（系统框架、系统界面等），也可以在模块内发起作用域申请。
3. 在模块中开启功能后，重启对应的系统组件或重启手机。

首次使用建议一次只开启少量功能，确认稳定后再逐步增加。名称带 Canary 的版本是预览版，更新较快，稳定性不作保证。

## 许可证与免责声明

HyperGO 以 GPL-3.0-or-later 开源，其中关于页动态背景代码移植自 HyperCeiler，按 AGPL-3.0 授权，详见源码仓库。

HyperGO 会修改系统组件的行为，可能导致系统界面崩溃、功能异常甚至无法开机。部分功能会降低设备安全性，请自行评估后再开启。本软件不提供任何担保。
