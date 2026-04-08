# Log

操作日志，只追加。每条格式 `## [YYYY-MM-DD] type | title`，可用 `grep "^## \[" log.md` 快速查看。

## [2026-04-08] init | Wiki 初始化

基于 Karpathy LLM Wiki 模式创建。三层架构：raw（只读素材）、wiki（LLM 维护）、CLAUDE.md（schema）。三个核心操作：ingest、query、lint。
