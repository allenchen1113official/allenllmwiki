---
title: 理性代理人（Rational Agent）
type: concept
tags: [ai, agent, rationality, decision-theory, peas]
created: 2026-04-07
updated: 2026-04-07
sources: [ai-modern-approach]
---

# 理性代理人（Rational Agent）

## 定義

> *"For each possible percept sequence, a rational agent should select an action that is expected to maximize its performance measure, given the evidence provided by the percept sequence and whatever built-in knowledge the agent has."*
> （中譯：對於每個可能的感知序列，理性代理人應選擇預期能最大化績效衡量的行動，根據感知序列的證據以及代理人的內建知識。）
> — AIMA 第二章

## 理性 ≠ 完美、理性 ≠ 全知

| 概念 | 說明 |
|------|------|
| **理性（Rational）** | 最大化**預期**績效，基於現有資訊 |
| **完美（Omniscient）** | 最大化**實際**績效，需要預見未來 |
| **自主（Autonomous）** | 透過學習補償不完整的先驗知識 |

範例：過馬路被掉落的飛機引擎砸到。在沒有異常先兆的情況下決定過馬路是**理性的**，即使結果不好——因為死亡不是「理性不足」的結果，而是未知事件。

## PEAS 框架（分析代理人任務的工具）

設計任何 AI 代理人前，先回答四個問題：

| 字母 | 含義 | 問題 |
|------|------|------|
| **P** | Performance Measure（績效衡量） | 什麼是成功？ |
| **E** | Environment（環境） | 代理人身處什麼世界？ |
| **A** | Actuators（動作器） | 代理人能做什麼？ |
| **S** | Sensors（感測器） | 代理人能感知什麼？ |

## 環境的六個維度

AIMA 提供一個分類框架，描述代理人所面對的環境類型：

| 維度 | 類型 | 說明 |
|------|------|------|
| 可觀察性 | 完全可觀察 / 部分可觀察 | 感測器能否完整觀察環境狀態？ |
| 代理人數 | 單代理人 / 多代理人 | 環境中有其他理性代理人嗎？ |
| 確定性 | 確定性 / 隨機性 | 行動的結果是否固定？ |
| 時序性 | 情節式 / 序列式 | 當前決策是否影響未來？ |
| 靜態性 | 靜態 / 動態 | 環境在代理人思考時會改變嗎？ |
| 離散性 | 離散 / 連續 | 狀態和行動空間是有限集合嗎？ |

現實 AI 問題（自動駕駛、LLM）通常是：部分可觀察、多代理人、隨機性、序列式、動態、連續。

## 四種代理人架構（由簡到複雜）

1. **簡單反射代理人**：if-then 規則，無記憶
2. **有模型的反射代理人**：維護內部世界模型
3. **目標導向代理人**：搜尋達成目標的行動序列
4. **效用導向代理人**：最大化效用函數，可在多個目標間取捨

## 與軟體工程概念的關聯

理性代理人框架與軟體設計的關聯：
- **PEAS ≈ 需求規格**：定義好 PEAS 就是定義好需求（→[[sources/pragmatic-programmer]] 的需求思維）
- **代理人自主性 ≈ 技術債的對立面**：自主學習能補償設計缺陷，但過度依賴學習而非明確設計也是一種風險（→[[concepts/technical-debt]]）

## 相關概念

- [[concepts/search-algorithms]] — 目標導向代理人的核心工具
- [[concepts/bayesian-reasoning]] — 部分可觀察環境下的理性決策
- [[concepts/reinforcement-learning]] — 效用導向代理人的學習機制
- [[concepts/alignment-problem]] — 如何確保代理人的績效衡量符合人類真正的偏好

## 出現在以下來源

- [[sources/ai-modern-approach]] — 第二章，全書統一框架的核心
