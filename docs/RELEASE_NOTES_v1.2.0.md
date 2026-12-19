# FGO AI v1.2.0 发布说明

发布日期：2026-12-20

自本版本起版本号调整为 **1.2.0** 序列。

## 主要更新

### 1. 桌面控制面板升级（PySide6 M3 Dark）
- 启用全新 PySide6 Material 3 Dark 桌面控制面板，保留并补齐设备连接/ADB 搜索、掉落目标选择器、Ollama 本地模型面板、从者搜索、三标签提示词编辑器、二维码分享/导入与更新弹窗紧凑布局。
- 新增可视化 **默认战斗流编排台（BattleFlowStudio）**，支持时间轴、指令卡槽、从者/御主技能键盘并与 DSL 双向同步。
- 新增右上角状态语义 3D 粒子球、实时活动卡片、原生透明桌面宠物、彩色日志卡片与截图/暂停现场日志面板。

### 2. 修复
- **运行日志换行**：修复 Qt `LogPage` 与 `AiLogPage` 连续追加 HTML 片段未插块分隔导致多条日志黏在同一行的问题。
- **GPU / CUDA 设置读写**：修复 Qt 界面读写无效 `config["matching"]` 键的问题，改为与 `profiles/user.yaml`、`gui.py` 一致的 `behavior.matching_mode` / `behavior.matching_gpu` / `behavior.matching_cv2_cuda`，并实时显示 OpenCV-CUDA 可用/启用状态。
- **自由关卡详情卡识别**：修复奏章Ⅰ等地图中绿色任务节点图标与右侧 Free Quest 详情卡粘连时，整块密集度被拉低导致误判“无详情面板”与 `tap_card` 跳过的问题（仅自由关卡路径生效，不改变主线/无限刷行为）。
- **节点左上角任务图标**：地图节点匹配排除左上角任务图标子区域，减少误命中。

### 3. 安全加固
- **日志清理防护（重要）**：`fgo_bot/log_retention.py` 新增仓库/项目根目录标记守卫（拒绝根目录、主目录及含 `.git`、`fgo_bot`、`profiles`、`AGENTS.md` 等目录）、显式跳过 `.git` 目录，并限制仅清理 `.log` / `.jsonl` / `.txt` 扩展名文件。
- 仓库规范新增禁止无护栏递归删除/扫盘清理红线。

## 已知边界
- Windows CPU 与 Windows CUDA 包在本机由 `scripts/build_release_parallel.ps1` 构建并完成 `PUBLIC_RELEASE_AUDIT_OK` 校验；macOS arm64 与 Android APK 需在对应构建环境单独产出。
