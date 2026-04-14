---
title: 貪婪演算法（Greedy Algorithms）
type: concept
tags: [algorithms, design-paradigm, optimization]
created: 2026-04-07
updated: 2026-04-07
sources: [clrs]
---

# 貪婪演算法（Greedy Algorithms）

## 定義

> *"A greedy algorithm always makes the choice that looks best at the moment. That is, it makes a locally optimal choice in the hope that this choice leads to a globally optimal solution."*
> （中譯：貪婪演算法總是做當下看起來最好的選擇，也就是做局部最優選擇，期望它能導向全局最優解。）
> — CLRS 第四版，第 15 章

## 適用條件

貪婪不總是正確——需要滿足兩個性質才能保證全局最優：

1. **貪婪選擇性質（Greedy Choice Property）**：可以通過局部最優選擇構造全局最優解（而非需要考慮所有子問題）
2. **最佳子結構（Optimal Substructure）**：與動態規劃的要求相同

**貪婪 vs. 動態規劃**：
- DP 需要考慮所有可能的子問題選擇，再選最優
- 貪婪只做一個選擇，且這個選擇不需要考慮子問題的解

## 典型演算法

| 演算法 | 問題 | 複雜度 |
|--------|------|--------|
| 活動選擇（Activity Selection）| 最多相容活動 | O(n log n) |
| Huffman 編碼 | 最優前綴碼 | O(n log n) |
| Kruskal 演算法 | 最小生成樹 | O(E log V) |
| Prim 演算法 | 最小生成樹 | O(E log V) |
| Dijkstra 演算法 | 單源最短路徑（非負邊）| O(E log V) |

## 貪婪失敗的典型案例

- **背包問題（0/1）**：貪婪（選單位價值最高的物品）不一定最優 → 須用動態規劃
- **圖的最長路徑**：NP 完全，貪婪無效
- **Bellman-Ford（有負邊的最短路徑）**：Dijkstra 貪婪在此失效

## 相關概念

- [[concepts/dynamic-programming]] — 不滿足貪婪選擇性質時的替代方案
- [[concepts/divide-and-conquer]] — 另一種分解問題的典範
- [[concepts/np-completeness]] — 部分最佳化問題不可能有高效的精確解

## 出現在以下來源

- [[sources/clrs]] — 第十五章，含正確性證明框架（交換論證 Exchange Argument）
