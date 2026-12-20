# FGO AI v1.2.1 发布说明

发布日期：2026-12-20

本版本为紧急修复版，取代已转为草稿的 `v1.2.0`。

## 紧急修复

### 修复桌面发布包无法启动（缺失 Qt 平台插件）
- **根因**：`v1.2.0` 升级至 PySide6 桌面控制面板后，发布打包配置未启用 Nuitka 的 `pyside6` 插件，导致打包目录缺少 `PySide6/plugins/platforms/qwindows.dll`（Windows）/ `libqcocoa.dylib`（macOS），双击启动器无法打开界面。
- **修复**：
  - Windows 与 macOS 发布构建统一启用 `--enable-plugin=pyside6`，macOS 依赖补充 `PySide6>=6.8,<7`。
  - 将 `--self-test-gui` 升级为真实 PySide6 主窗口启动冒烟测试，并纳入 Windows 发布构建门禁。
  - 发布审计脚本新增 Qt 平台插件存在性强制校验，缺失平台插件时拒绝打包发布。
  - Windows 启动器 `启动FGO_AI.bat` 与 `scripts/bootstrap.ps1` 支持直接透传 `--self-test-gui`。

## 同日刷新（v1.2.1 重新打包）
- **未知画面兜底不再受流程（flow）限制**：AI 顾问可按当前截图直接选择当前模式允许的全部可执行控件、文本按钮与画面候选，不再因上一识别流程不同而隐藏或否决动作；圣晶石消耗保护继续生效。
- 文本按钮支持按截图上清晰可读的文字在当前帧重新定位；移除 AI 决策的 OCR 标签预否决、`result_next` 阈值二次拦截与 `defeat_or_revive` 流程限制。
- 同步重新构建 Windows CPU、Windows CUDA、macOS arm64 与 Android 安装包，请使用新的 SHA-256 校验文件。

## 包含 v1.2.0 的全部主要更新
- 启用全新 PySide6 Material 3 Dark 桌面控制面板。
- 新增可视化 **默认战斗流编排台（BattleFlowStudio）**，支持时间轴、指令卡槽、从者/御主技能键盘并与 DSL 双向同步。
- 新增右上角状态语义 3D 粒子球、实时活动卡片与原生透明桌面宠物。
- **自由关卡详情卡识别**：修复奏章Ⅰ等地图中绿色任务节点图标与右侧 Free Quest 详情卡粘连时误判“无详情面板”与 `tap_card` 跳过的问题（仅自由关卡路径生效，不改变主线/无限刷行为）。
- **节点左上角任务图标**：地图节点匹配排除左上角任务图标子区域，减少误命中。
