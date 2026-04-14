---
title: 抽象（Abstraction）
type: concept
tags: [cs-fundamentals, sicp, design, complexity-management]
created: 2026-04-07
updated: 2026-04-07
sources: [sicp, clean-code, pragmatic-programmer, clrs, ai-modern-approach]
---

# 抽象（Abstraction）

## 定義

抽象是「隱藏不必要的細節，只暴露必要的介面」的過程。抽象讓工程師能在更高的層次上思考，而不需要同時掌握所有底層細節。

## 詳細說明

### SICP 的三層抽象

SICP 將抽象分為三個遞增的層次：

1. **程序抽象（Procedural Abstraction）**：把一系列步驟封裝成「過程（procedure）」，給它一個名字，就可以反覆使用而不需重新思考步驟。`(define (square x) (* x x))` 之後，你只需要思考「平方」而非「乘法」。

2. **資料抽象（Data Abstraction）**：定義資料的「建構子（constructor）」和「選擇子（selector）」，讓使用者不需知道內部表示。例如有理數可以用不同的內部結構表示，但外部介面不變。

3. **語言抽象（Metalinguistic Abstraction）**：當現有語言無法清晰表達某類問題，就設計一個新語言（DSL 或完整語言），讓問題在新語言中變得自然。→ [[concepts/metalinguistic-abstraction]]

### 抽象的代價：洩漏的抽象定律

Joel Spolsky 提出的「洩漏的抽象定律（Law of Leaky Abstractions）」：所有重要的抽象都有漏洞。TCP 提供可靠傳輸的抽象，但網路斷線時你仍需要處理底層細節。抽象讓你能夠處理複雜性，但不能讓你無視複雜性。

### 跨層次的抽象梯子

```
應用程式（應用邏輯）
    ↓ 抽象
作業系統（系統調用）
    ↓ 抽象
硬體（指令集）
    ↓ 抽象
電路（邏輯閘）
    ↓ 抽象
物理（電子行為）
```

每一層只需要與鄰層溝通，這是 TCP/IP 分層設計（→[[concepts/osi-model]]）和 SICP 程序抽象共享的同一哲學。

## 相關概念

- [[concepts/orthogonality]] — 抽象 + 正交性 = 模組化設計的兩個維度
- [[concepts/metalinguistic-abstraction]] — 抽象的最高層次：設計新語言
- [[concepts/single-responsibility-principle]] — SRP 是抽象邊界的設計原則
- [[concepts/dry-principle]] — DRY 原則的實現依賴良好的抽象
- [[concepts/osi-model]] — 網路協議分層是抽象在工業規模的應用

## 出現在以下來源

- [[sources/sicp]] — 全書的核心主題，三層抽象理論的提出者
- [[sources/clean-code]] — 函式的「做一件事」是程序抽象的工程實踐
- [[sources/pragmatic-programmer]] — DRY 原則要求在正確的抽象層級消除重複
- [[sources/clrs]] — 資料結構（堆、圖、樹）是資料抽象的具體實現
- [[sources/ai-modern-approach]] — 代理人架構是 AI 系統的抽象模型

## 演進與矛盾

- **過度抽象的危險**：過早抽象（premature abstraction）和過早最佳化一樣有害。SICP 強調抽象應隨需求演進，而非預先設計。
- **抽象 vs. 效能**：CLRS 中演算法的效率分析要求工程師「看穿」抽象，理解底層操作成本。高層抽象讓程式更易讀，但可能隱藏效能問題。
