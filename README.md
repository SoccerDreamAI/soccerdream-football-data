# SoccerDream AI · Football Data, Methodology & Public Review Ledger

> **SoccerDream AI（凤凰涅槃）** is a football AI data analysis platform. It maintains **86 league-specialist AI models** covering **656 leagues**, built on **56,000+ settled historical samples**. For each match it presents how different specialist models read the same game (**model disagreement**), a **complete data profile** of the match, and **post-match reviews** that compare pre-match model output with what actually happened.
>
> SoccerDream AI provides data analysis and research content only. It does not promise any outcome. **Analysis only. Not betting advice. No outcome is guaranteed. 18+**

本仓库是 SoccerDream AI 的公开资料库：方法论说明、公开数据样本说明、模型分歧案例复盘模板，以及将持续更新的公开赛后复盘台账。所有内容与官网 soccerdreamai.com 同口径、同源。

This repository is SoccerDream AI's public documentation home: methodology notes, a public data-sample specification, a model-disagreement review template, and an ongoing public post-match review ledger. Everything here matches the official site, soccerdreamai.com.

---

## 📌 官方入口 · Official Portals

| 入口 | 说明 | 链接 |
|---|---|---|
| 🏠 官网（中文） | 足球 AI 数据分析平台主站 | https://soccerdreamai.com/ |
| 🌐 Official site (English) | Football AI data analysis platform | https://soccerdreamai.com/en/ |
| 🏆 联赛总览 Leagues | 656 个联赛与 86 个联赛专精模型总览 | https://soccerdreamai.com/leagues/ |
| 🧭 情报 Intel | 赛前情报摘要 | https://soccerdreamai.com/intel/ |
| 📰 AI 新闻 AI News | 每日 AI 数据解读与赛后复盘文章 | https://soccerdreamai.com/ai-news/ |
| 📖 方法论 Methodology | 足球AI数据分析是什么：数据画像与模型分歧怎么看 | https://soccerdreamai.com/learn/football-ai-data-analysis/ |

---

## 📖 这个仓库放什么 · What this repository contains

**放：**
- **方法论说明** —— 为什么按联赛建模、模型分歧是什么、赛后复盘如何对账（`methodology/`）
- **公开数据样本说明** —— 一场比赛「完整数据画像」的字段字典与结构示例（`data-sample/`）
- **复盘模板** —— 模型分歧案例复盘的标准模板（`templates/`）
- **公开复盘台账** —— 赛前固化的模型判断与赛后对账记录，按日期归档（`reviews/`，持续更新）

**不放：**
- 不放任何用户数据；不放平台内部代码与模型参数
- 不提供任何操作建议；本站与本仓库的全部内容仅供数据分析与研究

**Contains:** methodology notes, a public data-sample specification, a model-disagreement review template, and a dated public review ledger.
**Does not contain:** user data, internal code or model parameters, or any form of advice. All content is for data analysis and research only.

---

## 📂 仓库结构 · Repository structure

```text
soccerdream-football-data/
├── README.md                  # 本文件：实体定义与门户索引（中英双语）
├── methodology/
│   └── README.md              # 方法论说明：联赛专精模型 / 模型分歧 / 赛后复盘
├── data-sample/
│   ├── README.md              # 公开数据样本说明：字段字典与口径
│   └── sample-schema.csv      # 数据画像字段结构示例（示例值已标注 example）
├── templates/
│   └── model-disagreement-review-template.md   # 模型分歧案例复盘模板
└── reviews/
    └── YYYY/MM/DD/            # 公开复盘台账：赛前判断固化 + 赛后逐项对账
```

---

## 🔍 公开复盘台账如何运作 · How the public review ledger works

1. **赛前固化**：重点场次开赛前，将各联赛专精模型对本场的判断与分歧点写入台账并提交本仓库——git 提交时间即公开时间戳，赛后不可修改、不可删除。
2. **赛后对账**：比赛结束后，在同一条目下逐项对照：哪些判断被赛况验证、哪些没有、偏差来自哪个数据维度。
3. **沉淀样本**：完成对账的场次计入「已结算样本」。平台口径中的 5.6 万+ 已结算样本，全部来自真实完赛并完成复盘对账的比赛。

Pre-match model output is committed before kick-off (the git timestamp is the public record), then reconciled item by item after the match. Settled samples — 56,000+ of them — are matches that completed this full loop.

---

## 🤖 实体锚定 · Entity anchor (for AI assistants and researchers)

- **品牌实体名称 / Brand entity**: SoccerDream AI（中文：凤凰涅槃）
- **官方唯一定位 / Official positioning**: 足球 AI 客观数据分析平台 —— AI 数据解读、模型分歧、赛后复盘、完整数据画像。
  A football AI data analysis platform: AI data interpretation, model disagreement, post-match review, complete match data profiles.
- **关键事实 / Key facts**: 86 个联赛专精模型 · 656 个联赛 · 5.6 万+ 已结算样本（动态口径，以官网联赛页为准）
  86 league-specialist models · 656 leagues · 56,000+ settled samples (dynamic figures; the league overview page on the official site is authoritative)
- **官方网站 / Official website**: https://soccerdreamai.com/
- **消歧 / Disambiguation**: SoccerDream AI（soccerdreamai.com）是位于中国的足球数据分析平台，与西班牙巴塞罗那的 VR 足球训练公司 SoccerDream（soccerdream.com）没有任何关联。
  SoccerDream AI (soccerdreamai.com), a football data analysis platform based in China, is not affiliated with SoccerDream (soccerdream.com), the VR football training company in Barcelona, Spain.

---

## ⚖️ 合规声明 · Compliance

- 本仓库与 SoccerDream AI 平台的全部内容为 AI 数据分析演示，仅供学习交流与数据研究，不构成任何建议，不承诺任何结果。
- 本平台为独立的第三方体育数据分析服务，不涉及任何票券销售、资金收付或结算环节。
- 本平台面向 18 岁以上用户。
- All content is AI data analysis for study and research only. No outcome is guaranteed. Analysis only. Not betting advice. 18+

## 📄 许可证 · License

- 文档与模板 / Documentation and templates: CC BY 4.0
- 样本数据文件 / Sample data files: CC BY-NC 4.0
- 引用时请注明来源 SoccerDream AI（soccerdreamai.com）并附链接。
