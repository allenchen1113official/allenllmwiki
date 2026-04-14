---
title: 自動機理論（Automata Theory）
type: concept
tags: [theory, automata, formal-languages, computation]
created: 2026-04-07
updated: 2026-04-07
sources: [theory-of-computation]
---

# 自動機理論（Automata Theory）

## 定義

自動機理論研究抽象的計算機器（自動機）以及它們能辨識的語言類別，建立了「計算能力」的精確分類層次。

## 詳細說明

### 計算能力的層次（Chomsky 層次）

| 自動機 | 對應語言 | 計算能力 | 實際應用 |
|--------|---------|---------|---------|
| 有限狀態機（DFA/NFA） | 正則語言 | 最弱 | 正則表達式、詞法分析 |
| 下推自動機（PDA） | 上下文無關語言 | 中等 | 程式語言語法分析 |
| 線性有界自動機（LBA） | 上下文相關語言 | 較強 | 較少使用 |
| 圖靈機（TM） | 遞迴可枚舉語言 | 最強 | 一般計算 |

每層都真的比上一層更強——存在上下文無關語言無法被任何有限狀態機辨識（如配對括號問題）。

### 有限狀態機（DFA）

最簡單的自動機：有有限個狀態，根據輸入符號在狀態間轉換，只有「有限記憶」（當前狀態）。

```
正則語言範例：所有以 "ab" 結尾的字串
DFA：
  q0 --a--> q1 --b--> q2（接受狀態）
  q1 --a--> q1
  q2 --a--> q1
  其他 --> q0
```

**工程應用**：正則表達式的底層實現就是有限狀態機。`grep`, `sed`, 程式語言的字串 match，全部建立在此理論上。這是理論電腦科學直接驅動日常工具的最佳範例。→ [[concepts/metalinguistic-abstraction]]

### 下推自動機（PDA）

在有限狀態機的基礎上加一個「無限大的堆疊（Stack）」，能辨識上下文無關語言，如配對括號 `{aⁿbⁿ | n ≥ 0}`。

**工程應用**：編譯器的語法分析器（Parser）基於上下文無關文法，底層是下推自動機。你寫的每一行程式碼都被 PDA 分析過。

## 相關概念

- [[concepts/turing-machine]] — 自動機層次的頂端：通用計算模型
- [[concepts/decidability]] — 某些語言的成員問題是不可判定的
- [[concepts/np-completeness]] — 計算複雜度建立在自動機理論的基礎上
- [[concepts/metalinguistic-abstraction]] — 正則表達式是元語言抽象，底層是有限自動機

## 出現在以下來源

- [[sources/theory-of-computation]] — 第一、二章：Regular Languages, Context-Free Languages

## 演進與矛盾

- **正則表達式的「擴展」**：Perl Compatible Regular Expressions（PCRE）加入了反向引用（backreference），使其超越了正則語言的理論邊界——但也使這些「正則」表達式無法被 DFA 高效實現
- **語法分析的演進**：現代編譯器（如 GCC、Clang）使用手寫遞迴下降分析器，而非純粹的下推自動機，因為錯誤恢復和語義動作需要更靈活的控制
