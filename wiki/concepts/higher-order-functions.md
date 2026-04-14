---
title: 高階函式（Higher-Order Functions）
type: concept
tags: [functional-programming, sicp, abstraction, programming-paradigms]
created: 2026-04-07
updated: 2026-04-07
sources: [sicp]
---

# 高階函式（Higher-Order Functions）

## 定義

高階函式是指「以函式為參數，或以函式為回傳值」的函式。程序（函式）在此被視為「第一類物件（First-Class Citizen）」——可以像數字、字串一樣被傳遞和儲存。

## 詳細說明

### 為什麼高階函式重要？

SICP 第一章指出：如果一個語言只能計算數字，你就只能描述「對數字的操作」。但若程序本身也能被傳遞，你就能描述「操作的模式」——這是更高層次的抽象。

```scheme
; 計算 a 到 b 的整數和
(define (sum-integers a b) ...)

; 計算 a 到 b 的平方和
(define (sum-squares a b) ...)

; 兩者共享的模式：
(define (sum f a b)
  (if (> a b)
      0
      (+ (f a) (sum f (+ a 1) b))))

; 現在可以表達「求和」這個抽象本身
(sum square 1 10)     ; 平方和
(sum identity 1 100)  ; 整數和
(sum cube 1 5)        ; 立方和
```

`sum` 函式捕捉了「對一個範圍的值求和」的模式，f 是插入其中的具體操作。

### 三個核心高階函式

| 函式 | 作用 | Scheme 例子 |
|------|------|-------------|
| `map` | 對集合每個元素套用函式 | `(map square '(1 2 3))` → `(1 4 9)` |
| `filter` | 保留符合條件的元素 | `(filter odd? '(1 2 3))` → `(1 3)` |
| `fold`/`reduce` | 把集合累積為單一值 | `(fold + 0 '(1 2 3))` → `6` |

這三個函式是現代 JavaScript（`.map()/.filter()/.reduce()`）、Python（`map/filter/functools.reduce`）的直接理論祖先。

### 閉包（Closure）

高階函式搭配閉包，讓函式能「記住」它被創建時的環境：

```scheme
(define (make-adder n)
  (lambda (x) (+ x n)))

(define add5 (make-adder 5))
(add5 3)  ; → 8
```

`make-adder` 回傳一個函式，該函式「捕獲」了 `n` 的值。這是函式工廠（Function Factory）的原型。

## 相關概念

- [[concepts/abstraction]] — 高階函式是程序抽象的核心實現機制
- [[concepts/metalinguistic-abstraction]] — 高階函式是構建 DSL 的基礎工具

## 出現在以下來源

- [[sources/sicp]] — 第一章第三節：Formulating Abstractions with Higher-Order Procedures，核心章節

## 演進與矛盾

- **函數式 vs. 物件導向**：SICP 第三章分析，物件導向的「封裝狀態」和函數式的「無副作用」是控制複雜性的兩條不同路徑，各有優劣。
- **現代影響**：React Hooks、Python 的 decorator、Go 的 function types——現代語言普遍擁抱高階函式，但每種語言的實現哲學不同。
