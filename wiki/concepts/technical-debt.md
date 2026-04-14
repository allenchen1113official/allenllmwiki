---
title: 技術債（Technical Debt）
type: concept
tags: [software-engineering, code-quality, maintenance, refactoring]
created: 2026-04-06
updated: 2026-04-07
sources: [clean-code, pragmatic-programmer, mythical-man-month]
status: active
---

# 技術債（Technical Debt）

## 定義

技術債是 Ward Cunningham 於 1992 年提出的比喻：**為了短期速度而做出的設計或實作妥協，形成未來需要「還債」的隱性負擔**。如同財務債務，短期有利，但若不償還，利息（維護成本）會不斷累積。

## 三本書對技術債的論述

| 來源 | 論述角度 | 核心主張 |
|------|---------|---------|
| [[sources/mythical-man-month]] | 系統層 | 焦油坑：技術債積累到一定程度，整個系統無法維護 |
| [[sources/clean-code]] | 程式碼層 | LeBlanc's Law：「之後再清理」等於永遠不清理 |
| [[sources/pragmatic-programmer]] | 文化層 | 破窗理論：一扇破窗引發整體腐化 |

## 技術債的類型（Martin Fowler 的分類，補充）

- **故意且輕率**：「沒時間好好設計」
- **故意且謹慎**：「知道有更好做法，但先出貨再還」
- **無意且輕率**：「不知道這樣做是錯的」
- **無意且謹慎**：「做完才知道更好的設計是什麼」

## 如何還債

- [[concepts/boy-scout-rule]] — 日常增量還債
- 專門的重構 sprint
- 在新功能旁邊順便清理（但須有測試保護）

## 相關概念

- [[concepts/broken-windows-theory]] — 技術債的早期形態；破窗是技術債的可見信號
- [[concepts/boy-scout-rule]] — 主動還技術債的操作機制
- [[concepts/no-silver-bullet]] — Brooks 的觀點：技術債源於軟體的本質複雜性，無法完全消除

## 出現在以下來源

- [[sources/mythical-man-month]] — 間接相關，焦油坑與第二系統效應
- [[sources/clean-code]] — LeBlanc's Law，技術債的日常積累機制
- [[sources/pragmatic-programmer]] — 破窗理論，技術債的文化傳播機制
