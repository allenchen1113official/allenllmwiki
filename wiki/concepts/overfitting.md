---
title: 過擬合（Overfitting）
type: concept
tags: [machine-learning, data-science, generalization, model-evaluation]
created: 2026-04-07
updated: 2026-04-07
sources: [data-science-for-business, ai-modern-approach]
---

# 過擬合（Overfitting）

## 定義

過擬合是指模型「學習了訓練資料的噪音，而非底層規律」，導致在訓練集上表現優秀，但在新資料（測試集、生產環境）上表現不佳。

## 詳細說明

### 視覺化理解

假設我們要預測房價，訓練資料有 10 筆：

```
複雜模型（過擬合）：完美穿過每個訓練點，但在新資料上誤差極大
簡單模型（適當）：不完全擬合訓練點，但捕捉了趨勢，新資料表現好
```

複雜模型「記住」了訓練資料，而非「學習」了規律。

### 偏差-變異數取捨（Bias-Variance Tradeoff）

這是過擬合問題的數學本質：

- **高偏差（High Bias）**：模型太簡單，無法捕捉真實規律（欠擬合 Underfitting）
- **高變異（High Variance）**：模型太複雜，對訓練資料中的噪音過度敏感（過擬合 Overfitting）
- **目標**：找到偏差與變異的平衡點——在新資料上期望誤差最小的模型

| | 訓練誤差 | 測試誤差 |
|--|---------|---------|
| 欠擬合 | 高 | 高 |
| 適當 | 低 | 低 |
| 過擬合 | 非常低 | 高 |

### 避免過擬合的方法

1. **更多資料**：噪音是固定的，資料量增加後，規律信號的比例提升
2. **正則化（Regularization）**：L1（Lasso）、L2（Ridge）在損失函式加入懲罰項，抑制模型複雜度
3. **早停（Early Stopping）**：訓練期間監控驗證集誤差，一旦開始上升就停止訓練
4. **交叉驗證（Cross-Validation）**：用多組訓練/驗證集分割，評估模型的泛化能力
5. **Dropout**（深度學習）：訓練時隨機關閉部分神經元，強迫模型學習更魯棒的特徵

### 資料洩漏（Data Leakage）：一種隱性過擬合

使用了「預測時無法取得的資訊」訓練模型，會造成虛假的高準確率：

> 案例：預測患者是否需要手術，若訓練資料包含了「手術後的復原指標」，模型準確率極高——但在實際應用時，這些指標尚不存在。

資料洩漏是最常見、最難發現的錯誤之一。

## 相關概念

- [[concepts/data-analytic-thinking]] — 問題定義正確，才能正確評估過擬合風險
- [[concepts/reinforcement-learning]] — RL 的 exploration-exploitation 取捨有類似的泛化問題
- [[concepts/bayesian-reasoning]] — 貝葉斯方法透過先驗分布實現正則化效果

## 出現在以下來源

- [[sources/data-science-for-business]] — 第五章：Overfitting and Its Avoidance，核心章節
- [[sources/ai-modern-approach]] — 第十九章（學習）：討論模型選擇與複雜度控制

## 演進與矛盾

- **深度學習的「雙重下降（Double Descent）」**：2019 年的研究發現，極度過參數化的神經網路（參數遠多於訓練樣本）反而可能避免過擬合——傳統的偏差-變異數理論在此出現例外
- **LLM 的湧現能力（Emergent Capabilities）**：超大規模模型展現了在小規模模型上看不到的能力，挑戰了「更大 = 更容易過擬合」的直覺
