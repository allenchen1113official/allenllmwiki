---
title: Clean Code — A Handbook of Agile Software Craftsmanship
type: source
tags: [software-engineering, code-quality, craftsmanship, agile, refactoring]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/Clean.Code.A.Handbook.of.Agile.Software.Craftsmanship.pdf
author: Robert C. Martin（Uncle Bob）及 Object Mentor 團隊
year: 2008
chapters: 17
---

# Clean Code — A Handbook of Agile Software Craftsmanship

## 一句話總結

寫出整潔的程式碼不是選項，而是專業主義的基本義務——因為**唯一能快速前進的方式，就是隨時保持程式碼整潔**。

---

## 核心論點

### 1. 糟糕程式碼的真實代價（The Total Cost of Owning a Mess）
Martin 用一個真實案例開場：一家公司因程式碼混亂而倒閉。
- 技術債累積後，生產力會漸近趨零（asymptotically approaching zero）
- 當生產力崩潰，管理層的本能反應是「加人」——但這只製造更多混亂
- 最終往往走向「天空中的大重構」（The Grand Redesign in the Sky）：耗時數年、往往重蹈覆轍
- 核心洞見：**「之後再清理」等於永遠不清理（Later equals never — LeBlanc's Law）**

### 2. 什麼是整潔的程式碼？
Martin 訪問了數位大師，整理出共同主題：
- **Bjarne Stroustrup（C++ 之父）**：整潔的程式碼是優雅的，只做一件事，讓 bug 無處躲藏
- **Dave Thomas（Pragmatic Programmer 作者）**：可被其他人閱讀和改善；有測試
- **Ward Cunningham（Wiki 發明者）**：讀完每個常式後，你都能猜到它屬於哪個系統——看起來像是為解決問題而生

### 3. 有意義的命名（Meaningful Names）
命名是程式碼中最頻繁的設計決策：
- 名稱應揭示意圖（Intention-Revealing）：`daysSinceCreation` 勝過 `d`
- 避免誤導（Disinformation）：不要用 `accountList` 存非 List 型別的東西
- 每個概念一個詞，全書一致：不要同時用 `fetch`、`retrieve`、`get`

### 4. 函式（Functions）
- **函式應該只做一件事**（Do One Thing）
- 越短越好：理想情況下 5-10 行
- 函式的參數越少越好（0 最好，超過 3 個需要重新審視）
- 副作用（Side Effects）是謊言：函式名稱承諾一件事，卻偷偷做了另一件

### 5. 童子軍規則（The Boy Scout Rule）
> 讓你離開時的營地比你到達時更乾淨。

應用到程式碼：每次碰到一段程式碼，就讓它比你看到時稍微更好一點——改個變數名、拆出一個過長的函式、移除一個重複。持續、增量的改善勝過一次性的大重構。

### 6. 注解（Comments）
Martin 的強烈立場：**注解是程式設計失敗的標誌**。
- 好的程式碼應該自我說明（self-documenting）
- 若需要注解來解釋「做什麼」，通常代表命名或結構有問題
- 唯一值得寫的注解：解釋「為什麼」這樣做，特別是非直觀的決策

### 7. 測試驅動開發（TDD）的隱含立場
書中雖非 TDD 教學，但全書預設了測試文化：
- 整潔的程式碼必須有測試（Dave Thomas 的定義）
- 測試讓重構成為可能，重構讓程式碼保持整潔——三者缺一不可

---

## 重要概念

- [[concepts/boy-scout-rule]] — 童子軍規則：每次讓程式碼比看到時更好
- [[concepts/single-responsibility-principle]] — SRP：函式/類別只做一件事
- [[concepts/technical-debt]] — 技術債：糟糕程式碼即是技術債的累積
- [[concepts/software-craftsmanship]] — 軟體工藝：程式設計是一門需要修煉的工藝

## 重要實體

- [[entities/robert-martin]] — Robert C. Martin（Uncle Bob），作者，Agile Manifesto 簽署人
- [[entities/books/clean-code]] — 本書實體頁

---

## 金句與關鍵段落

> *"The only way to go fast is to go well."*
> （中譯：唯一能快速前進的方式，就是做好。）— 第一章

> *"Later equals never."*
> （中譯：之後等於永遠不。）— 第一章，引用 LeBlanc's Law

> *"Leave the campground cleaner than you found it."*
> （中譯：讓你離開時的營地比你到達時更乾淨。）— 第一章，童子軍規則

> *"A function should do one thing. It should do it well. It should do it only."*
> （中譯：函式應該只做一件事。要把它做好。而且只做那件事。）— 第三章

> *"Comments are, at best, a necessary evil."*
> （中譯：注解充其量是必要之惡。）— 第四章

---

## 與其他來源的關聯

- 強化 [[sources/mythical-man-month]] 的論點：技術債的累積正是 Brooks 描述的「焦油坑」現象
- 強化 [[sources/pragmatic-programmer]] 的論點：DRY 原則與 Martin 的「避免重複」高度重疊；「破窗理論」在 Clean Code 中被直接引用（Pragmatic Dave Thomas 的比喻）
- 對比：Clean Code 較具體操作性（命名、函式長度）；Pragmatic Programmer 較哲學性和宏觀

---

## 待深探問題

1. LeBlanc's Law「之後等於永遠不」在有紀律的團隊（有 sprint review、tech debt backlog）中是否仍成立？
2. 「函式應只做一件事」與現代 FP（函數式程式設計）的組合概念有什麼關係？
3. Martin 對注解的強硬立場是否適用於所有語境（公開 API、數學演算法等）？
4. 書中範例以 Java 為主，這些原則在動態語言（Python、JavaScript）的適用性？
