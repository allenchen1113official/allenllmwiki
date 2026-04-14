---
title: 可判定性（Decidability）與停機問題
type: concept
tags: [theory, computability, halting-problem, undecidability]
created: 2026-04-07
updated: 2026-04-07
sources: [theory-of-computation]
---

# 可判定性（Decidability）與停機問題

## 定義

一個問題是「可判定的（Decidable）」，若存在一個圖靈機能對每個輸入都在有限步驟內給出「是」或「否」的回答。**停機問題（Halting Problem）**是最著名的不可判定問題：不存在任何演算法能判斷「任意程式 P 在輸入 I 上是否會停止」。

## 詳細說明

### 停機問題的證明（對角線論證）

Turing 在 1936 年的證明是 CS 史上最優雅的論證之一：

**假設**：存在程式 `HALT(P, I)` 能判斷程式 P 在輸入 I 上是否停止。

**建構矛盾**：定義程式 `TROUBLE(P)`：
```
def TROUBLE(P):
    if HALT(P, P) == "停止":
        loop forever  # 無限迴圈
    else:
        return  # 停止
```

**問**：`TROUBLE(TROUBLE)` 會停止嗎？
- 若停止 → `HALT(TROUBLE, TROUBLE)` 返回「停止」→ `TROUBLE(TROUBLE)` 無限迴圈 → 矛盾
- 若不停止 → `HALT(TROUBLE, TROUBLE)` 返回「不停止」→ `TROUBLE(TROUBLE)` 停止 → 矛盾

無論如何都矛盾，故假設不成立：`HALT` 不存在。∎

### 不可判定性的意義

這個結果的深刻之處：

1. **這不是技術限制**：不是「目前的電腦太慢」，而是「不存在任何演算法」，不論計算資源多充裕。
2. **無法一般化**：你不能寫一個「通用程式分析器」來判斷任意程式的行為，這是數學上已被證明的。
3. **工程影響**：靜態分析工具（如型別檢查器、linter）能發現的問題，都是停機問題的「保守近似」——它們寧可產生假警報（誤報），也不能遺漏真正的錯誤。

### 可判定 vs. 不可判定的邊界

| 問題 | 狀態 |
|------|------|
| 某 DFA 是否接受某字串 | 可判定 |
| 某 CFG 是否能生成某字串 | 可判定 |
| 某圖靈機是否停止 | **不可判定** |
| 某圖靈機是否接受至少一個輸入 | **不可判定** |
| 兩個 CFG 是否等價 | **不可判定** |

### Rice 定理

所有關於圖靈機**行為**（而非機器本身結構）的非平凡性質都是不可判定的。

這是停機問題的強化版：無法一般性地判斷「某程式是否計算某特定函式」、「某程式是否有 bug」、「某程式是否安全」。

## 相關概念

- [[concepts/turing-machine]] — 可判定性定義在圖靈機模型上
- [[concepts/np-completeness]] — 可判定問題中進一步按效率分類
- [[concepts/automata-theory]] — 正則語言和 CFL 的成員問題都是可判定的

## 出現在以下來源

- [[sources/theory-of-computation]] — 第四、五章：Decidability, Reducibility

## 演進與矛盾

- **哥德爾不完備定理的關係**：Gödel 的不完備定理（1931）和 Turing 的停機問題不可判定性（1936）是同一時期出現的，揭示了數學和計算兩個領域各自的根本限制，被視為「20 世紀最深刻的智識成就」
- **實際工程中的近似**：SAT 求解器、模型檢查器、程式驗證工具，都是在停機問題邊界附近工作的實用近似解
