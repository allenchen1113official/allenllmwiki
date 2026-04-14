---
title: 搜尋演算法（Search Algorithms）
type: concept
tags: [ai, algorithms, search, heuristics, graph]
created: 2026-04-07
updated: 2026-04-07
sources: [ai-modern-approach, clrs]
---

# 搜尋演算法（Search Algorithms）

## 定義

AI 中的搜尋演算法，是**目標導向代理人**在狀態空間（State Space）中找到從初始狀態到目標狀態的路徑的方法。

## 分類

### 一、無資訊搜尋（Uninformed Search）
不使用問題特定的知識，只依結構性資訊探索：

| 演算法 | 策略 | 完備性 | 最優性 | 時間 | 空間 |
|--------|------|--------|--------|------|------|
| BFS（廣度優先）| 最淺節點先展開 | ✓ | ✓（等代價）| O(b^d) | O(b^d) |
| DFS（深度優先）| 最深節點先展開 | ✗ | ✗ | O(b^m) | O(bm) |
| 一致代價搜尋 | 最低路徑代價先展開 | ✓ | ✓ | O(b^(C*/ε)) | 同上 |

b = 分支因子，d = 目標深度，m = 最大深度

### 二、有資訊搜尋（Informed / Heuristic Search）
利用**啟發式函數 h(n)**（估計從節點 n 到目標的代價）加速搜尋：

**A\* 演算法**：最重要的有資訊搜尋演算法
- 評估函數：f(n) = g(n) + h(n)
  - g(n) = 從初始到 n 的實際代價
  - h(n) = 從 n 到目標的估計代價（啟發式）
- **可納性（Admissibility）**：若 h(n) 永遠不高估實際代價，A* 保證找到最優解
- 實際應用：地圖導航（Google Maps 底層）、遊戲 AI 路徑規劃

### 三、對抗搜尋（Adversarial Search）
處理有對手的賽局環境：

- **Minimax**：MAX 玩家最大化，MIN 玩家最小化，建立完整賽局樹
- **Alpha-Beta 剪枝**：修剪不影響最終決策的分支，讓搜尋深度翻倍
- **蒙地卡羅樹搜尋（MCTS）**：用隨機模擬估計節點價值，是 AlphaGo 的核心

### 四、局部搜尋（Local Search）
不追蹤路徑，只尋找好的狀態（如最佳化問題）：
- 爬山法（Hill Climbing）：簡單但容易困在局部最優
- 模擬退火（Simulated Annealing）：允許偶爾走「下坡」以逃離局部最優

## 搜尋 vs. CLRS 演算法的關係

AI 搜尋演算法與 CLRS 的圖演算法高度重疊：

| AIMA | CLRS 對應 | 備注 |
|------|-----------|------|
| BFS | BFS（Ch.20）| 完全相同 |
| 一致代價搜尋 | Dijkstra（Ch.22）| 等價 |
| A* | Dijkstra + 啟發式 | CLRS 未涵蓋，AIMA 擴充 |
| Minimax | 無對應 | AI 特有 |

→ [[sources/clrs]] 的演算法提供了 AIMA 搜尋的底層數學保證

## 相關概念

- [[concepts/rational-agent]] — 搜尋是目標導向代理人的核心工具
- [[concepts/dynamic-programming]] — 最優路徑搜尋（Bellman-Ford）與 DP 的關聯
- [[concepts/np-completeness]] — 許多搜尋問題（TSP、規劃問題）是 NP 完全的

## 出現在以下來源

- [[sources/ai-modern-approach]] — 第三至五章，問題求解的核心
- [[sources/clrs]] — 第二十、二十二章，圖搜尋的演算法基礎
