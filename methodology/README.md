# 方法论说明 · Methodology

SoccerDream AI 的分析方法：为什么按联赛建模、什么是模型分歧、赛后复盘如何对账、「已结算样本」的口径如何定义。本文件与官网方法论枢纽页同源同口径。

How SoccerDream AI works: why models are built per league, what model disagreement means, how post-match reviews reconcile pre-match output, and how "settled samples" are defined. This document mirrors the methodology pages on soccerdreamai.com.

---

## 1. 为什么按联赛建模 · Why league-specialist models

不同联赛是不同的数据环境：进球结构、主客差异、比赛节奏与判罚尺度各不相同。用一个通用模型套全部联赛，等于把这些差异平均掉，学到的只能是「全球平均球队」。

SoccerDream AI 为不同联赛维护各自的专精模型：平台覆盖 **656 个联赛**的比赛数据，其中 **86 个联赛**建有专精模型。每个专精模型只处理自己联赛的历史样本，因此它的判断来自这个联赛自身的规律。

Leagues are different data environments — scoring structure, home/away splits, tempo and officiating all differ. A single global model averages those differences away. SoccerDream AI maintains **86 league-specialist models** across **656 leagues** of coverage; each specialist model trains only on its own league's samples.

## 2. 模型分歧 · Model disagreement

同一场比赛，不同专精模型给出的判断经常不一致。这种不一致不是缺陷，而是信息本身：分歧小，说明多个角度的数据指向同一方向；分歧大，说明这场比赛存在互相矛盾的数据信号，分歧点就是最值得细看的维度。

分歧的三种主要来源：

| 来源 | 说明 |
|---|---|
| 数据权重不同 | 不同模型对近期状态、主客分项、阵容变化的权重不同 |
| 样本窗口不同 | 看近 5 场的模型与看近 20 场的模型，对状态拐点的判断不同 |
| 阵容敏感度不同 | 核心球员缺阵时，不同模型的修正幅度不同 |

平台不把分歧平均成一个「最终答案」：把分歧抹平，等于把这场比赛最重要的信息扔掉。

When specialist models read the same match differently, the disagreement itself is the information: small disagreement means the data points one way; large disagreement flags conflicting signals, and the point of disagreement is the dimension most worth studying. Disagreement mainly comes from differing data weights, differing sample windows, and differing sensitivity to squad changes. We never average disagreement away into a single "final answer".

## 3. 赛后复盘对账 · Post-match review and reconciliation

模型判断不能只在赛前发布、赛后无人核对。每场比赛的复盘流程：

1. **赛前留档**：各专精模型对本场的判断与当时的数据画像一并记录（公开台账条目以 git 提交时间作时间戳）；
2. **赛后逐项对照**：判断与实际赛况逐项比对——哪些被验证、哪些没有、偏差来自哪个数据维度；
3. **沉淀与迭代**：对账结论沉淀回对应联赛的专精模型，作为后续迭代依据；长期对账不达标的模型回炉重练。

Every pre-match model output is recorded with the data profile it was based on, then reconciled item by item after the match: what held up, what did not, and which data dimension caused the deviation. Reconciliation results feed back into the league's specialist model.

## 4. 「已结算样本」的口径 · What counts as a settled sample

平台口径中的 **5.6 万+ 已结算样本**（56,000+ settled samples），指走完「赛前留档 → 比赛完成 → 赛后复盘对账」全流程的比赛场次。没有完成对账的比赛不计入已结算样本；回测（用历史数据事后拟合）产生的数字不计入。这是平台样本口径与一般回测数字的根本区别。

模型与样本数量为动态口径，随样本积累变化，以官网联赛总览页（https://soccerdreamai.com/leagues/）的实时数据为准。

A settled sample is a match that completed the full loop — pre-match output recorded, match played, post-match review reconciled. Backtested figures never count. Totals (86 specialist models, 656 leagues, 56,000+ settled samples) are dynamic; the league overview page on the official site is authoritative.

---

## 合规声明 · Compliance

- 本文件与 SoccerDream AI 平台的全部内容为 AI 数据分析演示，仅供学习交流与数据研究，不构成任何建议，不承诺任何结果。
- 本平台面向 18 岁以上用户。
- Analysis only. Not betting advice. No outcome is guaranteed. 18+
