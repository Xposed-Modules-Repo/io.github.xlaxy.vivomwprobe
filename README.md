# Beter Fold

优化折叠屏使用，目前适配：**xfold3、xfold5** 的 LSPosed 多窗口与系统增强模块。

- 应用名称：`Beter Fold`
- 包名：`io.github.xlaxy.vivomwprobe`
- 版本：`1.6.1` / versionCode `81`（正式版）
- LSPosed API：modern libxposed **API 102**
- 图标：蓝色圆角终端脸（`>_` + `#` 双眼 + 底部三键）

## 功能

- **外屏原子工作台**：手势进入、热重建、后台/最近任务分组显示；新增“外屏上下布局（1+4）”开关（原厂 TopBottomUI，XFold5/XFold3，默认关）。
- **多分屏/三并行**：四窗口工作台、三并行等分、轻折恢复原厂 1+2、原厂 3→4 过渡、取消选择恢复。
- **多小窗**：内屏可见小窗上限 2→4（count-only）；外屏保持原厂 1；折叠保持原厂收起全部。
- **旋转**：平板式“旋转锁定（锁定当前方向）”；可单独隐藏右下角旋转提示（默认关，仅隐藏 UI）。
- **应用商店净化（opt-in）**：底栏只保留“首页（净化壳 + 顶部搜索）+ 我的（更新/下载安装/卸载/设置）”；移除应用/分类/游戏/排行/H5 页签；首页推荐数据层拦截；我的页隐藏空间清理/我的服务/积分签到福利等按钮（按文本/ID 过滤）。
- **其他系统应用 Hook（默认关闭）**：安装器净化、主题商店 VIP/去广告、更新暂停子开关、安装检测直接放行。
- **UI**：按 App 小卡入口使用真实应用图标；Hero 三态；真实 backdrop blur 液态玻璃底栏。
- 双设备：XFold5 (PD2436) / XFold3 (PD2303)；排除 Fold3 Pro；XFold3 为代码级适配与能力探测。

## 已知缺陷（重要）

- **应用商店主页过滤无效**：当前应用商店净化对首页净化壳/底栏过滤在实机上未生效，首页仍可能显示原厂推荐内容；待后续修复。
- **外屏原子工作台冷启动限制**：开机后若未先在内屏打开过工作台，直接在外屏手势进入已做 fail-closed 防崩处理，但不保证能直接进入；请先在内屏打开一次工作台，再折回外屏使用。
- “我的”页动态服务端组件仅做文本/ID 过滤，空间清理、我的服务、积分/广告按钮是否全部隐藏需实机确认；如误伤更新/安装卡片请关闭“我的页净化”。
- 旋转锁定使用系统共享 `user_rotation`：内屏横屏锁定后折到外屏可能仍为横屏；关闭开关后已写入的锁定方向需手动解锁。
- XFold3 仅代码级适配，缺 PD2303 WMShell 实机验证；失败路径 fail-closed。

## 附带 KernelSU 模块

本 Release 另附 `pc_mode_kernelsu-v0.7.2.zip`（独立 KernelSU 模块，非 LSPosed 作用域）：
- 仅自行挂载（self），不依赖 hybrid_mount/meta；
- MIUI 极简 WebUI：模块名/版本、原分辨率/2K/4K、日志开关与日志内容；
- v0.7.2 修复：`pcsuite-virtual` 办公套件虚拟屏不再被当作 2K/4K 目标，避免投屏异常显示；并保留 v0.7.1 的 WIFI/WIRELESS 分类、watcher 退避、运行时门控与信号停止修复。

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
- 应用商店 Hook 更新后请强行停止/重启应用商店进程；
- 本模块不写只读分区；所有功能可通过开关关闭或禁用模块恢复。
