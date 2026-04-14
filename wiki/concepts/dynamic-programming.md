---
title: 動態規劃（Dynamic Programming）
type: concept
tags: [algorithms, design-paradigm, optimization, memoization]
created: 2026-04-07
updated: 2026-04-07
sources: [clrs]
---

# 動態規劃（Dynamic Programming）

## 定義

> *"Dynamic programming applies when the subproblems overlap—that is, when subproblems share subsubproblems."*
> （中譯：動態規劃適用於子問題有重疊的情況——也就是子問題共享更小的子子問題。）
> — CLRS 第四版，第 14 章

解決**有重疊子問題的最佳化問題**，核心策略：**每個子問題只解一次，將解儲存起來**，避免重複計算。

（「Programming」在此指**表格填充法**，不是寫程式。）

## 兩個必要條件

一個問題適合用 DP 解，須同時滿足：

1. **最佳子結構（Optimal Substructure）**：原問題的最佳解，包含子問題的最佳解
   - 例：最短路徑的子路徑也是最短路徑 ✓
   - 反例：最長簡單路徑沒有最佳子結構（是 NP 完全問題）

2. **重疊子問題（Overlapping Subproblems）**：遞迴展開時，相同子問題反覆出現
   - 若子問題完全不重疊 → 用[[concepts/divide-and-conquer]]更合適

## 兩種實作方式

| 方式 | 別名 | 說明 |
|------|------|------|
| **由上至下（Top-Down）** | 記憶化遞迴（Memoization） | 遞迴 + 快取，只在需要時計算 |
| **由下至上（Bottom-Up）** | 表格填充（Tabulation） | 按子問題大小順序填表，無遞迴開銷 |

## 經典問題

| 問題 | 複雜度 | 核心子問題 |
|------|--------|-----------|
| 最長公共子序列（LCS）| Θ(mn) | c[i,j] = 兩序列前 i、j 個字元的 LCS 長度 |
| 鋼棒切割（Rod Cutting）| Θ(n²) | r(i) = 長度 i 的鋼棒最大收益 |
| 矩陣連乘（Matrix Chain）| Θ(n³) | m[i,j] = 矩陣 i 到 j 連乘的最小乘法數 |
| 0/1 背包問題 | Θ(nW) | dp[i][w] = 前 i 件物品在容量 w 下的最大價值 |

## 與 AI/機器學習的關聯

強化學習（Reinforcement Learning）的 Bellman 方程本質上是動態規劃：
- 狀態值函數 V(s) 的更新公式是 DP 遞迴的連續版本
- Q-learning 是動態規劃在未知環境下的近似版本

→ 預期在 [[sources/ai-modern-approach]] 收錄後深入探討。

## 相關概念

- [[concepts/divide-and-conquer]] — 子問題不重疊時的替代方案
- [[concepts/greedy-algorithms]] — 不需要考慮所有子問題，只選當前最優
- [[concepts/np-completeness]] — 某些看似 DP 的問題（最長簡單路徑）是 NP 完全的
- [[concepts/asymptotic-notation]] — 分析 DP 複雜度的工具

## 出現在以下來源

- [[sources/clrs]] — 第十四章，核心設計典範之一，含完整正確性證明
