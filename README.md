# LLM Fundamentals Wiki

LLM 底层原理知识库。基于 [Karpathy 的 LLM Wiki 模式](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，由 Claude Code 持续维护。

## 快速开始

```bash
cd ~/wikis/llm-fundamentals
claude
```

在 Obsidian 中打开 `~/wikis/llm-fundamentals` 作为 vault，实时浏览 wiki 内容和图谱。

## 目录结构

```
.
├── CLAUDE.md                          # 主题配置（写作风格、领域范围）
├── README.md
├── raw/                               # 原始素材，只读不改
│   └── assets/                        # 图片和附件
├── wiki/
│   ├── pages/                         # Wiki 页面（Claude 全权维护）
│   ├── index.md                       # 主索引
│   ├── log.md                         # 操作日志
│   └── hot.md                         # 热缓存（~500字近期摘要）
└── .claude/
    └── skills/
        └── llm-wiki/                  # LLM Wiki skill
            ├── SKILL.md
            └── references/
                └── frontmatter.md     # 页面 frontmatter schema
```

## 四个核心操作

### Ingest — 导入素材

```
ingest raw/attention-is-all-you-need.md
```

素材来源：
- **Obsidian Web Clipper**：浏览器里一键裁剪网页文章到 `raw/`
- **手动**：论文 PDF、Markdown 笔记直接丢进 `raw/`
- **对话**：给 Claude 链接或粘贴内容

Claude 会读取素材 → 讨论要点 → 创建/更新 8-15 个 wiki 页面 → backlink audit → 标注矛盾 → 更新索引。

批量导入：一次投入多个文件，最后统一交叉引用。

### Query — 提问

```
transformer 的 self-attention 和 RNN 的 attention 有什么本质区别？
```

Claude 查 index 定位页面 → 综合回答并标注引用 → 好回答自动写回 wiki。

### Lint — 健康检查

```
lint
```

检查：孤立页面、死链、未链接提及、矛盾、缺失页面、过时内容、frontmatter 缺失、index 漂移。输出分级报告 + 下一步建议。

建议每 10-15 次 ingest 做一次。

### Evolve — 演化建议

```
evolve
```

分析知识空白、未探索关联、可验证声明、浮现问题，按价值排序。选择后 Claude 直接执行。

## 页面类型

| 类型 | 说明 | 示例 |
|------|------|------|
| concept | 核心概念 | Attention Mechanism, RLHF |
| entity | 模型/组织/人物 | GPT-4, DeepSeek, Ilya Sutskever |
| source-summary | 单篇素材摘要 | Attention Is All You Need |
| comparison | 对比分析 | Transformer vs RNN |
| synthesis | 跨来源综合洞察 | Scaling Laws 全景 |
| gap | 矛盾/缺失/待研究 | 开放问题集 |

## 日常节奏

```
看到好文章 → Web Clipper 到 raw/ → ingest
有疑问 → 直接问 → 好回答自动归档
每 10-15 次 ingest → lint
感觉该扩展 → evolve
```

## Obsidian 配置建议

- **Web Clipper**：安装浏览器扩展，裁剪目标文件夹设为 `raw/`
- **附件路径**：设置 → 文件与链接 → 附件文件夹路径 → `raw/assets/`
- **图谱视图**：查看知识网络结构
- **Dataview**（可选）：对 frontmatter 做动态查询
- **Marp**（可选）：从 wiki 内容生成幻灯片

## 原则

- `raw/` 是真相来源，只读不改
- Wiki 页面由 Claude 全权维护，人类通过 Obsidian 浏览
- 矛盾标注不静默覆盖，双向 `[!contradiction]` callout
- 每次操作后更新 index.md、log.md、hot.md
- 所有内部链接用 `[[wikilinks]]` 格式
