---
title: NP 完全性（NP-Completeness）
type: concept
tags: [algorithms, complexity-theory, computability, theory]
created: 2026-04-07
updated: 2026-04-07
sources: [clrs]
---

# NP 完全性（NP-Completeness）

## 核心問題

> **P = NP？** — 電腦科學最大的未解問題。

「能快速**驗證**答案」的問題，是否也都能快速**找到**答案？

## 複雜度類別

| 類別 | 定義 | 例子 |
|------|------|------|
| **P** | 可在**多項式時間內解決**（O(n^k)）| 排序、最短路徑、MST |
| **NP** | 可在**多項式時間內驗證**解的正確性 | 旅行商、SAT、背包問題 |
| **NP 完全（NPC）** | NP 中最難的；所有 NP 問題都可在多項式時間內**歸約**到它 | SAT、TSP、頂點覆蓋 |
| **NP 困難（NP-Hard）** | 至少和 NPC 一樣難，但不一定在 NP 中 | 停機問題 |

**重要關係**：P ⊆ NP；是否 P = NP 未知（幾乎所有人相信 P ≠ NP）。

## 工程師的實用理解

當你遇到一個問題，要判斷：

1. **問題是否在 P 中**：有已知多項式演算法 → 直接用
2. **問題是否是 NPC**：已知它是 → **停止尋找精確的多項式演算法**
3. **應對 NPC 的策略**：
   - **近似演算法（Approximation）**：找保證在最優解 k 倍以內的解
   - **啟發式（Heuristic）**：不保證品質，但實務上夠好
   - **特殊情況**：問題的某些限制版本可能在 P 中

## NPC 的辨識工具：歸約（Reduction）

要證明問題 B 是 NPC：
1. 選一個**已知 NPC 問題 A**
2. 證明 A 可在多項式時間內**歸約到 B**（A ≤p B）
3. 這意味著「若 B 可快速解，則 A 也可快速解」

第一個被證明是 NPC 的問題：**SAT（布林可滿足性問題）**（Cook-Levin 定理，1971）。

## 著名 NPC 問題

- 旅行商問題（TSP）：找最短的哈密頓迴路
- 背包問題（0/1 Knapsack）：在容量限制下最大化價值
- 頂點覆蓋（Vertex Cover）：找最小的頂點集合覆蓋所有邊
- 子集總和（Subset Sum）：找子集使總和等於目標值

## 與其他概念的關聯

- [[concepts/dynamic-programming]] — DP 解決 NPC 的特殊情況（偽多項式，如背包問題）
- [[concepts/greedy-algorithms]] — 貪婪近似演算法常用於 NPC 問題
- [[concepts/no-silver-bullet]] — NPC 是 Brooks「本質困難」的數學版本：某些問題天生就是難的

## 出現在以下來源

- [[sources/clrs]] — 第三十四章，完整的 NP 完全性理論與歸約方法
