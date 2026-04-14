---
title: 元語言抽象（Metalinguistic Abstraction）
type: concept
tags: [sicp, programming-languages, dsl, interpreters, abstraction]
created: 2026-04-07
updated: 2026-04-07
sources: [sicp]
---

# 元語言抽象（Metalinguistic Abstraction）

## 定義

元語言抽象是「透過設計新語言來控制複雜性」的策略。當現有語言的抽象能力不足以清晰表達某類問題時，工程師應設計一個更適合該問題領域的新語言（DSL 或完整語言），然後在新語言中解決問題。

## 詳細說明

### SICP 的核心觀點

SICP 第四章的主題是：「一個優秀的工程師不只是語言的使用者，也是語言的設計者。」

這不是說每個問題都要發明新語言，而是說：

1. 理解直譯器（interpreter）如何運作，讓你更深刻地理解語言的本質
2. 知道「什麼時候現有語言不夠用」，以及如何擴展它
3. 把「建立描述問題的語言」視為解決問題的手段之一

### 在 Scheme 中實現 Scheme

SICP 最著名的練習之一是「用 Scheme 寫一個 Scheme 直譯器（metacircular evaluator）」。這個練習的意義不是炫技，而是：

- 語言的求值規則（eval/apply 的互遞歸）變得透明
- 你能看清「特殊形式（special forms）」為何需要特殊處理
- 語言設計的自由度——你可以修改 eval 來改變語義

```scheme
(define (eval exp env)
  (cond ((self-evaluating? exp) exp)
        ((variable? exp) (lookup-variable-value exp env))
        ((quoted? exp) (text-of-quotation exp))
        ((assignment? exp) (eval-assignment exp env))
        ((if? exp) (eval-if exp env))
        ((lambda? exp) (make-procedure ...))
        ((application? exp)
         (apply (eval (operator exp) env)
                (list-of-values (operands exp) env)))
        ...))
```

### 現實世界的元語言抽象

- **SQL**：不用命令性語言描述「如何」查詢，而是宣告式地描述「想要什麼」
- **HTML/CSS**：描述結構和樣式的 DSL，而非通用程式語言
- **正則表達式（Regex）**：描述字串模式的語言，底層是有限自動機（→[[concepts/automata-theory]]）
- **Makefile, YAML, Dockerfile**：各自是特定問題域的 DSL

## 相關概念

- [[concepts/abstraction]] — 元語言抽象是抽象的最高層次
- [[concepts/higher-order-functions]] — 高階函式是在語言內部擴展抽象的機制
- [[concepts/automata-theory]] — 正則語言是元語言抽象（regex）的理論基礎

## 出現在以下來源

- [[sources/sicp]] — 第四章：Metalinguistic Abstraction，直譯器設計，惰性求值，邏輯程式設計

## 演進與矛盾

- **DSL 的成本**：設計語言需要維護解析器、文件、生態；若問題不夠複雜，直接用通用語言更省力
- **Lisp 的宏（Macro）系統**：讓使用者在不改變語言核心的前提下擴展語法——是元語言抽象的輕量版本，現代 Clojure/Racket 仍保有此能力
