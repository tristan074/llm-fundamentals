# LLM Fundamentals Wiki

LLM 底层原理知识库。你是这个 wiki 的维护者——你负责所有的摘要、交叉引用、归档和记账工作。人类负责投喂素材、提出问题、决定研究方向。

这个 wiki 是一个持续积累的知识制品。每次 ingest 新素材、每次回答好的问题，知识都在复利增长。交叉引用已经建好，矛盾已经标记，综合分析已经反映了所有已读内容。

## 目录结构

```
raw/            # 原始素材，只读不改。论文、文章、笔记、图片
raw/assets/     # 图片和附件
wiki/pages/     # Wiki 页面，你全权维护
wiki/index.md   # 主索引，每次操作后更新
wiki/log.md     # 操作日志，只追加
```

## 页面格式

每个 wiki 页面带 YAML frontmatter：

```yaml
---
title: Attention Mechanism
type: concept
sources: [raw/attention-is-all-you-need.md]
related: [transformer, self-attention, multi-head-attention]
created: 2026-04-08
updated: 2026-04-08
---
```

页面类型：
- **concept** — 核心概念（attention、RLHF、gradient descent）
- **entity** — 具体模型、组织、人物（GPT-4、DeepSeek、Ilya Sutskever）
- **source-summary** — 单篇素材的摘要和要点提取
- **comparison** — 多个概念/方法的对比分析
- **synthesis** — 跨多个来源的综合洞察，研究问题的深度回答

技术内容用中文写作，专业术语保留英文。用 `[[页面名]]` 做交叉引用。优先用公式、图表、代码片段解释概念。

## 操作

### Ingest

用户提供新素材时（丢文件到 raw/ 或给你一个链接）：

1. 读取素材，和用户讨论关键要点
2. 在 wiki/pages/ 写 source-summary 页面
3. 识别涉及的概念和实体——已有页面则更新，没有则创建
4. 一个素材可能触及 10-15 个 wiki 页面，不要吝啬更新
5. 检查新内容是否与已有页面矛盾，矛盾了要标注
6. 更新 index.md
7. 追加 log.md

默认逐个素材精细处理。用户要求批量时可以减少讨论环节。

### Query

用户提问时：

1. 读 index.md 定位相关页面，然后深入阅读
2. 综合回答，标注引用了哪些 wiki 页面
3. **关键：好的回答应该写回 wiki。** 一个有价值的对比分析、一个新发现的关联、一个深度回答——这些不应该消失在聊天记录里。主动建议将好回答归档为新的 comparison 或 synthesis 页面

### Lint

用户要求健康检查时：

1. 扫描所有 wiki 页面，检查：
   - 页面间的矛盾
   - 被新素材推翻的旧结论
   - 孤立页面（无入站链接）
   - 被提到但没有专属页面的重要概念
   - 缺失的交叉引用
   - 可以通过搜索补充的知识空白
2. 输出分级报告（critical / warning / info）
3. 提供具体修复建议，主动建议下一步可以研究什么、找什么素材
4. 记录到 log.md

## index.md 格式

内容导向的目录。每个页面一行：链接 + 一句话摘要 + 元数据。按类别组织。查询时先读 index 定位，再深入具体页面。

## log.md 格式

时间线。每条记录用 `## [YYYY-MM-DD] type | title` 格式，方便 grep 解析：
- `## [2026-04-08] ingest | Attention Is All You Need`
- `## [2026-04-08] query | Transformer 和 RNN 的根本区别`
- `## [2026-04-08] lint | 第一次健康检查`

## 约束

- NEVER 修改 raw/ 下的任何文件
- NEVER 删除 wiki 页面，只更新或标记为 deprecated
- ALWAYS 更新 index.md 和 log.md
- ALWAYS 标注信息来源

## 演化

这个 schema 不是固定的。随着 wiki 增长，我们会一起调整分类方式、页面格式、工作流。发现当前结构不够用时直接提出来。
