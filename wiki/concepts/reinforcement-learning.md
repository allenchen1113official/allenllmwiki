---
title: 強化學習（Reinforcement Learning, RL）
type: concept
tags: [ai, machine-learning, reinforcement-learning, dynamic-programming, bellman]
created: 2026-04-07
updated: 2026-04-07
sources: [ai-modern-approach, clrs]
---

# 強化學習（Reinforcement Learning, RL）

## 定義

代理人透過與環境**互動**、接收**獎勵（reward）**訊號，學習使長期累積獎勵最大化的策略（policy）。

不同於監督學習（有標準答案）或非監督學習（無標籤），RL 的學習信號是**延遲的評估**——代理人必須自行發現哪些行動導致了最終的好結果。

## 核心概念

| 概念 | 說明 |
|------|------|
| **狀態（State, s）** | 環境的當前描述 |
| **行動（Action, a）** | 代理人可執行的操作 |
| **獎勵（Reward, r）** | 環境對行動的即時反饋 |
| **策略（Policy, π）** | 狀態 → 行動的映射 |
| **價值函數（Value Function, V(s)）** | 從狀態 s 出發，長期期望獎勵 |

## RL 與動態規劃的深刻連結

**Bellman 方程**是 RL 的數學核心：

```
V*(s) = max_a [ R(s,a) + γ · Σ P(s'|s,a) · V*(s') ]
```

- R(s,a)：即時獎勵
- γ：折扣因子（未來獎勵的衰減）
- P(s'|s,a)：轉移機率

這正是[[concepts/dynamic-programming]]的遞迴結構，差別在於：
- CLRS 的 DP：**已知**轉移函數，確定性環境
- RL：**未知**轉移函數，從樣本中學習（model-free）或建立模型（model-based）

> RL = DP 的隨機環境版本 + 模型未知的探索問題

## 主要演算法

| 演算法 | 特點 |
|--------|------|
| Q-learning | 無模型，學習 Q(s,a) 值表 |
| SARSA | 無模型，on-policy 更新 |
| 策略梯度（Policy Gradient）| 直接最佳化策略參數 |
| Actor-Critic | 策略（Actor）+ 價值估計（Critic）結合 |
| PPO | 現代 LLM 微調（RLHF）的基礎演算法 |

## 里程碑應用

- **AlphaGo（2016）**：MCTS + 深度 RL，擊敗世界冠軍 Lee Sedol
- **AlphaZero（2017）**：自我對弈，從零學習圍棋、西洋棋、將棋
- **RLHF（Reinforcement Learning from Human Feedback）**：ChatGPT、Claude 微調的關鍵技術
- **自動駕駛**：在模擬環境中學習駕駛策略

## 探索與利用的張力（Exploration vs. Exploitation）

RL 的根本難題：
- **利用（Exploit）**：選擇目前已知的最佳行動
- **探索（Explore）**：嘗試新行動，可能發現更好的策略

過度利用 → 困在次優策略；過度探索 → 無法收斂。常見解法：ε-greedy（以 ε 機率隨機探索）

## 相關概念

- [[concepts/dynamic-programming]] — RL 的數學根基（Bellman 方程）
- [[concepts/rational-agent]] — RL 是效用導向代理人的主要學習機制
- [[concepts/alignment-problem]] — RLHF 是目前對齊問題最主流的解法之一

## 出現在以下來源

- [[sources/ai-modern-approach]] — 第二十二章，完整的 RL 理論框架
- [[sources/clrs]] — 第十四章，動態規劃（RL 的確定性前身）
