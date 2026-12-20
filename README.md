# Beter Fold

优化折叠屏使用，目前适配：**xfold3、xfold5** 的 LSPosed 多窗口与系统增强模块。

- 应用名称：`Beter Fold`
- 包名：`io.github.xlaxy.vivomwprobe`
- 版本：`1.5.9-beta` / versionCode `78`（测试版）
- LSPosed API：modern libxposed **API 102**
- 图标：蓝色圆角终端脸（`>_` + `#` 双眼 + 底部三键）

## 当前实现

- **外屏原子工作台**：手势进入、热重建、后台/最近任务分组显示（Launcher Recents/taskbar 可见）。
- **多分屏/三并行**：四窗口工作台、三并行等分、轻折恢复原厂 1+2、原厂 3→4 过渡、取消选择恢复。
- **多小窗**：内屏可见小窗上限 2→4（count-only）；外屏保持原厂 1；折叠保持原厂收起全部。
- **系统应用 Hook（默认关闭、版本白名单）**：
  - 应用商店 9 项净化；安装器广告/守护引导净化；主题商店 VIP/去广告；更新暂停子开关；安装检测直接放行。
- **UI**：按 App 小卡入口 + 子页；Hero 三态（绿/黄/红）；真实 backdrop blur 液态玻璃底栏。
- 双设备：XFold5 (PD2436) / XFold3 (PD2303)；排除 Fold3 Pro；XFold3 为代码级适配与能力探测。

## 已知 bug（重要）

- **外屏原子工作台暂不支持热启动（直接在外屏冷启动）**：开机后如果尚未在内屏打开过原子工作台，直接在外屏进入仍可能显示异常或崩溃。请先在内屏打开一次原子工作台，再折叠回外屏使用；外屏已经支持后台显示原子工作台，但该冷启动问题待后续修复。
- XFold3 仅代码级适配，缺 PD2303 WMShell 实机验证；失败路径 fail-closed。

## 作用域

- `com.android.systemui`
- `com.vivo.smartmultiwindow`
- `system`
- `com.android.packageinstaller`
- `com.bbk.updater`
- `com.bbk.launcher2`
- `com.bbk.appstore`
- `com.bbk.theme`

## 安装与生效

- 安装 APK，在 LSPosed 中启用模块并确认作用域；
- 首次启用或更新 `system` 作用域后需一次软重启/重启设备；
- 由于关闭了自动热重载，更新模块后请软重启以加载 system_server/SystemUI/Launcher 新 Hook；
- 本模块不写只读分区；所有功能可通过开关关闭或禁用模块恢复。
