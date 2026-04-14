---
title: 圖靈機（Turing Machine）
type: concept
tags: [theory, computation, turing, computability]
created: 2026-04-07
updated: 2026-04-07
sources: [theory-of-computation, ai-modern-approach]
---

# 圖靈機（Turing Machine）

## 定義

圖靈機是 Alan Turing 在 1936 年提出的抽象計算模型，由無限長的紙帶、讀寫頭和有限的狀態控制機組成。它是所有現代計算機的理論原型，定義了「什麼是可計算的」。

## 詳細說明

### 圖靈機的組成

```
... [B][B][1][0][1][1][B][B] ...   ← 無限紙帶（每格一個符號）
              ↑
           讀寫頭（當前位置）

狀態控制機：
  當前狀態 × 當前格符號 → (新符號, 移動方向, 新狀態)
```

- **無限紙帶**：提供了「無限記憶」（對比有限狀態機的「無記憶」）
- **讀寫頭**：每次只看一格，但可以往左右移動
- **有限狀態集**：控制機本身是有限的，「無限」只來自紙帶

### Church-Turing 論題

> *任何直覺上「可計算」的函式，都可以用圖靈機計算。*

這**不是定理**（無法被形式化證明），而是一個哲學主張。它聲稱：圖靈機捕捉了「計算」的完整概念。

其重要性：若 Church-Turing 論題為真，則「無法被圖靈機計算的問題」在**任何**計算模型下都無法解決——包括量子計算機（量子計算的優勢在速度，而非可計算性）。

### 通用圖靈機（Universal Turing Machine）

圖靈的第二個關鍵發現：可以設計一台「通用」圖靈機，它讀取另一台圖靈機的描述（作為輸入），然後模擬它的行為。

這就是現代**儲存程式型電腦**的概念原型：

```
程式碼（圖靈機描述） + 輸入資料 → CPU（通用圖靈機）→ 輸出
```

「軟體」的概念（與硬體分離的可替換程式）根植於此。

### 與停機問題的關係

正是通用圖靈機的存在，讓停機問題的不可判定性證明成為可能：→ [[concepts/decidability]]

## 相關概念

- [[concepts/automata-theory]] — 圖靈機是自動機層次的頂端
- [[concepts/decidability]] — 圖靈機的計算邊界：停機問題
- [[concepts/np-completeness]] — P vs. NP 的討論在圖靈機模型上進行
- [[entities/alan-turing]] — 圖靈機的提出者

## 出現在以下來源

- [[sources/theory-of-computation]] — 第三章：The Church-Turing Thesis
- [[sources/ai-modern-approach]] — 第一章歷史回顧，圖靈測試作為 AI 的早期基準

## 演進與矛盾

- **量子圖靈機（Quantum Turing Machine）**：量子電腦的理論模型，能解決某些問題（如分解大整數）比傳統圖靈機快得多，但不能計算任何圖靈機「不能計算」的問題
- **超圖靈計算（Hypercomputation）**：理論上存在「比圖靈機更強」的計算模型（如無限速度機器），但在物理世界中無法實現——Church-Turing 論題在實際意義上仍然成立
