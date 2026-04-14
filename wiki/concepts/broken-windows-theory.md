---
title: 破窗理論（Broken Windows Theory）
type: concept
tags: [software-engineering, code-quality, team-culture, entropy]
created: 2026-04-07
updated: 2026-04-07
sources: [pragmatic-programmer, clean-code]
---

# 破窗理論（Broken Windows Theory）

## 定義

源自 1969 年 Philip Zimbardo 的心理學實驗，Hunt & Thomas 引入軟體工程：**一個系統中任何一個「破窗」（糟糕的程式碼、糟糕的設計決策），若被放任，就會引發整體的腐化。**

> *"Don't live with broken windows."*
> （中譯：不要和破窗共存。）— The Pragmatic Programmer，Tip 4

## 機制

1. 一個模組寫得很差，沒有人修
2. 下一個修改這個模組的人看到「這段本來就爛」，不再在意品質
3. 模組持續惡化，「反正這裡本來就很糟」成為心理防線
4. 最終整個程式碼庫進入「焦油坑」狀態（→ [[concepts/technical-debt]]）

**反向成立（同樣重要）**：當程式碼保持整潔美麗，工程師自然不忍破壞它，即使在趕 deadline 的壓力下。

## 與 Clean Code 的連結

Robert C. Martin 在 Clean Code 第一章直接引用了 Hunt & Thomas 的破窗比喻，用以說明「糟糕的程式碼有自我增殖的特性」——壞程式碼誘惑後來的人把它寫得更壞。

## 實務應用

- **修補破窗的最佳時機**：現在（童子軍規則 → [[concepts/boy-scout-rule]]）
- **若暫時無法修**：明確標注並隔離（technical fence）
- **預防破窗**：code review、靜態分析、建立有品質意識的團隊文化

## 爭議

- 假設人們受環境影響是否成立？在有強烈職業精神的個人身上未必。
- 原始的犯罪學版破窗理論本身有爭議（Harcourt, 1998）——軟體工程版的證據主要是經驗性的。

## 相關概念

- [[concepts/technical-debt]] — 破窗是技術債的早期形態
- [[concepts/boy-scout-rule]] — 主動修補破窗的操作性原則
- [[concepts/software-craftsmanship]] — 破窗理論的對立面：工匠精神

## 出現在以下來源

- [[sources/pragmatic-programmer]] — 第二章「軟體熵（Software Entropy）」，核心論述
- [[sources/clean-code]] — 第一章，引用破窗比喻說明糟糕程式碼的自我增殖
