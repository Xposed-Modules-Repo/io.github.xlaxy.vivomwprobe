# Better Fold

优化折叠屏使用，目前适配：**xfold3、xfold3 pro、xfold5** 的 LSPosed 多窗口与系统增强模块。

- 应用名称：`Better Fold`（原 Beter Fold）
- 包名：`io.github.xlaxy.vivomwprobe`
- 版本：`1.8.0` / versionCode `84`（正式版）
- LSPosed API：modern libxposed **API 102**

## 1.8.0 重点更新

- 应用正式更名为 **Better Fold**；新增 **XFold3 Pro**（PD2337/V2337A/Fold3 Pro）识别、正确机型名与适配路径（代码级，失败 fail-open）。
- 「拦截」页整合三个模块：
  - **COTA 上报拦截**（`com.vivo.cota`，1.0.5.3）：Job/Alarm/JobService、DsmService/DownloadManager/Service、VivoDataReport/VivoTracker/上报数据库、广播推送/Scheme、onBind 五组开关。
  - **GameWatch 调度屏蔽**（`com.vivo.gamewatch`，25.0.0.07）：只保留功能开关——基础拦截、拦截 vperf 性能锁（默认开）、输出放行清单（默认关）；不移植原操作台 UI/只记录模式。
  - **设备注册上报拦截**（`com.vivo.devicereg`，5.5.0.0）：应用信息、心跳、网络、SIM/注册、蓝牙/电池/连接、数据库写入六组开关。
- 日志系统：20 条可滚动小窗口、刷新/导出、导出到 `Download` 并重置缓存；私有缓存 `files/module_log_cache/` 按日最多保留 2×24h；每行 `yy-MM-dd` 开头并带作用域简称（`[UI]`/`[SYS]`/`[COTA]`/`[GW]`/`[REG]` 等）；三模块日志统一进主日志并受日志开关控制。
- 首次安装/更新后首次打开弹出软重启提示；重启作用域改为多选对话框（默认全选、排除 system、记住选择）。
- 拦截页增加“仅基于少数版本适配…”灰色说明；各 App 摘要蓝字 `已开启 · x项`；应用商店净化子开关精简为 5 项。
- **修复外屏自动旋转无法横屏**：移除已删除 UI 的 `outer_fixed_portrait_enabled` 外屏强制竖屏 Hook；保留平板式旋转锁定。

## 功能

- **外屏原子工作台**：手势进入/热重建、后台/最近任务分组显示；外屏上下布局（1+4）开关（默认关）。
- **多分屏/三并行**：四窗口工作台、三并行等分、轻折恢复原厂 1+2、3→4 过渡、取消选择恢复。
- **多小窗**：内屏可见小窗上限 2→4；外屏保持原厂 1。
- **旋转**：平板式旋转锁定（锁定当前方向）；隐藏右下角旋转提示（默认关）。
- **应用商店净化（opt-in）**：首页净化、我的页净化、开屏/广告入口、弹窗与后台自启、H5 摇一摇 5 项。
- **其他系统应用 Hook（默认关闭）**：安装器净化、主题商店 VIP/去广告、更新暂停子开关、安装检测放行。
- 双设备：XFold5 (PD2436) / XFold3 (PD2303) 已适配；XFold3 Pro 为代码级识别与 fail-open 适配。

## 已知缺陷（重要）

- **应用商店主页过滤无效**：当前首页净化壳/底栏过滤在实机上未生效，首页仍可能显示原厂推荐内容；本版不动。
- **外屏原子工作台冷启动**：若本次 SystemUI 进程从未在内屏打开过工作台，外屏直接手势保持 fail-closed（不进入、不崩溃）；请先在内屏打开一次工作台再折回外屏使用。冷启动转换热重建实验已保存，见 `handoff/outer-coldstart-hot-rebuild-experiment.md`，不随本版发布。
- “我的”页动态服务端组件仅按文本/ID 过滤，是否误伤更新/安装卡片需实机确认。
- 旋转锁定共享系统 `user_rotation`：内屏横屏锁定后折到外屏可能继承横屏；关闭开关后残留方向需手动解锁。
- XFold3 Pro 仅代码识别与适配路径，缺少实机验证。
- Updater 仍有 3 个 Hook 签名未命中（`UpdateCheckStrategy#needInterceptAutoCheck`、`isTimeToAutoCheck`、`AutoDownloadStrategy#checkIfAutodownloadSatisfied`）。

## 附带 KernelSU 模块

本 Release 另附 `pc_mode_kernelsu-v0.7.2.zip`（独立 KernelSU 模块，非 LSPosed 作用域）：
- 仅自行挂载（self），不依赖 hybrid_mount/meta；
- MIUI 极简 WebUI：模块名/版本、原分辨率/2K/4K、日志开关与日志内容；
- v0.7.2 修复 `pcsuite-virtual` 办公套件虚拟屏被当作 2K/4K 目标导致投屏异常显示；保留 WIFI/WIRELESS 分类、watcher 退避、运行时门控与信号停止修复。

## 作用域

- `com.android.systemui`
- `com.vivo.smartmultiwindow`
- `system`
- `com.android.packageinstaller`
- `com.bbk.updater`
- `com.bbk.launcher2`
- `com.bbk.appstore`
- `com.bbk.theme`
- `com.vivo.cota`
- `com.vivo.gamewatch`
- `com.vivo.devicereg`

## 安装与生效

- 安装 APK，在 LSPosed 中启用模块并确认作用域（新模块需额外勾选 `com.vivo.cota`、`com.vivo.gamewatch`、`com.vivo.devicereg`）；
- 首次启用或更新 `system` 作用域后需一次软重启/重启设备；
- 关闭了自动热重载，更新模块后请软重启以加载 system_server/SystemUI/Launcher 新 Hook；
- 应用商店/GameWatch/COTA/devicereg Hook 更新后请重启对应应用进程；
- 请停用旧的独立 CotaGuard / GWGuard / RegBlocker 模块，避免重复 Hook；
- 本模块不写只读分区；所有功能可通过开关关闭或禁用模块恢复。
