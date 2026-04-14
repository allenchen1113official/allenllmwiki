---
title: 正交性（Orthogonality）
type: concept
tags: [software-engineering, design-principle, architecture, coupling]
created: 2026-04-07
updated: 2026-04-07
sources: [pragmatic-programmer]
---

# 正交性（Orthogonality）

## 定義

數學上，兩個向量正交代表它們完全獨立（點積為零）。在軟體設計中：

> **改變組件 A，不應影響組件 B。**

> *"We want to design components that are self-contained: independent, and with a single, well-defined purpose."*
> （中譯：我們希望設計出自給自足的組件：獨立、目的單一且明確。）
> — Hunt & Thomas，The Pragmatic Programmer

## 為什麼重要

- **隔離性**：bug 的影響範圍有限，不會像漣漪一樣擴散
- **可測試性**：獨立的組件更容易單獨測試
- **可替換性**：可以換掉一個組件而不影響其他部分（如換資料庫）
- **生產力**：開發者可以在不理解整個系統的情況下修改局部

## 違反正交性的典型案例

- 資料庫查詢邏輯直接寫在 UI 層
- 業務邏輯依賴特定的資料庫型別
- 兩個模組共享全域狀態（Global State）
- 函式有隱藏的副作用（Side Effects）

## 與其他原則的關係

正交性是系統架構層的原則，與以下概念是同一思想在不同層次的表達：

| 原則 | 層次 |
|------|------|
| [[concepts/single-responsibility-principle]] | 類別/函式層 |
| 正交性 | 模組/組件層 |
| [[concepts/conceptual-integrity]] | 系統整體層 |

## 相關概念

- [[concepts/dry-principle]] — DRY 是知識層的正交性；正交性是組件層的 DRY
- [[concepts/single-responsibility-principle]] — SRP 是正交性在單一類別內的應用
- [[concepts/conceptual-integrity]] — 概念完整性是正交性的高層版本

## 出現在以下來源

- [[sources/pragmatic-programmer]] — 第八章，作為核心架構原則之一
