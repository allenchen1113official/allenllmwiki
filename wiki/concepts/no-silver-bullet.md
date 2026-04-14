---
title: 沒有銀彈（No Silver Bullet）
type: concept
tags: [software-engineering, complexity, productivity]
created: 2026-04-06
updated: 2026-04-06
sources: [mythical-man-month]
---

# 沒有銀彈（No Silver Bullet）

## 定義

Brooks 在 1986 年的論文中主張：**在未來十年內，不會有任何單一技術突破能讓軟體開發生產力提升一個數量級（10倍）。**

## 兩種困難的區分

### 本質困難（Essential Difficulties）
軟體**天生**就有的困難，無法被工具消除：
- **複雜性（Complexity）**：軟體狀態空間龐大，無法簡化
- **一致性（Conformity）**：軟體必須配合真實世界的任意性（法規、人類行為、硬體限制）
- **可變性（Changeability）**：成功的軟體不斷被要求修改
- **不可見性（Invisibility）**：軟體沒有幾何形狀，無法視覺化

### 意外困難（Accidental Difficulties）
因**工具、語言、環境**造成的困難，可被改善：
- 低階語言、記憶體管理、編譯速度慢
- 這些已被高階語言、GC、IDE 大幅改善

## 為什麼沒有銀彈

意外困難已幾乎被解決殆盡。剩下的都是本質困難，而這些困難**無法被工具取消，只能被管理**。

## 現代討論：AI 是銀彈嗎？

LLM 輔助程式設計（GitHub Copilot、Claude Code 等）顯著降低了**意外困難**（樣板程式碼、API 查詢），但本質困難依然存在：
- 需求還是需要人類思考
- 系統設計的概念完整性依然需要人主導
- 可變性和複雜性問題 AI 無法代替思考

> 這是一個值得深探的開放問題，見 [[queries/]] 中的相關歸檔。

## 相關概念

- [[concepts/brooks-law]] — 同出自 Brooks 的系列洞見
- [[concepts/conceptual-integrity]] — 本質困難中複雜性管理的核心工具

## 出現在以下來源

- [[sources/mythical-man-month]] — 20 週年版收錄的 1986 論文
