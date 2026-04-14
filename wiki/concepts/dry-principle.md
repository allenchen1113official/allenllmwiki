---
title: DRY 原則（Don't Repeat Yourself）
type: concept
tags: [software-engineering, design-principle, code-quality]
created: 2026-04-07
updated: 2026-04-07
sources: [pragmatic-programmer, clean-code]
---

# DRY 原則（Don't Repeat Yourself）

## 定義

> *"Every piece of knowledge must have a single, authoritative, unambiguous representation within a system."*
> （中譯：系統中每個知識都必須有唯一、權威、無歧義的表示。）
> — Hunt & Thomas，The Pragmatic Programmer

## 詳細說明

DRY 常被誤解為「不要複製貼上程式碼」，但原著的定義更廣：它關注的是**知識（knowledge）的重複**，而非純粹的程式碼重複。

### 四種重複的類型（Pragmatic Programmer 的分類）

1. **被迫重複（Imposed）**：語言或環境強迫你重複（如 C 的 header 檔）
2. **無意重複（Inadvertent）**：設計錯誤導致同一知識存在於兩處
3. **不耐煩重複（Impatient）**：「複製貼上比重構快」的惰性
4. **跨人員重複（Interdeveloper）**：不同人不知道對方已解決同樣問題

### DRY 違反的真正代價

不是程式碼變長，而是**同步負擔**：兩個地方存放同一知識，修改時必須同時更新兩處。總有一處會落後，形成 bug 的溫床。

## 邊界與爭議

**DRY vs. 過度抽象**：三次才抽象（Rule of Three）是常見的務實修正——複製一次尚可，複製第三次才考慮抽象。過早 DRY 可能導致不必要的耦合。

**DRY vs. WET**（Write Everything Twice）：有些工程師主張在理解問題前，允許重複。「WET 程式碼更容易刪除；DRY 程式碼更難修改。」

## 相關概念

- [[concepts/orthogonality]] — 正交性：DRY 的系統層表達，組件間應彼此獨立
- [[concepts/single-responsibility-principle]] — SRP：每個模組只有一個改變的理由，與 DRY 互補
- [[concepts/technical-debt]] — 違反 DRY 是最常見的技術債來源之一

## 出現在以下來源

- [[sources/pragmatic-programmer]] — 第七章，核心原則，提出四種重複分類
- [[sources/clean-code]] — Martin 的「避免重複」（Avoid Duplication）與 DRY 高度重疊，以「命名一致性」角度補充
