---
title: 單一職責原則（Single Responsibility Principle, SRP）
type: concept
tags: [software-engineering, design-principle, oop, solid]
created: 2026-04-07
updated: 2026-04-07
sources: [clean-code]
---

# 單一職責原則（Single Responsibility Principle, SRP）

## 定義

一個類別（或函式）應該**只有一個改變的理由（one reason to change）**。

Clean Code 在函式層的表達：

> *"A function should do one thing. It should do it well. It should do it only."*
> （中譯：函式應該只做一件事。要把它做好。而且只做那件事。）
> — Robert C. Martin，Clean Code，第三章

## 詳細說明

「一件事」的判斷標準不是功能數量，而是**改變的觸發點**：
- 若一個類別同時負責「資料格式化」和「資料持久化」，則格式化邏輯的需求變化 OR 資料庫結構的變化，都會強迫你修改這個類別
- 這兩個獨立的改變理由，意味著這個類別承擔了兩個職責

## 在函式層的應用（Clean Code 重點）

Martin 以段落（paragraph）比喻函式：
- 函式應該只在**一個抽象層**做事
- 若函式內混有高層邏輯（決策）和低層細節（字串操作），就違反了 SRP
- 測試：能否用「然後（and）」描述函式的行為？如果可以，就該拆分

## 與 SOLID 的關係

SRP 是 SOLID 原則的第一條（Robert C. Martin 提出）。完整 SOLID：
- **S**ingle Responsibility
- **O**pen/Closed（對擴展開放，對修改關閉）
- **L**iskov Substitution
- **I**nterface Segregation
- **D**ependency Inversion

## 相關概念

- [[concepts/dry-principle]] — DRY 是知識層的 SRP；SRP 是責任層的 DRY
- [[concepts/boy-scout-rule]] — 拆分違反 SRP 的函式是童子軍規則的常見應用
- [[concepts/orthogonality]] — 正交性是系統層的 SRP：組件彼此不應互相依賴

## 出現在以下來源

- [[sources/clean-code]] — 第三章（函式）、第十章（類別），核心設計原則
