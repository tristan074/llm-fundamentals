# Frontmatter Schema

每个 wiki 页面必须有 YAML frontmatter。使用扁平 YAML，不嵌套对象（Obsidian Properties UI 要求）。

## 通用字段

所有页面都必须有：

```yaml
---
title: "人类可读标题"
type: concept | entity | source-summary | comparison | synthesis | gap
status: seed | developing | mature | evergreen
sources:
  - "[[raw/source-file.md]]"
related:
  - "[[相关页面]]"
tags:
  - domain-tag
  - type-tag
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## 类型特定字段

### source-summary

```yaml
source_type: article | paper | video | podcast | transcript | data
author: ""
date_published: YYYY-MM-DD
url: ""
confidence: high | medium | low
key_claims:
  - "第一个核心观点"
  - "第二个核心观点"
```

### entity

```yaml
entity_type: person | organization | model | dataset | tool
role: ""
first_mentioned: "[[来源标题]]"
aliases:
  - "别名"
```

### concept

```yaml
complexity: basic | intermediate | advanced
domain: ""
aliases:
  - "替代名称"
  - "缩写"
```

### comparison

```yaml
subjects:
  - "[[对象A]]"
  - "[[对象B]]"
dimensions:
  - "性能"
  - "复杂度"
  - "适用场景"
verdict: "一句话结论"
```

### synthesis

```yaml
scope: "综合分析涵盖的范围"
confidence: high | medium | low
open_questions:
  - "待解决的问题"
```

### gap

```yaml
gap_type: contradiction | missing | outdated | question
severity: critical | warning | info
involves:
  - "[[相关页面]]"
```

## 规则

1. 只用扁平 YAML，不嵌套对象
2. 日期用 `YYYY-MM-DD` 字符串
3. 列表用 `- item` 格式，不用行内 `[a, b, c]`
4. YAML 中的 wikilinks 必须加引号：`"[[Page Name]]"`
5. related 和 sources 用 wikilinks，不用纯 URL
6. 每次编辑内容时更新 `updated` 字段
