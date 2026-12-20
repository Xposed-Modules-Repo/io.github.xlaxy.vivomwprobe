# Beter Fold

面向 vivo X Fold5（PD2436）/ X Fold3（PD2303）的 LSPosed 原生多窗口与系统增强模块。

- 应用名称：`Beter Fold`
- 包名：`io.github.xlaxy.vivomwprobe`
- 版本：`1.5.0-beta` / versionCode `69`（测试版）
- LSPosed API：modern libxposed **API 102**
- 新图标：蓝色圆角终端脸（`>_` + `#` 双眼 + 底部三键）

## 功能

- **多分屏/三并行**：四窗口工作台、三并行等分与轻折恢复原厂 1+2、原厂 3→4 过渡、取消选择恢复。
- **外屏原子工作台**：折叠外屏手势进入、热重建、后台/最近任务保留与提示修复。
- **多小窗**：内屏可见小窗上限 2→4（count-only）；外屏保持原厂 1；折叠保持原厂收起全部小窗。
- **系统应用 Hook（默认关闭、版本白名单）**：
  - 应用商店 9 项净化：弹窗/推送/自检、广告推广、推荐流、底栏页签、推送自启、我的页、更多通知、页面入口、其他净化；
  - 安装器净化（广告、守护引导）；
  - 主题商店：VIP 身份、免费获取 VIP 资源、试用永不过期、主题去广告。
- **安装与更新**：安装检测 9 项直接放行；更新暂停总开关及自动检查/下载/闹钟/广播/通知子开关。
- **UI**：按 App 小卡入口 + 子页；Hero 三态；真实 backdrop blur 液态玻璃底栏；受“界面动效”开关控制。
- **双设备**：支持 XFold5 (PD2436) / XFold3 (PD2303)，排除 Fold3 Pro；XFold3 带能力探测与 fail-closed。

## 推荐/必需作用域

- `com.android.systemui`
- `com.vivo.smartmultiwindow`
- `system`（软重启后加载 system_server Hook）
- `com.android.packageinstaller`
- `com.bbk.updater`
- `com.bbk.launcher2`
- `com.bbk.appstore`
- `com.bbk.theme`

> 模块使用 `staticScope=true`；未使用的系统应用 Hook 默认关闭，需在应用内总开关/对应小卡开启。

## 安装与生效

- 安装 APK，在 LSPosed 中启用模块并确认作用域；
- 首次启用或更新 `system` 作用域后需一次软重启/重启设备；
- 安装器/更新暂停/系统应用 Hook 修改后按应用内提示重启对应作用域或重启设备；
- 移除 PC 模式等 KernelSU 功能不在本仓库内（独立模块维护）；
- 本模块不写只读分区；所有功能可通过开关关闭或禁用模块恢复。
