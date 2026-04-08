# LLM Fundamentals Wiki

## 这是什么

LLM 底层原理知识库。涵盖 transformer 架构、训练方法、推理优化、tokenization、scaling laws、alignment 等核心概念。采用 Karpathy 的 LLM Wiki 模式：LLM 负责维护 wiki，人类负责投喂素材和提问。

## 目录结构

- `raw/` — 原始素材（论文、文章、笔记、图片），**只读不改**
- `raw/assets/` — 图片和附件
- `wiki/pages/` — Wiki 页面，LLM 全权维护
- `wiki/index.md` — 主索引，每次 ingest 后更新
- `wiki/log.md` — 操作日志，只追加

## 页面规范

每个 wiki 页面必须有 YAML frontmatter：

```yaml
---
title: 页面标题
type: concept | entity | source-summary | comparison | synthesis
sources: [引用的 raw/ 文件列表]
related: [相关 wiki 页面列表]
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
---
```

页面类型说明：
- **concept** — 核心概念（如 attention mechanism、RLHF）
- **entity** — 具体模型、组织、人物（如 GPT-4、DeepSeek）
- **source-summary** — 单篇素材的摘要和要点
- **comparison** — 多个概念/方法的对比分析
- **synthesis** — 跨多个来源的综合洞察

## 工作流

### Ingest（导入素材）

当用户说 "ingest" 或提供新素材时：

1. 读取 `raw/` 中的目标文件
2. 与用户讨论关键要点
3. 在 `wiki/pages/` 创建 source-summary 页面
4. 识别涉及的概念和实体，创建或更新对应页面
5. 更新 `wiki/index.md`
6. 追加记录到 `wiki/log.md`

### Query（提问）

当用户提问时：

1. 先读 `wiki/index.md` 定位相关页面
2. 读取相关页面，综合回答并标注来源
3. 如果回答产生了有价值的新洞察，建议创建 synthesis 页面

### Lint（健康检查）

当用户说 "lint" 时：

1. 扫描所有 wiki 页面，检查：
   - 页面间的矛盾
   - 孤立页面（无交叉引用）
   - 被提及但未创建的概念
   - 过时或低置信度的内容
2. 输出分级报告（critical / warning / info）
3. 提供具体修复建议
4. 记录到 log.md

## 写作风格

- 技术内容用中文写作，专业术语保留英文（如 transformer、attention、gradient descent）
- 简洁准确，避免废话
- 优先用公式、图表、代码片段解释概念
- 交叉引用用 `[[页面名]]` 格式

## 约束

- NEVER 修改 `raw/` 目录下的任何文件
- NEVER 删除 wiki 页面，只更新或标记为 deprecated
- ALWAYS 更新 index.md 和 log.md
- ALWAYS 在页面中标注信息来源
