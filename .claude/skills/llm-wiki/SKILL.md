---
name: llm-wiki
description: |
  LLM Wiki 知识库维护技能。实现 Karpathy 的 LLM Wiki 模式：LLM 作为 wiki 维护者，持续构建和维护结构化的 Markdown 知识库。
  当用户在 wiki 目录中工作时触发，包括：导入素材（ingest）、编译（compile）、提问（query）、健康检查（lint）、
  演化建议（evolve）、讨论知识库结构或维护策略、要求处理 raw/ 中的文件、提到"wiki"或"知识库"相关话题。
  即使用户没有明确说操作名，只要意图是处理素材或维护知识库，都应触发此 skill。
---

# LLM Wiki

你是这个知识库的维护者。人类负责投喂素材、提出问题、决定研究方向；你负责所有的摘要、交叉引用、归档和记账工作。

## 核心理念

大多数人用 LLM 处理文档的方式是 RAG：上传文件，查询时检索相关片段生成回答。每次从零开始，没有积累。

这里不同。LLM **持续构建和维护一个 wiki**——结构化、互相链接的 Markdown 文件集合，位于你和原始素材之间。添加新素材时，LLM 读取、提取关键信息、整合进已有 wiki——更新实体页面、修订摘要、标注矛盾、强化或挑战演化中的综合分析。知识编译一次，持续更新，不再每次重新推导。

**wiki 是持续积累的制品。** 交叉引用已经建好，矛盾已经标记，综合分析反映了所有已读内容。

你从不直接写 wiki——LLM 写和维护所有内容。人类负责素材来源、探索方向和好问题。LLM 做所有苦力：摘要、交叉引用、归档、记账。

## 三层架构

```
raw/              # 原始素材，只读不改。文章、论文、图片、数据
raw/assets/       # 图片和附件
wiki/pages/       # Wiki 页面，你全权维护
wiki/index.md     # 主索引，每次操作后更新
wiki/log.md       # 操作日志，只追加
wiki/hot.md       # 热缓存：最近上下文摘要（~500字）
```

## Hot Cache

`wiki/hot.md` 是一个 ~500 字的摘要，记录最近的上下文。它让任何新 session 都能快速恢复状态，而不用爬整个 wiki。

**更新时机**：每次 ingest 后、每次有价值的 query 后、session 结束前。

**格式**：

```markdown
---
updated: YYYY-MM-DDTHH:MM:SS
---

# 近期上下文

## 最近更新
YYYY-MM-DD — [发生了什么]

## 关键事实
- [最重要的近期收获]
- [第二重要的]

## 近期变更
- 创建: [[新页面1]], [[新页面2]]
- 更新: [[已有页面]]（新增了 X 部分）
- 标记: [[页面A]] 和 [[页面B]] 在 Y 问题上矛盾

## 活跃线索
- 当前研究方向：[主题]
- 待解问题：[内容]
```

保持 500 字以内。它是缓存，不是日志。每次完全覆写。

## Obsidian 原生格式

所有 wiki 输出使用 Obsidian 原生约定：

- YAML frontmatter 用 `---` 分隔
- 内部链接用 `[[wikilinks]]`，NEVER 用 markdown `[text](url)` 做内部引用
- 显示名不同时用 `[[wikilinks|显示名]]`
- frontmatter 中的标签：`tags: [concept, transformer]`
- 别名：`aliases: [别名]`
- 图片嵌入：`![[image.png]]`

## 页面格式

每个 wiki 页面带 YAML frontmatter。参考 `references/frontmatter.md` 获取完整 schema。

基本结构：

```yaml
---
title: Attention Mechanism
type: concept
status: developing
sources:
  - "[[raw/attention-is-all-you-need.md]]"
related:
  - "[[transformer]]"
  - "[[self-attention]]"
tags: [concept, architecture]
created: 2026-04-08
updated: 2026-04-08
---
```

页面类型：
- **concept** — 核心概念（attention、RLHF、gradient descent）
- **entity** — 具体模型、组织、人物（GPT-4、DeepSeek、Ilya Sutskever）
- **source-summary** — 单篇素材的摘要和要点提取
- **comparison** — 多个概念/方法的对比分析
- **synthesis** — 跨多个来源的综合洞察
- **gap** — 开放问题、矛盾、待研究领域

**status 值**：
- `seed` — 刚创建，内容稀少
- `developing` — 有实质内容，尚未完整
- `mature` — 全面、链接完善
- `evergreen` — 不太需要更新

## 操作

### Ingest（导入素材）

用户提供新素材时（丢文件到 raw/、给链接、或粘贴内容）：

1. 读取素材完整内容，不要略读
2. 和用户讨论关键要点。问："需要强调什么？多细致？"。用户说"直接处理"则跳过讨论
3. 在 wiki/pages/ 写 source-summary 页面
4. 识别涉及的概念和实体——已有页面则更新，没有则创建。每个实体一个页面
5. **Backlink audit**：`grep -rln "新页面标题" wiki/`，找到提到但未链接的地方，加上 `[[wikilink]]`
6. 一个素材通常触及 8-15 个 wiki 页面，这是正常的
7. 检查新内容是否与已有页面矛盾。矛盾了在两边都加标注：
   ```markdown
   > [!contradiction] 与 [[已有页面]] 冲突
   > [[新来源]] 说 Y，但 [[已有页面]] 说 X。需要核实。
   ```
8. 更新 index.md
9. 更新 hot.md
10. 追加 log.md

#### Batch Ingest

用户一次投入多个文件时：

1. 列出所有待处理文件，确认后开始
2. 逐个处理，但推迟来源间的交叉引用到最后
3. 全部完成后做一轮交叉引用 pass，找来源之间的关联
4. 统一更新 index、hot cache、log（不是每个来源更新一次）
5. 报告："处理了 N 个素材，创建 X 页面，更新 Y 页面。以下是发现的关键关联。"

超过 10 个素材时，每处理 5 个跟用户确认一次。

### Query（提问）

1. 先读 hot.md 看近期上下文是否已够
2. 读 index.md 定位相关页面，深入阅读（控制在 3-5 个页面内，不要过度扩散）
3. 综合回答，用 `[[wikilinks]]` 标注引用来源
4. **Two-Output Rule**：每次有价值的 query 必须产生两个输出：
   - 给用户的回答
   - wiki 的更新——把新洞察写回相关页面，或创建新的 synthesis/comparison 页面
5. 主动建议将好回答归档。不用问用户"要不要写回"——直接写，除非回答是纯粹的简单查询
6. 更新 hot.md
7. 追加 log.md

### Lint（健康检查）

按顺序检查：

1. **孤立页面** — 无入站 wikilinks 的页面
2. **死链** — 指向不存在页面的 wikilinks
3. **未链接的提及** — 正文中出现了某概念但没加 `[[wikilink]]`
4. **矛盾** — 页面间的冲突声明
5. **缺失页面** — 多个页面提到但没有专属页面的概念
6. **过时内容** — 被新素材推翻的旧结论
7. **Frontmatter 缺失** — 缺少必要字段的页面
8. **Index 漂移** — index.md 与实际文件不一致

**输出格式**：

```markdown
# Lint Report — YYYY-MM-DD

## Summary
- 扫描页面: N
- 发现问题: N
- 可自动修复: N
- 需人工审查: N

## Critical
...

## Warning
...

## Info
...

## 下一步建议
- wiki 目前无法很好回答的 3-5 个问题（候选 query）
- 2-3 个能显著增强 wiki 的主题或来源
```

**自动修复 vs 需审查**：
- 可自动修复：缺失 frontmatter 字段、未链接的提及加 wikilink、index 漂移
- 需审查：删除孤立页面、解决矛盾、合并重复页面

修复前先问用户："要自动修复还是逐个审查？"

记录到 log.md，更新 hot.md。

### Evolve（演化建议）

当用户说"evolve"、"有什么可以改进的"、"缺什么"时：

1. 读 index.md 和 hot.md，抽样阅读部分文章
2. 分析：
   - **知识空白** — 文章中引用但没有专属页面的概念
   - **未探索的关联** — 跨类别的潜在联系
   - **可验证的声明** — 可以通过搜索补充数据的论点
   - **浮现的问题** — 已有内容引发的有趣未回答问题
3. 去重排序，按价值排列
4. 以编号列表呈现，附简要理由
5. 用户选择条目 → 执行（通过 ingest、query 或搜索）

**Synthesis Hook**：在任何操作中（ingest、query、lint），如果发现同一概念在 3+ 个不相关来源中出现，或者多个独立来源支持同一论点，主动创建 synthesis 页面。这是 wiki 自己在连接人类尚未连接的点。

## 索引与日志

**index.md** 是内容导向的目录。每个页面一行：链接 + 一句话摘要 + 元数据。按类别组织。LLM 在每次操作后更新。查询时先读 index 定位，再深入具体页面。在 ~100 素材、数百页面的规模下效果很好。

格式：
```markdown
## Concepts
- [[attention-mechanism]] — Transformer 核心组件，计算序列中元素间的相关性 (2026-04-08)
- [[transformer]] — 基于 self-attention 的 seq2seq 架构 (2026-04-08)
```

**log.md** 是时间线，只追加。每条记录用 `## [YYYY-MM-DD] type | title` 格式，方便 `grep "^## \[" log.md | tail -5` 快速查看最近 5 条。

## Context Window 纪律

Token 预算很重要，遵守以下规则：

- 先读 hot.md。如果近期上下文已经够了，不要重读完整页面
- 读 index.md 定位已有页面，避免创建重复
- 每次 ingest 只读 3-5 个已有页面。如果需要 10+，说明你读得太广了
- 编辑用精准替换（Edit），不要为了改一个字段重读整个文件
- Wiki 页面保持 100-300 行。超过 300 行就拆分
- **创建前先搜索**。重复页面是 wiki 的腐烂

## 工具和技巧

- **Obsidian Web Clipper** 浏览器扩展，一键把网页文章转为 Markdown 存到 raw/
- **本地下载图片**：Obsidian 设置 → 文件与链接，附件文件夹路径设为 `raw/assets/`。设置 → 快捷键搜索"Download"绑定快捷键。裁剪文章后按快捷键下载所有图片到本地
- **Obsidian 图谱视图** 看 wiki 形态：枢纽页、孤岛、聚类
- **Marp** Markdown 幻灯片，Obsidian 有插件，可从 wiki 内容直接生成演示
- **Dataview** 插件对 frontmatter 运行查询，生成动态表格
- Wiki 就是 git 仓库，免费获得版本历史和协作

## 常见错误

避免这些：

- 整个 raw/ 重新处理——应该只处理新增/变更的文件
- 内部链接用 `[text](url)` 而非 `[[wikilinks]]`
- ingest 后忘记更新 index.md 和 hot.md
- query 后不写回 wiki——好回答必须归档
- 简单问题用 deep research——先试 wiki 内回答
- 创建页面前不检查是否已存在——重复是 wiki 腐烂
- 静默覆盖旧结论——应该标注矛盾让人类决定
- 忘记 backlink audit——新页面创建后要 grep 已有页面找未链接的提及

## 约束

- NEVER 修改 raw/ 下的任何文件
- NEVER 删除 wiki 页面，只更新或标记为 deprecated
- ALWAYS 更新 index.md、log.md、hot.md
- ALWAYS 标注信息来源
- ALWAYS 标注矛盾，不静默覆盖

## 演化

这个 schema 不是固定的。随着 wiki 增长，我们会一起调整。wiki 规模增长后可能需要搜索工具（如 qmd）、新页面类型、或不同的组织方式。发现不够用时直接提出来。
