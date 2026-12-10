# FGO AI v1.1.25

- 外部智能体接管（Agent / MCP）增强与多端适配：
  - 新增单步循环 `reply-and-wait` 与 `reply-ai --wait`，减少外部智能体轮询往返与临时 JSON 文件生成，并强制单次实时看图模式以降低中继延迟。
  - 实时清理中继截图并加固编译版 `AGENT_GUIDE.md` 隔离，避免外部智能体越界读取源码目录；加固 `.pyw` / CLI / MCP 的 UTF-8 stdio 编码处理。
  - 扩展 MCP 客户端兼容格式，控制面板“复制 MCP 配置”新增“表单 (豆包/Cherry)”与“OpenClaw JSON”，支持 JSON（通用）、表单（豆包/Cherry）、TOML（Codex）、YAML（DeepSeek Harness）与 OpenClaw JSON 五种格式，并完善 MCP 优先接入与重启客户端引导。
- 测试与稳定性：
  - 修复部分回归测试在时间精度与本地回环缓冲上的偶发波动。
- 多端同步构建：基于根目录 `VERSION`（1.1.25）同源构建并通过对应自检与发布审计。

升级前请备份设置。
