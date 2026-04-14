---
title: Structure and Interpretation of Computer Programs（SICP）
type: source
tags: [cs-fundamentals, abstraction, lisp, scheme, programming-paradigms]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/sicp.pdf
author: Harold Abelson, Gerald Jay Sussman, Julie Sussman
year: 1996
---

# Structure and Interpretation of Computer Programs（SICP）

## 一句話總結

程式不僅是讓機器執行的指令，更是人與人溝通思想的媒介——SICP 用 Lisp 教你用「控制複雜性」的方式思考計算。

## 核心論點

1. **「程式是寫給人讀的，只是順便讓機器執行。」**
   計算的核心挑戰不是讓機器跑起來，而是讓程式對人類有意義、可理解、可維護。這個觀點比 Clean Code 早了十年。

2. **抽象是控制複雜性的唯一工具**
   SICP 圍繞三種抽象機制展開：程序抽象（過程）、資料抽象（ADT）、語言抽象（直譯器）。每一層抽象讓工程師能在更高層次思考，而不需關心底層細節。→ [[concepts/abstraction]]

3. **程序是第一類物件（Procedures as First-Class Citizens）**
   函式可被傳遞、被儲存、被組合——這是函數式程式設計的核心，也是現代 JavaScript/Python 高階函式的理論基礎。→ [[concepts/higher-order-functions]]

4. **元語言抽象（Metalinguistic Abstraction）**
   程式設計的最高層次是「建立新語言」。當你在 Scheme 中寫出一個 Scheme 直譯器，你理解的不只是語言，而是語言的本質。→ [[concepts/metalinguistic-abstraction]]

5. **狀態是複雜性之源**
   SICP 第三章探討「物件」與「狀態」——可變狀態引入了時間概念，使程式難以推理。這是函數式 vs. 物件導向哲學衝突的源頭。

## 重要概念

- [[concepts/abstraction]] — 三層抽象：程序、資料、語言
- [[concepts/higher-order-functions]] — map/filter/reduce 的理論根源
- [[concepts/metalinguistic-abstraction]] — 透過建構直譯器理解語言本質
- [[concepts/np-completeness]] — 第五章的機器模型連接計算複雜度

## 重要實體

- [[entities/harold-abelson]] — MIT 教授，共同作者
- [[entities/gerald-sussman]] — MIT AI Lab，Scheme 語言創造者

## 金句與關鍵段落

> *"Programs must be written for people to read, and only incidentally for machines to execute."*
> （中譯：程式必須寫給人讀，只是順便讓機器執行。）— Preface to the First Edition

> *"The ability to visualize the consequences of the actions under consideration is crucial to becoming an expert programmer."*
> （中譯：能夠在腦中想像操作後果的能力，是成為專家程式師的關鍵。）— 前言

> *"Computational processes are abstract beings that inhabit computers. As they evolve, processes manipulate other abstract things called data."*
> （中譯：計算過程是居住在電腦中的抽象存在。它們演進時，操縱的是另一種叫做「資料」的抽象物。）— Chapter 1

## 與其他來源的關聯

- 深化 [[sources/clean-code]] 的「程式為人而寫」觀點：CC 強調命名與格式，SICP 從根本上說程式是思想傳達的媒介
- 連接 [[sources/pragmatic-programmer]] 的 DRY：SICP 的程序抽象是消除重複的理論基礎
- 與 [[sources/ai-modern-approach]] 的連結：Scheme 是 AI 歷史上最重要的語言之一，Norvig 的 PAIP 就是 Lisp
- 強化 [[sources/clrs]] 的計算模型：SICP 第五章（暫存器機器）提供了演算法複雜度分析的計算基礎

## 待深探問題

- SICP 的函數式思維 vs. 現代 OOP：哪些場景各有優勢？
- Scheme 的設計哲學與現代 Python/JavaScript 高階函式的傳承關係？
- 「語言抽象」層：如何從「寫程式」躍升到「設計程式語言」的思維？
