---
title: Introduction to the Theory of Computation
type: source
tags: [theory, automata, computability, complexity, turing-machine]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/theory-of-computation.pdf
author: Michael Sipser
year: 2006
---

# Introduction to the Theory of Computation（Sipser）

## 一句話總結

計算理論回答最根本的問題：什麼問題是電腦能解決的？解決它需要多少資源？有些問題在數學上是永遠無法被解決的。

## 核心論點

1. **計算理論的三大支柱：自動機、可計算性、計算複雜度**
   - **自動機理論**：研究計算模型（有限狀態機、下推自動機、圖靈機），建立「什麼是計算」的形式定義
   - **可計算性理論**：有些問題在任何計算模型下都無解（不可判定問題）
   - **計算複雜度**：可解的問題中，有些需要不切實際的計算資源——P vs. NP
   → [[concepts/automata-theory]]

2. **圖靈機是計算的終極模型**
   Church-Turing 論題：任何「直覺上可計算」的函式都可以用圖靈機計算。這不是定理，是關於計算本質的哲學主張。→ [[concepts/turing-machine]]

3. **停機問題（Halting Problem）是不可判定的**
   不存在任何程式能判斷「任意程式 P 在輸入 I 上是否會停止」。Turing 在 1936 年的證明是 CS 史上最深刻的結果之一。→ [[concepts/decidability]]

4. **P ≠ NP（幾乎確定）是計算複雜度的核心猜想**
   P（多項式時間可解）與 NP（多項式時間可驗證）之間的關係，是數學史上最重要的未解問題。若 P=NP，密碼學、安全性等一切都將崩潰。→ [[concepts/np-completeness]]

5. **對角線論證（Diagonalization）是核心數學工具**
   Cantor 的對角線法證明了「可數無限」與「不可數無限」的差異；Turing 借此技術證明停機問題不可判定。同一個數學工具橫跨集合論和計算理論。

## 重要概念

- [[concepts/automata-theory]] — 有限狀態機、下推自動機：計算的「最小模型」
- [[concepts/turing-machine]] — 計算的終極形式模型（與[[entities/alan-turing]]連結）
- [[concepts/decidability]] — 哪些問題是算法可解的？停機問題的不可判定性
- [[concepts/np-completeness]] — P vs. NP：計算複雜度的核心邊界（已有完整頁面）

## 重要實體

- [[entities/michael-sipser]] — MIT 數學系院長，計算複雜度理論家
- [[entities/alan-turing]] — 圖靈機創造者（已收錄）

## 金句與關鍵段落

> *"The theory of computation is the branch of computer science that seeks to understand which problems can be solved by a computer, and how efficiently they can be solved."*
> （中譯：計算理論是電腦科學的分支，旨在理解哪些問題可以被電腦解決，以及解決的效率。）— Preface

> *"Some problems are computationally unsolvable. No algorithm can solve them. This is not a statement about current technology but about the fundamental limits of computation itself."*
> （中譯：有些問題在計算上是不可解的。沒有任何演算法能解決它們。這不是關於當前技術的陳述，而是關於計算本身的根本限制。）— Chapter 4 (Decidability)

> *"The P versus NP question asks whether every problem whose solution can be quickly verified can also be quickly solved."*
> （中譯：P vs. NP 問題問的是：每個解答可以被快速驗證的問題，是否也能被快速解決？）— Chapter 7

## 與其他來源的關聯

- 深化 [[sources/clrs]] 的 NP 完全性：CLRS 教「如何辨識 NP 難問題」，Sipser 給出「為何有些問題必然難解」的數學基礎
- 連接 [[sources/mythical-man-month]] 的「沒有銀彈」：Brooks 說有些複雜性是本質的，Sipser 在數學上證明了計算複雜性確有邊界
- 圖靈機 → [[entities/alan-turing]]：AIMA 已收錄圖靈的思想；Sipser 提供嚴格的數學形式
- 自動機理論是正則表達式（regex）的理論基礎，是每個工程師日常使用的工具

## 待深探問題

- 量子計算（Quantum Computing）是否能解決 NP 問題？BQP 與 NP 的關係？
- 複雜度理論中的「神諭（Oracle）」概念：相對化定理與 P≠NP 的障礙
- 隨機演算法（Randomized Algorithms）：BPP 類別，在實踐中是否比 P 更強大？
