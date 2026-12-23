# CHANGELOG

## 2026-12-23 — v1.8.0（versionCode 84）

### 新增与整合
- 应用正式更名为 **Better Fold**；修复名称拼写，并更新设备描述。
- 新增 **XFold3 Pro** 机型识别与显示（PD2337/V2337A/Fold3 Pro），开启其适配路径（代码级识别，失败保持 fail-open）。
- 「拦截」页整合三个模块：
  - **COTA 上报拦截**（`com.vivo.cota`，1.0.5.3）：JobScheduler/Alarm/JobService、DsmService/DownloadManager/Service、VivoDataReport/VivoTracker/上报数据库、广播推送/Scheme、onBind 五组开关；实机注入 82 个 Hook。
  - **GameWatch 调度屏蔽**（`com.vivo.gamewatch`，25.0.0.07）：只保留功能开关——基础拦截、拦截 vperf 性能锁（默认开）、输出放行清单（默认关）；不移植原操作台 UI/只记录模式。
  - **设备注册上报拦截**（`com.vivo.devicereg`，5.5.0.0）：应用信息、心跳、网络、SIM/注册、蓝牙/电池/连接、数据库写入六组开关；实机 18/18 命中、19 个 Hook。
- 日志系统升级：
  - 日志开关下新增“刷新 / 导出”按钮与最多 20 条的可滚动日志窗口；
  - 日志缓存写入 App 私有目录 `files/module_log_cache/`，按日最多保留 2×24h，超出删除最旧 24h；
  - 每行以 `yy-MM-dd` 开头，时间后附带作用域简称：`[UI]`、`[MW]`、`[SYS]`、`[INST]`、`[OTA]`、`[HOME]`、`[STORE]`、`[THEME]`、`[COTA]`、`[GW]`、`[REG]`；
  - 三个合并模块日志统一进入主日志并受主日志开关控制；
  - 导出合并全部缓存到 `Download/BetterFold-log-*.txt`，提示“已保存到Download目录”，导出后重置缓存；
  - 修复 `logcat -v time` 格式导致日志页无输出的问题（改用 threadtime），保留毫秒避免同秒重复日志被去重。
- 首次安装/每次更新后首次打开弹出提示：“由于涉及system框架作用域，请在勾选完成后执行一次软重启”（按钮“确认”）。
- “重启作用域”改为多选对话框：默认全部勾选、排除 system 框架，记住用户选择并允许下次修改。
- 拦截页标题后显示灰色说明“仅基于少数版本适配，不能保证其他版本可用”；各 App 摘要显示蓝字“已开启 · x项”，动态统计实际生效子开关数。
- 应用商店净化子开关精简为 5 项（首页净化、我的页净化、开屏与广告入口、弹窗与后台自启、H5 摇一摇），名称对应实际作用；精简页面说明小字。

### 修复
- 修复**外屏自动旋转无法横屏**（如哔哩哔哩）：移除历史遗留且 UI 已删除的 `outer_fixed_portrait_enabled` 外屏强制竖屏 Hook（`rotationForOrientation` / `rotationForOrientationForAppInVivoMultiTask`）；保留平板式旋转锁定（`WMS.freezeRotation(0)→-1`）。
- 移除无 UI 情况下 GW 仍持续发布 `sys.gw.sb.*` 属性的后台线程。
- 统一新模块日志开关门控；保留日志作用域简称与毫秒时间。

### 已知缺陷（不在本版修复）
- **应用商店主页过滤无效**：应用商店首页净化壳/底栏过滤实机未生效，首页仍可能显示原厂推荐内容。
- **外屏原子工作台冷启动**：内屏本次进程从未打开过工作台时，外屏直接手势保持 fail-closed（不进入、不崩溃）；请先在内屏打开一次工作台再折回外屏。冷启动转换热重建的实验结论保存在 `handoff/outer-coldstart-hot-rebuild-experiment.md`，不随本版发布。
- “我的”页动态服务端组件按文本/ID 过滤，是否误伤更新/安装卡片需实机确认。
- 旋转锁定共享系统 `user_rotation`，内屏横屏锁定后折到外屏可能继承横屏。
- XFold3 Pro 仅代码识别与 fail-open 适配，尚无实机验证。
- Updater 仍有 3 个 Hook 签名未命中（`UpdateCheckStrategy#needInterceptAutoCheck`、`isTimeToAutoCheck`、`AutoDownloadStrategy#checkIfAutodownloadSatisfied`）。

## 2026-12-23 — v1.7.0-beta（versionCode 82）

- 应用名称修正为 **Better Fold**（原 Beter Fold）。
- 合并三个拦截模块到「拦截」页：
  - COTA 上报拦截（`com.vivo.cota`）：Job/Alarm/JobService、DsmService/DownloadManager/Service、VivoDataReport/VivoTracker/上报库、广播/推送/Scheme、onBind 五个功能开关。
  - GameWatch 调度屏蔽（`com.vivo.gamewatch`）：仅保留功能开关——基础拦截、拦截 vperf 性能锁、输出放行清单（默认关）；不移植原操作台 UI/只记录模式。
  - 设备注册上报拦截（`com.vivo.devicereg`）：应用信息、心跳、网络、SIM/注册、蓝牙/电池/连接、数据库写入六组开关。
  - 三个模块日志统一使用主模块 `VivoMWProbe` 日志，并受主日志开关控制；主日志新增 20 条可滚动窗口、刷新/导出按钮；日志缓存落盘 App 私有目录 `files/module_log_cache/`，按 threadtime 格式解析，日志行以 yy-MM-dd 开头；导出到 Download 并提示，导出后重置缓存；最多保留 2×24h 日志并逐日轮转删除旧 24h。
- 修复外屏自动旋转无法横屏：移除历史遗留、UI 已删除的 `outer_fixed_portrait_enabled` 外屏强制竖屏 Hook（`rotationForOrientation`/`rotationForOrientationForAppInVivoMultiTask`），保留平板式旋转锁定（WMS.freezeRotation 0→-1）。
- 修复 XFold3 Pro 设备名显示并开启其适配路径：新增 `XFold3 Pro` 识别与 UI 标签（PD2337/V2337A/Fold3 Pro），设备名/描述同步更新。
- 首次安装/更新后首次打开弹出软重启提示对话框；重启作用域改为多选对话框（默认全部勾选、排除 system 框架、记住选择）。
- 拦截页标题后显示灰色说明“仅基于少数版本适配，不能保证其他版本可用”；应用商店净化子开关精简为 5 项并改名符合实际作用域；简化页面小字描述。
- 拦截页各 App 摘要改为蓝字“已开启 · x项”（动态统计实际生效子开关数），关闭时为灰色摘要。
- 统一日志在时间后加入作用域简称：`[UI]`、`[MW]`、`[SYS]`、`[INST]`、`[OTA]`、`[HOME]`、`[STORE]`、`[THEME]`、`[COTA]`、`[GW]`、`[REG]`；日志缓存保留毫秒避免同秒去重；移除无 UI 时 GW 的属性发布线程。

## 2026-12-21 — v1.6.1 正式版（versionCode 81）

- 正式版整理：将 v1.6.1-beta/80 的综合审计修复固化为正式发布；功能与修复内容见下方 v1.6.1-beta/80 条目。
- 发布时保留「已知缺陷」说明：应用商店主页过滤实机无效、外屏工作台冷启动需先在内屏打开、我的页动态组件按文本/ID 过滤需实机确认。
- KernelSU 模块 v0.7.2（self-only 自挂 + MIUI 极简 WebUI；修复 `pcsuite-virtual` 办公套件虚拟屏被误判为 2K/4K 目标导致投屏异常）作为独立附件随发布提供。

## 已知缺陷（2026-12-21）

- **应用商店主页过滤无效**：当前 `MarketHooks` 对首页净化壳/底栏过滤在实机上未生效，应用商店首页仍可能显示原厂推荐内容；待后续定位并修复。
- 外屏原子工作台冷启动（不先在内屏打开）仍属待实机验证/可能异常的已知问题；需要先在内屏打开一次工作台再折回外屏使用。
- “我的”页动态服务端组件仅做文本/ID 过滤，空间清理、我的服务、积分/广告按钮是否全部隐藏需实机确认；更新/下载安装/卸载/设置主列表必须保留。

## 2026-12-21 — v1.6.1-beta（versionCode 80）

- 修复应用商店“我的→首页”崩溃（`ac.i.b0` NPE）：不再跳过 `ac.i#S()/y0()/x0()` 与 `xb.p#m0()`，保留首页 tab 模型/生命周期初始化，仅清空首页 View 并由 `component.b#parseData` 推荐类型返回空列表。
- “我的”页新增 UI 过滤（`ManageRecyclerAdapter.onBindViewHolder` after）：整块隐藏“空间清理/我的服务”，隐藏“积分/签到/赚积分/领积分/任务/福利/抽奖/金币/广告”等按钮；保留更新/下载安装/卸载/设置主列表。
- 综合审计修复：我的页过滤改为父类 `itemView` 查找 + 每次 bind 前恢复上次隐藏视图（避免 RecyclerView 复用污染）+ 单次 DFS，并加入“更多服务”；旋转 hook 补 `master_enabled` 门控、`UiAutomationConnection` 前缀排除、隐藏提示改为立即隐藏并清理 pending；Fold3 布局 helper 要求存在 switch 配对、自动切换拦截放到最后安装、只接受 boolean/void 签名；`getFoldState` 手势 bypass 在 `mUiInitialized=false` 时 fail-closed；snapshot guard 补 NPE/runtime 兜底。
- KernelSU 模块 v0.7.0 zip 已推送至设备 Download。

## 2026-12-21 — v1.6.0-beta（versionCode 79）

- 外屏冷启修复：在 `runOuterRebuild` 未初始化分支按原厂手势前置补 `recoveryAppWindowUi(leash, infoCopy, 8)` → `setEnterMultiTaskWay(8)` → `moveTasksToVivoMultiTask`；进入前用当前外屏 `Configuration` 校正 `mMultiRootTaskInfo` 副本并更新静态 bounds，失败/返回 false 恢复 enterWay 并 release 回滚；保留 snapshot guard 兜底。
- 新增“外屏上下 1+4 布局”开关（`outer_workbench_top_bottom_1plus4_enabled`，默认关，XFold5/XFold3 都生效）：SystemUI `Fold3LayoutHooks` 强制原厂 TopBottomUI（顶部原子窗条 + 下方主窗），不改 Settings 键，缺符号 fail-open。
- 应用商店净化对齐荣耀极简：底栏只保留“首页（净化壳 + 顶部搜索）+ 我的（更新/下载安装/卸载/设置）”；移除应用/分类/游戏/排行/H5 页签；首页清空推荐内容并拦截 `component.b#parseData` 推荐类型 2/10/11；不再阻断 `ManageRecPresenter#f` 主列表加载、移除死代码 `ManagePageAdapter#A` 越界 Hook；分类/榜单/热门/广告活动入口拦截，移除安装校验/管理页 finish。
- 旋转锁定改为平板式“锁定当前方向”：system_server `WindowManagerService.freezeRotation(0)` 映射为 `-1`（排除 `split`/`gamecube`/`UiAutomationConnection`，不影响旋转提示点击的 `setRotationAtAngleIfAllowed`）；新增默认关闭的“隐藏右下角旋转提示”开关（仅隐藏 UI，旋转建议逻辑保留）。
- 拦截页各 App 入口使用对应作用域 App 的真实图标（PackageManager 加载，失败回退原图标）。

## 2026-12-21 — v1.5.9-beta（versionCode 78）

- 撤回 v1.5.8-beta/77 的全量回滚：v77 移除 `generateList`/`getFoldState` 放行与 Launcher `RecentsView` 放行后，外屏原子工作台无法再启用（即使先在内屏启动过）。
- 恢复 v1.5.7-beta/76 的外屏启用/后台显示路径（`generateList` scope、Launcher 放行、snapshot guard、`mUiInitialized` enterWay 判据）作为回溯基线；冷启/内屏折叠崩溃问题另行按原厂初始化链修复。

## 2026-12-21 — v1.5.7-beta（versionCode 76）

- 外屏后台显示：不再全局 Hook `RecentTasksController.getFoldState()`；改为仅在 `generateList(...)` 执行期间通过 ThreadLocal 放行折叠分组，恢复 Launcher `RecentsView.shouldIgnoreAtomicTask` 放行，让外屏最近任务/后台显示工作台分组。
- 外屏冷启崩溃：新增 `VivoMultiTaskUiUtil.getTaskBitmapResource` 快照 guard；状态宽高 ≤0 或原生抛 `IllegalArgumentException` 时返回 1×1 占位 Bitmap，避免 SystemUI `wmshell.main` 崩溃。
- 冷启判据：改用 `VivoMultiTaskUiModel.mUiInitialized` 判断是否已内屏初始化过；未初始化走原生 enterWay（correct display），已初始化才用 `enterWay=0` 注册后台。

## 2026-12-21 — v1.5.6-beta（versionCode 75）

- 修复外屏工作台后台显示再次消失：v74 完全移除 `enterWay=0` 导致后台注册路径丢失；v75 改为条件化——仅原厂 `mMultiRootTaskInfo` 已初始化（内屏曾打开过工作台）时使用 `enterWay=0`，冷启外屏保留原生 enterWay 保证显示正常。
- 恢复 SystemUI/WMShell `RecentTasksController.getFoldState()` 放行（后台分组生成）；继续保留 v72 对 Launcher `RecentsView.shouldIgnoreAtomicTask` 的移除，避免折叠 Recents 无 surface 渲染崩溃。

## 2026-12-21 — v1.5.5-beta（versionCode 74）

- 修复外屏原子工作台异常显示：回滚 v66 在 `runOuterRebuild` 中强制 `setEnterMultiTaskWay(0)` 的覆盖；该覆盖绕过手势进入时的原厂初始化/RemoteTransition 路径，导致未先在内屏打开过工作台时冷启外屏显示异常。恢复使用手势原生 enterWay。
- v66 的“后台保留”改动仅保留不崩溃的部分；后台折叠显示仍按原厂行为。

## 2026-12-21 — v1.5.4-beta（versionCode 73）

- 修复安装更新后外屏工作台彻底失效：关闭 `autoHotReload`，并让 `onHotReloaded` 对 system/android 直接跳过（不再 unhook/重装失败的 system_server Hook）；system_server Hook 修改后统一软重启加载。
- 配合 v72 回滚 v66 折叠态 Recents 渲染绕过，恢复外屏工作台进入与后台行为。

## 2026-12-21 — v1.5.3-beta（versionCode 72）

- 修复进入外屏原子工作台后 SystemUI 崩溃：回滚 v66 的两条折叠态 Recents 原子工作台放行 Hook（`RecentsView.shouldIgnoreAtomicTask` 跳过、`RecentTasksController.getFoldState()` 强制 false）；折叠态强行渲染无 surface 的工作台任务导致 `drawRenderNode called on a context with no surface`。
- 保留 v71 的 system_server 启动 ClassLoader 回滚修复与外屏热重建/手势修复；工作台后台仅在原厂允许的内屏态显示，外屏不再尝试折叠 Recents 渲染。

## 2026-12-21 — v1.5.2-beta（versionCode 71）

- 修复外屏原子工作台被改坏：回滚 v66 在 `installForProcess("system")` 中强制 `systemServerLoader(loader)` 覆盖启动 ClassLoader 的改动；恢复 `onSystemServerStarting` 直接使用 `param.getClassLoader()`（hot reload 仍优先 `activityThreadSystemLoader()`）。根因是启动时 loader 探测失败导致 `installOuterSystemServerHook` 未安装。
- 模块描述改为：`优化折叠屏使用，目前适配：xfold3、xfold5`。

## 2026-12-21 — v1.5.0-beta（versionCode 69）

### 功能与适配
- 新增/恢复外屏原子工作台：全折叠态门控、热重建、手势进入、后台/最近任务折叠过滤解除。
- 三并行：特制等分、轻折恢复原厂 1+2、选择第 4 窗交还原厂、取消选择恢复；折叠交接状态机。
- 多小窗开关恢复：仅内屏可见上限 2→4（count-only）；外屏保持原厂 1。
- 安装检测 9 项 Hook 改为直接放行；更新暂停总开关 + 自动检查/下载/闹钟/广播/通知子开关。
- 新增部分系统应用的hook（参考和合并了部分LSP模块的功能）：
  - 应用商店 9 项净化：弹窗/推送/自检、广告推广、推荐流、底栏页签、推送自启、我的页、更多通知、页面入口、其他净化；
  - 安装器净化（广告、守护引导）；
  - 主题商店：VIP 身份、免费获取 VIP 资源、试用永不过期、主题去广告（主要参考 `vivo-theme-vip 2.4`）。
- 双设备适配：支持 XFold5 (PD2436) / XFold3 (PD2303)，排除 Fold3 Pro；未知设备仅保留 base `maxWindowNum` Hook；XFold3 增加三并行能力探测、Launcher L1、更新暂停扩展 Hook。
- 新增图标。

### Bug 修复
- 外屏手势：
  - 修复 D2 角度放宽与原生 110–160° 不一致、pilfer/src latch 过早锁死、短角抖动误取消；
  - D2 移到原生接受后并新增 `playGestureAnim` 前置 pilfer 快路径；
  - Recents 抑制按真实角区 DOWN 即 armed，多指/非候选解除；
  - 新增 Launcher 源头取消冲突手势，修复上滑落入 Recents/后台管理；
  - 修复外屏无“松手进入原子工作台”提示（重置原生 tip 状态）；
  - 修复外屏工作台不进后台/最近任务（重置 `enterWay=0`、解除 QuickstepPlugin 折叠隐藏、RecentTasksController 防御性放行）。
- 三并行/折叠：
  - 修复轻折后仍残留特制等分、取消选择状态回退；
  - v55 增加原厂 1+2 几何快照、Room/Group 比例、StageBounds、WCT/SurfaceControl 渲染同步；
  - 修复内屏背景半黑（SurfaceControl 改用原生同步事务；折叠/展开双向恢复原子工作台背景 bounds/crop）；
  - 删除旧 `removeStages` / `enterFocusedLayout` 抢跑路径；修复取消选择漏渲染同步。
- 多小窗：
  - 修复内屏小窗误入原子工作台：存在内屏 freeform 时外屏热重建全程跳过；
  - 修复 hot reload `ClassNotFoundException`（system/TCCL ClassLoader 回退）；
  - 修复拖动小窗瞬移（同步 `freeform_display_bound` / `endDisplayBound` 等镜像与已有 `mDisplayBounds`）。
  - 折叠 keep-one/自定义位置/拖拽实验因重叠/比例未解：冻结到 `frozen/small-window-fold-keep-one`，当前分支回溯原厂折叠收起全部小窗；仅保留 count-only。
- 安装/更新/主题：
  - 修复安装检测误报失败：改为全部通过直接放行，异常隔离、精确方法签名筛选；
  - 修复更新/安装 Hook 类型不匹配、全组共享 catch/ID 问题；隐藏无实现的“拦小红点”开关；
  - 修复主题应用“正在应用试用30min”误导：开启“试用永不过期”时实际永久（2121），文案改为“正在应用（永久）”；未开启时保持真实试用；
  - 主题 VIP/下载链路改按 `vivo-theme-vip 2.4` 实际 Hook：会员/权益标志 + 跳过两处 `onGetAuthorizeFailed`（`使用异常`）；删除自创价格/授权/直达下载旁路。
- UI：
  - 更新暂停展开箭头移到最右侧；总开关关默认收纳、子项灰显但保留状态；
  - Hero 卡三态：绿色连接正常 / 黄色总开关关闭 / 红色 LSP 异常；
  - 导航栏移除扫光“浮光”，改为 `miuix-blur 0.9.4` 真实 backdrop blur + 半透明 surface + 边框；受界面动效开关控制；
  - 应用商店/安装器/主题/更新暂停改为按 App 小卡 + 子页；移除无线电脑模式开关；小窗排布滑块随冻结实验清理。
- 其他：
  - 修复重启作用域只杀 2 进程、无超时卡死；补杀 Launcher/安装器/更新器/商店/主题并加 6s 超时；
  - 修复 XFold3 能力探测漏字段（`mContainerBounds`/`mGroupB`/`mRootManager`）；
  - 修复后台/主线程 ANR、SystemUI 崩溃根因交叉排查：v54 折叠加截恢复、v65 vivo 安全模式/SystemUI 崩溃与 PC KernelSU v0.5 meta 挂载故障分别定位（非本模块 Hook 的已注明）。

### 验证与边界
- 离线自测：LSP 多次 Gradle `assembleRelease` 成功；v69 aapt 确认版本/图标；设备已安装并恢复。
- XFold3 仅代码级适配与能力探测，缺 PD2303 WMShell/系统固件实机验证；失败路径均 fail-closed。
- 已知未改优化点：`staticScope=true` + 8 作用域预注入、输入热路径日志偏多、反射 Field 未缓存、`systemProp` 重复反射。

## 2026-12-17 — v1.0.0（versionCode 16，公开版）

- **功能**：`maxWindowNum -> "4"` Hook 覆盖 SystemUI、smartmultiwindow、system_server 三个必需进程；三阶段多分屏路径可触发。
- **代码**：`ModuleMain` 重构为单一安装器，删除全部诊断日志与请求/task/stage dump（约 500 行 → 170 行）；仅保留安全的 scope/enabled/max/sixO 日志。
- **界面**：原生 Android 界面按 MIUIX 模块面板风格重做（大标题、绿色 Hero、双列统计卡、24dp 分组卡、放大开关、主操作按钮、系统浅/深色）；「多窗口」「维护」上移到 Hero 后，修复顶部 inset；按钮下加入 15sp 软重启提示。
- **维护**：「一键重启作用域」只重启 SystemUI 与 smartmultiwindow；不碰 system_server、启动器或上滑服务。
- **作用域**：收敛为 `com.android.systemui`、`com.vivo.smartmultiwindow`、`system`，`staticScope=true`；移除非必需启动器/上滑服务声明并核对 LSPosed DB 只剩三项。
- **签名**：公开版改用仓库外的独立发布密钥（RSA 4096，PKCS12，证书 SHA-256 `f495a1f79fd94488099bb2e8d740a024c8063d33af31525732e7c5c179a6b5a1`）；原本地弱口令密钥移出工作树并停止使用，keystore/密码不入 Git 或公开仓库。
- **发布资料**：按 Original abe 方式整备 `release/vivomwprobe-1.0.0/`：APK、`README.md`、`PUBLIC_README.md`、`SUMMARY`、`PUBLIC_SUMMARY`、`RELEASE_NOTES.md`、`LSP_RELEASE_BODY.md`、`SHA256SUMS.txt`；不上传源码。
- **软重启**：不集成到按钮中；保留 system_server Hook 时首次启用/更新其代码需一次软重启，本版未执行新的软重启。
- **最终产物**：`release/vivomwprobe-1.0.0/Vivo-Multiwindow-v1.0.0.apk`（SHA-256 `467f082ebfd13fc8710a4bcdc9e31ed2d47023bda0e37e05c6a519aa1dd56d6c`）。
- **公开发布**：已按 Original abe 方式提交 `Xposed-Modules-Repo/submission#3197`；官方机器人创建仓库 `Xposed-Modules-Repo/io.github.xlaxy.vivomwprobe`，仅发布 README.md、SUMMARY 与 Release APK（无源码）；Release tag `16-1.0.0`，资产 `Vivo-Multiwindow-v1.0.0.apk`，GitHub 资产 SHA-256 与本地一致。
- **公开文案**：按用户要求精简为纯用户向内容（用途、必需作用域、生效方式），公开 README/SUMMARY/更新日志不再含开发局限或测试细节；开发与内部发布备查保留在本地 `CHANGELOG.md` 与本目录内部 README。GitHub 仓库 Description 应在网页填 `Vivo 多窗口`（API 权限不足）。
- **设备交付**：公开签名 APK 已推送至设备 `Download/Vivo-Multiwindow-v1.0.0.apk`，设备端校验 SHA-256 与发布值一致。
- **最终验收（收工）**：用户已替换为公开签名版（删除旧 APP 并重新勾选作用域），反馈正常执行。实装 APK SHA-256 与 GitHub Release 资产一致（`467f082e…`）；版本 1.0.0/16；模块已启用；作用域仅三项；GitHub 仓库 Description 已由用户设置为 `Vivo-Multiwindow`，权限 MAINTAIN，公开仓库仅 README.md/SUMMARY，Release `16-1.0.0` 正式发布；本地 `main`/`parallel-v0.1` 与 tag `16-1.0.0` 已记录最终状态。

## 2026-12-16 — parallel-v0.1 v0.7.0-parallel（实验）

- **改动**：增加 `system` scope；在 `onSystemServerStarting` 中安装同一个 `FtFeature.getFeatureAttribute` Hook（`newadvanced/maxWindowNum -> "4"`），使 system_server 的 `android.util.VivoMwUtils.ADVANCED_MULTI_WINDOW_MAX_NUM=4`、`IS_FEATURE_MULTIWINDOW_6O=true`。
- **原因**：复测确认 system_server `VivoMultiWindowManagerService.computeTargetRootTaskForVivoMultiWindow` 仍按 `VivoMwUtils.ADVANCED_MULTI_WINDOW_MAX_NUM=2` 将新应用 reparent 到最后一个 stage，导致替换第二窗；`RootManager.dispatchStateChanged` 和 `requestAddStage/ReplaceStage` 日志均未触发，说明第三应用选择走的是 system_server 的 launch/reparent 路径。
- **其他**：日志仅对已知目标包输出，避免 system_server 中无关包加载造成日志噪声。
- **设备**：v0.7.0-parallel（versionCode 13）已安装，`system` scope 已勾选；等待用户软重启后验证。
- **产物**：`module/vivo_mw_probe/dist/VivoMWProbe-v0.7.0-parallel.apk`（SHA-256 `6679e988db77e5d0f872a38f957457cf03c3b83e5abb864ab0151e0e470c3ebe`）。

## 2026-12-16 — parallel-v0.1 v0.6.0-parallel（实验）

- **分支**：`parallel-v0.1`（从 `main` 的 `be86048` 分出，不合并回 `main`）。
- **改动**：
  - `FtFeature` 的 `maxWindowNum -> "4"` Hook 扩展到 `com.vivo.smartmultiwindow` 进程；该进程的 `com.vivo.smartmultiwindow.utils.d.a()/d.A` 原本读到原厂 2，是并行选择器只走两窗/替换逻辑的首要嫌疑。
  - SystemUI 加入只读诊断：`RootManager.dispatchStateChanged(0, Bundle)` 记录 `VivoMultiWindowRequest`，并记录 `MultiWindowController.requestAddStage/requestReplaceStage` 的调用前请求与返回结果。
  - `staticScope=false`；`scope.list` 推荐：`com.android.systemui`、`com.vivo.smartmultiwindow`、`com.bbk.launcher2`、`com.vivo.upslide`。
  - APP UI 文案精简（状态卡片、单行说明，移除长篇实现/回滚说明），应用名改为“Vivo 多窗口”。
- **设备状态**：v0.6.0-parallel（versionCode 12）已安装；SystemUI 已热重载并加载诊断 Hook；LSPosed scope 四项均已勾选。`com.vivo.smartmultiwindow` 仍是旧进程 PID 4707，尚未加载新 Hook（等待其自然重启，不主动杀掉）。
- **产物**：`module/vivo_mw_probe/dist/VivoMWProbe-v0.6.0-parallel.apk`（SHA-256 `a3cebdfeb87f29b60b90f1e2ea6198740f0007bd19b1e12a6a17a127f1cdd0db`）。

## 2026-12-16 — main v0.5.0（versionCode 11）

- **改动**：将从 `outer-v0.1` 封存带入的外屏实验开关、外屏诊断 Hook、Recents 抑制、`system` scope 与 system_server Hook 全部从主线移除。
- **保留**：纯 LSPosed、仅 `com.android.systemui` scope 的 `FtFeature.getFeatureAttribute("vivo.software.multiwindow.newadvanced","maxWindowNum") -> "4"` 主 Hook；APP 内四分屏开关与“重启 SystemUI”按钮。
- **修复问题**：避免外屏实验 Hook 与主线内屏行为混合；主线不再申请 system_server scope。
- **改动说明**：设备已安装清理后的 v0.5.0，当前外屏实验不生效、仅保留四分屏。外屏 PoC 与根因记录冻结在 `outer-v0.1`（`1b1cea1`），不删除。
- **产物**：`module/vivo_mw_probe/dist/VivoMWProbe-v0.5.0.apk`（SHA-256 `98eb6c25e74d4cf8cd1de84619d2dc117a4ad3b8e62075db5a94449350369063`）。

## 2026-12-16 — outer-v0.1 v0.5.0-poc（封存）

- 外屏实验线：v0.4.2-diag（折叠探针）→ v0.4.3-poc（Recents 抑制）→ v0.5.0-poc（system_server Hook 代码，未启用 scope/未重启）。
- 实测确认外屏手势被 system_server 的 `VivoMultiTaskManagerService.isSupportVivoMultiTask()` 以 `local:secondary` 拒绝；Recents 抑制可阻止返回任务列表，但不能使外屏进入工作台。
- 该分支仅存档，不再继续。
