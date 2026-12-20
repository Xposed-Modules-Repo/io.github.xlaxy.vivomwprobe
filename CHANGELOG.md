# Beter Fold 更新日志（v1.5.9-beta / versionCode 78）

> **已知 bug**：外屏原子工作台暂不支持热启动（直接在外屏冷启动）——开机后未先在内屏打开过工作台时，直接在外屏进入可能显示异常/崩溃。请先在内屏打开一次原子工作台，再折回外屏使用。外屏**已支持后台显示原子工作台**，此冷启动问题待后续修复。

## v1.5.9-beta（78）
- 撤回 v1.5.8-beta/77 的全量回滚：v77 移除 `generateList`/`getFoldState` 放行与 Launcher `RecentsView` 放行后，外屏原子工作台无法再启用。
- 恢复 v1.5.7-beta/76 的外屏启用/后台显示路径：
  - `RecentTasksController.generateList` 作用域内放行 `getFoldState()`；
  - Launcher `RecentsView.shouldIgnoreAtomicTask` 放行，外屏后台/最近任务可显示原子工作台分组；
  - `VivoMultiTaskUiUtil.getTaskBitmapResource` 快照 guard（0 宽高返回占位）；
  - `VivoMultiTaskUiModel.mUiInitialized` 作为 `enterWay=0` 的判据。
- 保留 system_server 启动 ClassLoader 回滚、`autoHotReload=false`、system 热重载跳过等稳定性修复。

## v1.5.8-beta（77，已撤回）
- 曾全量回滚后台显示实验，导致外屏无法启用工作台；由 v78 撤回。

## v1.5.7-beta（76）
- 外屏后台显示：不再全局改 `getFoldState()`，仅在 `generateList` 期间放行；恢复 Launcher 原子工作台显示。
- 冷启崩溃防护：快照 0 宽高/异常 guard；`mUiInitialized` 冷启判据。
- `autoHotReload=false` / system 热重载跳过。

## 更早版本摘要
- v1.5.6-beta（75）：条件化 `enterWay=0`、恢复 WMShell 分组放行。
- v1.5.5-beta（74）：回滚 `enterWay=0` 强制覆盖，修复冷启显示异常。
- v1.5.4-beta（73）：关闭自动热重载，system 热重载不再清空 system_server Hook。
- v1.5.3-beta（72）：回滚折叠态 Recents Hook，修复 RenderThread no-surface 崩溃。
- v1.5.2-beta（71）：回滚 system_server 启动 ClassLoader 覆盖。
- v1.5.0-beta（69）：终端脸图标、多小窗 count-only 开关、按 App 净化小卡、主题 VIP/下载与试用文案修复、Hero 三态、液态玻璃底栏等。
