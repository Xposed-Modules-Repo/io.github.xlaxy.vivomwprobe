# Vivo 多窗口

面向 vivo X Fold5（PD2436，Android 17）的轻量 LSPosed 原生多窗口模块。

- 应用名称：`Vivo 多窗口`
- 包名：`io.github.xlaxy.vivomwprobe`
- 当前版本：`1.0.0` / versionCode `16`
- LSPosed API：modern libxposed **API 102**（LSPosed 2.2.2 已验证）
- 定位：使用固件内置的原生多窗口分支，不改只读分区

## 功能

- 单个 `maxWindowNum -> "4"` 特性 Hook，安装到 `com.android.systemui`、`com.vivo.smartmultiwindow`、`system` 三个必需作用域；
- 启用原生四窗口工作台与二窗并行；轻折选择第三应用时会新增 stage（不再直接替换第二窗）；
- 原生 Android MIUIX 风格控制面板：Hero 状态卡、放大的四分屏开关；
- 一键重启作用域：只重启 SystemUI 与 smartmultiwindow，不动 system_server；
- 无网络、无后台服务、无 WebView、无动态库。

## 安装 / 升级

- 在 LSPosed 中启用模块并只勾选：`com.android.systemui`、`com.vivo.smartmultiwindow`、`system`；
- 首次启用 `system` 作用域后，以及更新 module 的 system_server 侧逻辑后，请执行一次软重启或重启设备；
- 应用内「一键重启作用域」只重启 SystemUI 与 smartmultiwindow，不会重启 system_server；
- 软重启前，之前已加载的 system_server Hook 仍可继续工作。
- 公开版使用独立发布密钥签名；若设备上装过旧本地调试密钥签名的预发布版（同为 v1.0.0/versionCode 16），需先卸载旧版再安装本公开版。

## 已知限制

- 三窗几何：Fold5 固件在第三个 stage 的默认布局分支会产生重叠/越界 bounds，尚不是等分且无重叠的三窗；二窗并行与四窗口串行工作台可用。
- 不包含外屏绕过；外屏功能不在本版范围内。

## 说明

- 不申请网络权限，不上传数据；
- root 仅由应用内「一键重启作用域」用于结束并重启上述两个进程；
- 可在 LSPosed 中停用模块并重启 SystemUI/设备回滚；无需恢复只读分区。
