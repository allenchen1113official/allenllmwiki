---
title: 曳光彈（Tracer Bullets）
type: concept
tags: [software-engineering, development-strategy, iterative, prototyping]
created: 2026-04-07
updated: 2026-04-07
sources: [pragmatic-programmer]
---

# 曳光彈（Tracer Bullets）

## 定義

軍事上，曳光彈在飛行中發光，讓射手能即時看到彈道並調整瞄準。Hunt & Thomas 借用這個比喻：

**在軟體開發中，先快速建立一條從輸入到輸出的完整但精簡路徑，讓整個系統真實運行起來，再逐步填充功能。**

## 曳光彈 vs. 原型（Prototype）的關鍵差別

| | 曳光彈 | 原型 |
|---|---|---|
| 目的 | 找到真實路徑 | 探索特定風險 |
| 程式碼 | **保留**（是真正的產品程式碼） | **丟棄** |
| 完整度 | 端到端的精簡版 | 局部但完整的模擬 |
| 展示 | 可以讓使用者試用 | 展示概念 |

## 為什麼有效

- 需求往往在使用者看到可運行的東西後才變得清晰
- 避免「完整規格後再實作」的瀑布陷阱
- 早期發現整合問題（組件都能單獨運行，但整合往往是最大的雷）
- 給團隊可見的進度感

## 相關概念

- [[concepts/dry-principle]] — 曳光彈路徑建立後，後續功能的加入應遵守 DRY
- [[concepts/orthogonality]] — 好的曳光彈設計預設了正交的組件邊界

## 出現在以下來源

- [[sources/pragmatic-programmer]] — 第十章，作為迭代開發的核心策略
