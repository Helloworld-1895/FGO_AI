# FGO AI v1.1.24

- 外部智能体接管（Agent / MCP）：
  - 新增通用 Agent CLI JSON 桥接（`agent` 子命令）、零依赖 MCP stdio 服务器（`mcp` 子命令）与托管说明 `AGENT_GUIDE.md`，支持 Antigravity、DeepSeek Harness、Claude Code、Codex CLI、Gemini CLI、Cursor 等外部智能体直接充当 `BotRunner` AI 决策大脑，无需额外配置外部 AI 接口或 API Key。
  - 控制面板“AI 与模型”页与顶部工具栏新增外部 Agent 接管开关、`AGENT_GUIDE.md` 地址复制及多种格式（JSON / TOML / YAML）MCP 配置一键复制，并支持在编译打包版中直接运行。
  - 新增提示词去重、紧凑型 MCP JSON 与心跳输出、960px 视觉缩放与 `quota_mode` 预设，降低外部智能体上下文与额度消耗。
- 自由关卡与运行稳定性：
  - 收紧 SIN 地图红点徽章 HSV 色相上限并将 `sin` 标注为“人智统合真国”；将章节与主页滚动滑动预算提升至 30。
  - 修复模型顾问中不可哈希字段引起的异常，并提高战后点击（`post_battle_tap`）停滞容忍度。
- 多端同步构建：基于根目录 `VERSION`（1.1.24）同源构建并通过对应自检与发布审计。

升级前请备份设置。
