---
title: 混淆矩陣（Confusion Matrix）
type: concept
tags: [machine-learning, data-science, model-evaluation, classification]
created: 2026-04-07
updated: 2026-04-07
sources: [data-science-for-business]
---

# 混淆矩陣（Confusion Matrix）

## 定義

混淆矩陣是評估分類模型效能的工具，將預測結果分為真陽性（TP）、假陽性（FP）、真陰性（TN）、假陰性（FN）四格，並從中導出精確率、召回率等指標。

## 詳細說明

*待補全*

```
                  實際 Positive    實際 Negative
預測 Positive         TP               FP
預測 Negative         FN               TN
```

Provost & Fawcett 的關鍵貢獻：混淆矩陣的每格應填入**商業成本**，而非只是次數。

- 誤診（FN）可能致命 vs. 誤報（FP）只是多做一次測試——成本不對稱
- 垃圾郵件分類：FP（誤刪重要郵件）的代價 >> FN（漏過垃圾郵件）的代價

## 相關概念

- [[concepts/data-analytic-thinking]] — 期望值框架的評估工具
- [[concepts/overfitting]] — 需要在驗證集上評估混淆矩陣，而非訓練集

## 出現在以下來源

- [[sources/data-science-for-business]] — 第七章：Decision Analytic Thinking
