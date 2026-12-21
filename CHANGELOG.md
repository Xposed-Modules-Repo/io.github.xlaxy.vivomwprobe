# Beter Fold 更新日志（v1.6.1 正式版 / versionCode 81）

> **已知缺陷**：
> - **应用商店主页过滤无效**：首页净化壳/底栏过滤实机未生效，首页仍可能显示原厂推荐内容。
> - **外屏原子工作台冷启动**：未先在内屏打开过工作台时，外屏直接手势进入已 fail-closed（不崩但不保证能进）；请先在内屏打开一次工作台再折回外屏。
> - “我的”页按文本/ID 过滤动态组件，是否误伤更新/安装卡需实机确认。
> - 旋转锁定共享系统 `user_rotation`，折叠后外屏方向可能继承内屏横屏锁定；关闭开关后需手动解锁残留方向。

## v1.6.1（versionCode 81，正式版）
- 将 v1.6.1-beta/80 的综合审计修复固化为正式版；功能内容同 v80。
- 附 KernelSU 模块 **v0.7.2**：self-only 自挂 + MIUI 极简 WebUI；修复 `pcsuite-virtual`（办公套件 `vivomirrorscreen*`）被误判为 2K/4K 目标导致投屏异常显示；保留 v0.7.1 的 Smart Monitor 分类、watcher 退避、enabled/冲突门控、信号停止修复。

## v1.6.1-beta（versionCode 80）
- 修复应用商店“我的→首页”崩溃（`ac.i.b0` NPE）：不再跳过 `ac.i#S()/y0()/x0()` 与 `xb.p#m0()`，保留首页 tab 模型/生命周期初始化；首页仅清空 View，推荐数据由 `component.b#parseData` 类型 2/10/11 返回空列表拦截。
- “我的”页 UI 过滤：`ManageRecyclerAdapter.onBindViewHolder` after 隐藏“空间清理/我的服务/更多服务”及积分、签到、福利、广告按钮；修正 `itemView` 父类查找、bind 前恢复隐藏状态避免 RecyclerView 复用污染、单次 DFS。
- 综合审计修复：旋转锁定 `master_enabled` 门控、`UiAutomationConnection` 前缀排除、隐藏提示立即隐藏；Fold3 布局 helper 要求 switch 配对/自动切换拦截最后安装/只接受 boolean/void；`getFoldState` 未初始化冷启 fail-closed；snapshot guard 补 NPE/RuntimeException 兜底。
- 已知缺陷：应用商店主页过滤实机无效；外屏冷启动直接手势仅 fail-closed。

## v1.6.0-beta（versionCode 79）
- 外屏冷启补初始化：`recoveryAppWindowUi(leash, infoCopy, 8)` → `setEnterMultiTaskWay(8)` → `moveTasksToVivoMultiTask`，外屏 Configuration 校正 + 失败回滚。
- 新增“外屏上下 1+4 布局”开关（`outer_workbench_top_bottom_1plus4_enabled`，默认关，XFold5/XFold3）。
- 应用商店净化重构：只留“首页净化壳+顶部搜索”与“我的（更新/下载安装/卸载/设置）”；移除应用/分类/游戏/排行/H5 页签；推荐 parser 返回空；保留 Manage 主列表。
- 旋转锁定改为平板式锁定当前方向（WMS.freezeRotation 0→-1）；新增默认关闭的隐藏右下角旋转提示开关。
- 拦截页各 App 入口使用真实应用图标。

## v1.5.9-beta（versionCode 78）
- 恢复 v1.5.7-beta/76 的外屏启用/后台显示路径（`generateList` scoped getFoldState、Launcher Recents 放行、snapshot guard、`mUiInitialized` enterWay 判据）；撤回 v77 过度回滚。
- 已知缺陷：外屏热启动（直接外屏冷启动）仍需先内屏打开一次工作台。

## 更早版本摘要
- v1.5.7-beta（76）：generateList-scoped getFoldState、Launcher 放行、snapshot guard、autoHotReload=false。
- v1.5.4-beta（73）：关闭自动热重载，system 热重载跳过。
- v1.5.3-beta（72）：回滚折叠态 Recents Hook，修复 RenderThread no-surface。
- v1.5.0-beta（69）：终端脸图标、多小窗 count-only、应用商店/安装器/主题净化、Hero 三态、液态玻璃底栏。
