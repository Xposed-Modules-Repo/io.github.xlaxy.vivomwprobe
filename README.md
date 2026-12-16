# Vivo 多窗口

面向 vivo X Fold5（PD2436，Android 17）的轻量 LSPosed 原生多窗口模块。

- 应用名称：`Vivo 多窗口`
- 包名：`io.github.xlaxy.vivomwprobe`
- 版本：`1.0.0` / versionCode `16`
- LSPosed API：modern libxposed **API 102**（LSPosed 2.2.2 已验证）

## 用途

- 启用系统原生四窗口工作台与多分屏并行能力；
- 原生 Android 控制面板：MIUIX 风格状态卡、放大的四分屏开关、一键重启作用域；
- 单个 `maxWindowNum -> "4"` 特性 Hook，不改只读分区；
- 无网络权限、无后台服务、无 WebView、无动态库。

## 必须勾选的作用域

请在 LSPosed 中只勾选：

- `com.android.systemui`
- `com.vivo.smartmultiwindow`
- `system`

## 安装与生效

- 安装 APK，在 LSPosed 中启用模块并勾选以上三项；
- 首次启用 `system` 作用域或更新 system_server 侧 Hook 后，需执行一次软重启或重启设备；
- 应用内「一键重启作用域」只重启 SystemUI 与 smartmultiwindow，不会重启 system_server，也不会重启整机；
- 公开版使用独立发布密钥签名；若之前装过本地调试签名版，请先卸载旧版再安装本版。
