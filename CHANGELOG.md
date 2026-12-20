# V1.5.0-beta / versionCode 69 更新日志

## 功能与适配
- 新增/恢复外屏原子工作台：全折叠态门控、热重建、手势进入、后台/最近任务折叠过滤解除。
- 三并行：特制等分、轻折恢复原厂 1+2、选择第 4 窗交还原厂、取消选择恢复；折叠交接状态机。
- 多小窗开关恢复：仅内屏可见上限 2→4（count-only）；外屏保持原厂 1。
- 安装检测 9 项 Hook 改为直接放行；更新暂停总开关 + 自动检查/下载/闹钟/广播/通知子开关。
- 新增部分系统应用的 hook（参考和合并了部分 LSP 模块的功能）：
  - 应用商店 9 项净化：弹窗/推送/自检、广告推广、推荐流、底栏页签、推送自启、我的页、更多通知、页面入口、其他净化；
  - 安装器净化（广告、守护引导）；
  - 主题商店：VIP 身份、免费获取 VIP 资源、试用永不过期、主题去广告（主要参考 `vivo-theme-vip 2.4`）。
- 双设备适配：支持 XFold5 (PD2436) / XFold3 (PD2303)，排除 Fold3 Pro；未知设备仅保留 base `maxWindowNum` Hook；XFold3 增加三并行能力探测、Launcher L1、更新暂停扩展 Hook。
- 新增图标。

## Bug 修复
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

## 验证与边界
- 离线自测：LSP 多次 Gradle `assembleRelease` 成功；v69 aapt 确认版本/图标；设备已安装并恢复。
- XFold3 仅代码级适配与能力探测，缺 PD2303 WMShell/系统固件实机验证；失败路径均 fail-closed。
- 已知未改优化点：`staticScope=true` + 8 作用域预注入、输入热路径日志偏多、反射 Field 未缓存、`systemProp` 重复反射。
