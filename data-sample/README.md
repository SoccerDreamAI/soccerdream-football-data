# 公开数据样本说明 · Public Data Sample Specification

一场比赛在 SoccerDream AI 上的「完整数据画像」由哪些字段组成：字段名、含义、来源类型与更新口径。本目录同时提供字段结构示例文件 `sample-schema.csv`——其中只含字段定义与**明显的示例值**（example_value 列），不含任何真实用户数据与真实比赛结论。

The fields that make up a complete match data profile on SoccerDream AI: names, meanings, source types and update timing. `sample-schema.csv` contains field definitions and clearly-marked example values only — no real user data and no real match conclusions.

## 字段分组 · Field groups

| 分组 | 内容 |
|---|---|
| 比赛标识 | 比赛 ID、联赛、开赛时间、主客队 |
| 基本面数据 | 双方近期战绩、主客场分项表现、历史交锋样本（附样本量与时间窗） |
| 阵容信息 | 伤停、停赛与阵容变化（来源为公开报道，标注出处类型） |
| 赛程与体能 | 近期比赛密度、休息天数、连续客场标记 |
| 模型判断 | 各联赛专精模型对本场的独立判断与分歧标注（判断维度、分歧点） |
| 赛后复盘 | 实际赛况、逐项对账结果、偏差归因、是否计入已结算样本 |

## 口径说明 · Conventions

- **时间**：一律 UTC 存储，展示时标注时区。
- **缺项**：数据缺失时字段显式置空并在 `missing_fields` 中列明，不用推测值填充。
- **样本**：历史交锋等样本类字段必须同时给出样本场次与时间范围，样本不足时在 `sample_note` 中明示。
- **已结算**：`settled` 为 true 当且仅当该场已完成赛后复盘对账（口径见 `methodology/README.md` 第 4 节）。

## 获取与许可 · Access and license

- 本说明与结构示例：CC BY 4.0；样本数据文件：CC BY-NC 4.0（见仓库根目录 LICENSE）。
- 引用时请注明来源 SoccerDream AI（soccerdreamai.com）并附链接。

## 合规声明 · Compliance

本目录内容为 AI 数据分析演示，仅供学习交流与数据研究，不构成任何建议，不承诺任何结果。本平台面向 18 岁以上用户。Analysis only. Not betting advice. No outcome is guaranteed. 18+
