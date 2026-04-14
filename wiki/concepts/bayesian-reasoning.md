---
title: 貝葉斯推論（Bayesian Reasoning）
type: concept
tags: [ai, probability, uncertainty, inference, bayes]
created: 2026-04-07
updated: 2026-04-07
sources: [ai-modern-approach]
---

# 貝葉斯推論（Bayesian Reasoning）

## 定義

在不確定性下，依據**先驗知識**與**新觀察**，更新對世界狀態的信念（Belief）：

```
P(H|E) = P(E|H) · P(H) / P(E)
```

- P(H)：先驗機率（Prior）：觀察前對假設 H 的信念
- P(E|H)：似然（Likelihood）：假設 H 成立時觀察到 E 的機率
- P(H|E)：後驗機率（Posterior）：觀察 E 後對假設 H 的更新信念

## 為何 AI 需要貝葉斯推論

理性代理人在**部分可觀察環境**下，無法確定世界的真實狀態，必須維護對狀態的**機率分佈**，而非單一確定值。

古典邏輯（True/False）在不確定性下失效；機率論是其自然延伸。

## 關鍵結構

**貝葉斯網路（Bayesian Networks）**：
- 有向無環圖（DAG），節點代表隨機變數，邊代表條件依賴關係
- 允許高效表示和推論複雜的聯合機率分佈
- 應用：醫療診斷（症狀 → 疾病）、故障診斷、自動駕駛感知

**隱馬可夫模型（Hidden Markov Models, HMM）**：
- 處理時間序列中的不確定狀態
- 應用：語音識別、自然語言處理（早期）

**動態貝葉斯網路（Dynamic Bayesian Networks）**：
- HMM 的泛化，處理多維度的時序不確定性
- 卡曼濾波器（Kalman Filter）是其特例，用於機器人定位

## 貝葉斯 vs. 頻率主義（Frequentist）

| | 貝葉斯 | 頻率主義 |
|---|---|---|
| 機率的含義 | 信念的程度 | 長期頻率 |
| 先驗知識 | 明確納入 | 不使用 |
| 適用場景 | 小樣本、有先驗 | 大量數據 |
| AI 使用 | 廣泛（不確定推論）| 也廣泛（ML 訓練） |

## 相關概念

- [[concepts/rational-agent]] — 貝葉斯推論是部分可觀察環境下理性代理人的核心工具
- [[concepts/reinforcement-learning]] — RL 的模型學習（Model-Based RL）使用貝葉斯更新
- [[concepts/dynamic-programming]] — 隱馬可夫模型的解碼（Viterbi）和前向演算法是 DP 的應用

## 出現在以下來源

- [[sources/ai-modern-approach]] — 第十二至十五章，不確定性推論的完整框架
