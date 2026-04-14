---
title: 童子軍規則（The Boy Scout Rule）
type: concept
tags: [software-engineering, refactoring, code-quality, incremental-improvement]
created: 2026-04-07
updated: 2026-04-07
sources: [clean-code]
---

# 童子軍規則（The Boy Scout Rule）

## 定義

> *"Leave the campground cleaner than you found it."*
> （中譯：讓你離開時的營地比你到達時更乾淨。）
> — Robert C. Martin，Clean Code，第一章

套用到程式碼：**每次碰到一段程式碼，就讓它比你看到時稍微更好一點**。

## 實際操作

不需要大規模重構。每次觸碰都做一點小事：
- 改善一個變數名（從 `d` 到 `daysSinceCreation`）
- 拆出一個太長的函式
- 移除一段重複的邏輯
- 刪除一段無用的注解
- 補上一個缺失的測試

## 為什麼有效

大重構（Big Bang Refactoring）幾乎總是失敗：風險高、耗時長、需要凍結開發。童子軍規則讓改善**持續且增量**，成本分散在每次日常工作中。

## 與破窗理論的關係

[[concepts/broken-windows-theory]] 描述腐化的機制；童子軍規則是**主動對抗腐化的操作策略**。兩者是一體兩面：不修破窗 → 腐化；每次修一點破窗 → 持續改善。

## 邊界

- **不是藉口過度重構**：童子軍規則是「稍微更好」，不是「趁機大改」
- **需要測試保護**：沒有測試的情況下重構有風險，童子軍規則的前提是有測試覆蓋
- **時間壓力下的取捨**：趕 deadline 時是否仍能遵守？Martin 的立場是：讓程式碼更乾淨**本身就是讓你更快**，而不是拖慢你

## 相關概念

- [[concepts/broken-windows-theory]] — 童子軍規則的反面：破窗導致腐化
- [[concepts/technical-debt]] — 童子軍規則是還技術債的日常機制
- [[concepts/single-responsibility-principle]] — 拆分過長函式的設計依據

## 出現在以下來源

- [[sources/clean-code]] — 第一章，作為全書的行動號召
