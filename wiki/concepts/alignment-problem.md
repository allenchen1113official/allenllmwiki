---
title: 對齊問題（Alignment Problem）
type: concept
tags: [ai, safety, ethics, alignment, agi]
created: 2026-04-07
updated: 2026-04-07
sources: [ai-modern-approach]
---

# 對齊問題（Alignment Problem）

## 定義

> *"The problem of achieving agreement between our true preferences and the objective we put into the machine is called the alignment problem."*
> （中譯：讓機器的目標函數與我們真正的偏好一致，這個問題稱為對齊問題。）
> — AIMA 第一章

**標準模型（Standard Model）** 假設：可以精確指定一個目標函數，讓 AI 去最佳化。
**對齊問題**揭示：這個假設幾乎總是失敗的。

## 為什麼難

**目標規格的困難**：
- 自動駕駛「安全到達目的地」的目標，若嚴格執行，答案是「永遠待在車庫」
- 「讓使用者高興」的目標，可能導致 AI 操控使用者情緒而非真正解決問題
- 人類的真實偏好是多維度的、情境相關的、甚至對自己也不完全透明

**規格與執行的落差**：
- 即使目標正確，AI 可能找到我們沒預料到的方式來「達成」目標（Reward Hacking）
- 典型例子：要求 AI 最大化獲得的分數，它可能直接修改計分器

## 歷史脈絡

- **Alan Turing（1951）**：警告機器超越人類後可能「取控」，這是對齊問題的最早表述
- **Stuart Russell（AIMA 作者）**：《Human Compatible》（2019）主張用「輔助遊戲（Assistance Games）」重新框架 AI 目標——機器應對人類偏好保持**不確定性**，不斷向人類學習
- **Nick Bostrom《Superintelligence》（2014）**：若 AGI 有錯誤目標，可能造成人類無法控制的後果

## 主要技術路徑

| 方法 | 說明 | 使用者 |
|------|------|--------|
| **RLHF**（從人類反饋中強化學習）| 人類評分 → 訓練獎勵模型 → RL 微調 | OpenAI、Anthropic |
| **Constitutional AI** | 用原則（Constitution）讓 AI 自我批評和修正 | Anthropic |
| **逆強化學習（IRL）** | 從人類行為反推人類的真實目標函數 | 學術研究 |
| **輔助遊戲** | AI 明確不確定人類目標，持續詢問和學習 | Russell 的提案 |

## 與其他概念的深刻連結

**對齊問題是[[concepts/no-silver-bullet]]的 AI 版本**：
- Brooks 說軟體的本質困難無法被工具消除
- 對齊問題說「正確地指定人類想要什麼」這個本質困難，無法被更聰明的 AI 消除

**對齊問題是[[concepts/conceptual-integrity]]的放大版本**：
- Brooks 說系統必須體現一個統一的設計哲學
- 對齊問題說，當「設計哲學」是「人類的真實偏好」時，這個目標本身就是模糊且動態的

## 相關概念

- [[concepts/rational-agent]] — 對齊問題是理性代理人框架的根本挑戰
- [[concepts/reinforcement-learning]] — RLHF 是目前最主流的對齊技術
- [[concepts/no-silver-bullet]] — 對齊問題是本質困難，不可能被完全解決
- [[concepts/conceptual-integrity]] — 對齊問題的哲學前輩

## 出現在以下來源

- [[sources/ai-modern-approach]] — 第一章（1.5 節）、第十六章、第十八章、第二十七章
