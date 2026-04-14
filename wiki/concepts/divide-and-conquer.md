---
title: 分治法（Divide and Conquer）
type: concept
tags: [algorithms, design-paradigm, recursion]
created: 2026-04-07
updated: 2026-04-07
sources: [clrs]
---

# 分治法（Divide and Conquer）

## 定義

將問題分解為**不重疊的子問題**，遞迴解決，再合併子問題的解。

三步驟：
1. **Divide**：將問題拆成更小的相同形式子問題
2. **Conquer**：遞迴解決子問題（base case 直接求解）
3. **Combine**：合併子問題的解，得到原問題的解

## 典型演算法

| 演算法 | 複雜度 | 說明 |
|--------|--------|------|
| 合併排序（Merge Sort）| Θ(n log n) | 最經典的分治例子 |
| 快速排序（Quicksort）| O(n log n) 平均 | 原地分治，實務上常用 |
| Strassen 矩陣乘法 | O(n^2.81) | 打破 O(n³) 的分治突破 |
| 二分搜尋（Binary Search）| O(log n) | 最簡單的分治應用 |

## 與動態規劃的關鍵差別

| | 分治法 | 動態規劃 |
|---|---|---|
| 子問題 | **不重疊** | **有重疊**（同樣的子問題反覆出現） |
| 策略 | 直接遞迴 | 記憶化，每個子問題只解一次 |
| 典型 | 合併排序 | LCS、背包問題 |

若子問題重疊但仍用分治，就是在做重複計算——此時應改用 [[concepts/dynamic-programming]]。

## 分析工具：主定理（Master Theorem）

T(n) = aT(n/b) + f(n)，其中 a ≥ 1，b > 1：

- Case 1：f(n) = O(n^(log_b(a) - ε)) → T(n) = Θ(n^log_b(a))
- Case 2：f(n) = Θ(n^log_b(a)) → T(n) = Θ(n^log_b(a) · log n)
- Case 3：f(n) = Ω(n^(log_b(a) + ε)) → T(n) = Θ(f(n))

## 相關概念

- [[concepts/dynamic-programming]] — 子問題有重疊時的替代方案
- [[concepts/greedy-algorithms]] — 不需要分解子問題，直接貪婪選擇
- [[concepts/asymptotic-notation]] — 分析分治法的主要工具

## 出現在以下來源

- [[sources/clrs]] — 第二章（入門），第四章（深入分析），全書各排序章節
