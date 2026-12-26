# 公开复盘台账 · Public Review Ledger

本目录存放 SoccerDream AI 的公开赛后复盘台账，按 `YYYY/MM/DD/` 日期目录归档。

This directory holds SoccerDream AI's public post-match review ledger, archived by date under `YYYY/MM/DD/`.

## 运作方式 · How it works

1. **赛前固化**：重点场次开赛前，将各联赛专精模型对本场的判断与分歧点按 `templates/model-disagreement-review-template.md` 写入台账并提交本仓库——git 提交时间即公开时间戳，赛后不可修改赛前记录。
2. **赛后对账**：比赛结束后在同一条目下续写对账部分：哪些判断被赛况验证、哪些没有、偏差来自哪个数据维度。
3. **沉淀样本**：完成对账的场次计入「已结算样本」（口径见 `methodology/README.md` 第 4 节）。

Pre-match model output is committed before kick-off (the git timestamp is the public record) and reconciled item by item after the match. Reconciled matches count as settled samples.

## 状态 · Status

台账自仓库建立之日起持续更新；本文件为目录说明，首批条目随平台产出节奏陆续入仓。

The ledger is updated on an ongoing basis from the repository's creation; entries are added as the platform's review workflow produces them.

> 本台账内容为 AI 数据分析演示，仅供学习交流与数据研究，不构成任何建议，不承诺任何结果。本平台面向 18 岁以上用户。
> Analysis only. Not betting advice. No outcome is guaranteed. 18+
