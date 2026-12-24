# 📱 ACE Android

ACE Android 是运行在 Android 上的设备状态监控与互联工具，配合 ACE Desktop 使用：查看手机性能与电池状态，并与 ACE Desktop 互联（投屏、远程操作、剪贴板 / 文件互传）。本仓库只提供 ACE Android的官方安装包和自动更新文件，**不含源码**。

## 下载

**最新版本：ACE Android 4.2.3**（versionCode 160）

右侧 **Releases** → `📱 ACE Android 4.2.3` → 下载 `ACE-4.2.3.apk`

> ACE Desktop（Windows）安装包在另一个仓库：[ACE-Desktop](https://github.com/FlyForYou191/ACE-Desktop)。

## 使用条件

- 系统：Android 13 及以上（arm64 设备）
- 权限：悬浮窗权限（悬浮窗 / HUD）、通知权限、电池优化白名单（后台常驻），按程序内提示授予
- Root（可选）：CPU 调频、进程冻结 / 限制后台、内核接口扫描等功能需要 root 权限；未 root 也能正常使用监控、互联等主要功能
- 与 ACE Desktop 互联：ACE Android 和 ACE Desktop 连接同一 Wi-Fi，把 ACE Desktop「互联」页显示的 PIN 填入 ACE Android 即可
- 当前为测试版，功能与稳定性仍在持续完善

## 安装与使用

1. 下载 APK 点击安装；首次会提示「允许安装未知来源应用」，同意即可。
2. 覆盖安装会保留原有设置和数据。
3. 打开后可在底栏「监控 / 调控 / 互联 / 信息」各页使用；右上角齿轮进入设置，可点「检查更新」升级。

## 根目录这几个文件是什么

| 文件 | 说明 |
|---|---|
| `ACE-4.2.3.apk` | 最新 ACE Android 安装包（客户端更新也读这里） |
| `latest.json` | 客户端检查更新用的清单，**不用手动打开** |
| `latest.json.sig` | 清单签名，客户端校验用，**不用管** |
| `latest.signed.json` | 清单 + 签名的单文件版本，**不用管** |

## 声明

- **源码不开源**：本仓库仅提供官方编译好的安装包，不公开源代码。
- 程序仅用于本说明列出的正常功能，不含任何恶意行为，也不会用于任何违法用途。
- 使用即表示你已了解并同意仅为合法、正常的个人用途使用。

## 反馈

遇到问题或有功能建议，请在 **Issues** 反馈，附上设备型号、系统版本和复现步骤最好。
