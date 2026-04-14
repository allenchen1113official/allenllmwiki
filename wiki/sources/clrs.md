---
title: Introduction to Algorithms（CLRS）第四版
type: source
tags: [algorithms, data-structures, complexity, theory, textbook]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/Introduction.to.Algorithms.4th.Leiserson.Stein.Rivest.Cormen.MIT.Press.9780262046305.EBooksWorld.ir.pdf
author: Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein
year: 2022（第四版）/ 1990（初版）
chapters: 35 章 + 4 個附錄
pages: 1312
---

# Introduction to Algorithms（CLRS）第四版

## 一句話總結

演算法不只是技術細節——它是一種思維工具，讓我們能以精確的方式推理計算問題的**可解性**、**效率**與**正確性**。

---

## 核心論點

### 1. 演算法是一種科技（Algorithms as a Technology）
第一章的核心主張：即使硬體無限快，研究演算法仍然重要——因為**演算法效率的差距可以遠超硬體的差距**。

- 具體例子：電腦 A 速度是電腦 B 的 1000 倍，但 A 跑插入排序（O(n²)）、B 跑合併排序（O(n log n)）。排序 1000 萬個數字時，B 仍然更快。
- 隱含論點：演算法知識是每位工程師的基礎競爭力，與框架和語言無關

### 2. 漸進記號（Asymptotic Notation）——描述效率的語言
CLRS 最核心的分析工具：

| 記號 | 含義 | 直覺 |
|------|------|------|
| O(g(n)) | 上界（最多這麼慢） | 「不超過」 |
| Ω(g(n)) | 下界（至少這麼慢） | 「不少於」 |
| Θ(g(n)) | 緊界（就是這麼快/慢） | 「恰好是」 |

**為什麼重要**：在比較演算法時，常數因子會因硬體、語言而異，但漸進複雜度描述的是**規模增長時的本質行為**——這才是可跨平台比較的指標。

### 3. 三大演算法設計典範

#### 分治法（Divide and Conquer）
- 將問題拆成更小的**不重疊子問題**，遞迴解決，再合併
- 典型：合併排序 O(n log n)、Strassen 矩陣乘法
- 分析工具：遞迴樹（Recursion Tree）、主定理（Master Theorem）

#### 動態規劃（Dynamic Programming）
- 用於**有重疊子問題**的最佳化問題
- 核心策略：用表格儲存子問題解，避免重複計算（記憶化）
- 需要滿足**最佳子結構（Optimal Substructure）**：問題的最佳解包含子問題的最佳解
- 典型：最長公共子序列（LCS）、鋼棒切割、矩陣連乘

> *「動態規劃中的『Programming』指的是表格填充法，而非寫程式。」*

#### 貪婪演算法（Greedy Algorithms）
- 每一步都做**當下看起來最好的選擇**，不回頭
- 比動態規劃更快，但不總是正確——需要證明貪婪選擇性質（Greedy Choice Property）
- 典型：活動選擇問題、Huffman 編碼、最小生成樹（Kruskal/Prim）

**三者的選擇原則**：
```
能用貪婪就用貪婪（最快）
不行就用動態規劃（有重疊子問題）
不行就用分治法（子問題獨立）
```

### 4. NP 完全性（NP-Completeness）——演算法的邊界
書中最後幾章回答一個根本問題：**哪些問題天生就很難？**

- **P 類**：可在多項式時間內**解決**的問題
- **NP 類**：可在多項式時間內**驗證**解的問題
- **NP 完全**：NP 中最難的那些問題；若其中一個有多項式解，則所有 NP 都有
- **P = NP?**：電腦科學最大未解問題

**工程師視角的意義**：若你證明了一個問題是 NP 完全的，就應該**停止尋找完美演算法**，轉而設計近似演算法（Approximation Algorithm）。

### 5. 第四版的新增內容
- **Chapter 33：機器學習演算法**（聚類、梯度下降、多重權重）
- **Chapter 25：二部圖匹配**（穩定婚姻問題、匈牙利演算法）
- **Chapter 26：平行演算法**（fork-join 並行）
- **Chapter 27：線上演算法**（輸入即時到達，需即時決策）

---

## 重要概念

- [[concepts/asymptotic-notation]] — O/Ω/Θ 記號：描述演算法效率的通用語言
- [[concepts/divide-and-conquer]] — 分治法：分解獨立子問題再合併
- [[concepts/dynamic-programming]] — 動態規劃：記憶化解決重疊子問題
- [[concepts/greedy-algorithms]] — 貪婪演算法：局部最優解導向全局最優
- [[concepts/np-completeness]] — NP 完全性：計算複雜度的邊界理論

## 重要實體

- [[entities/thomas-cormen]] — 第一作者，Dartmouth College，CLRS 的 "C"
- [[entities/books/clrs]] — 本書實體頁（版本歷史、影響力）

---

## 金句與關鍵段落

> *"An algorithm is any well-defined computational procedure that takes some value, or set of values, as input and produces some value, or set of values, as output in a finite amount of time."*
> （中譯：演算法是任何明確定義的計算程序，在有限時間內，接受某些值作為輸入，產生某些值作為輸出。）— 第一章 1.1 節

> *"Having a solid base of algorithmic knowledge and technique is one characteristic that separates the truly skilled programmer."*
> （中譯：擁有扎實的演算法知識與技巧，是真正優秀的程式設計師有別於其他人的特質之一。）— 第一章 1.2 節

> *"Although you can use this book as a cookbook for algorithms, you might someday encounter a problem for which you cannot readily find a published algorithm."*
> （中譯：雖然你可以把這本書當作演算法食譜，但有一天你可能會遇到找不到現成演算法的問題——這正是你需要設計自己的演算法的時候。）— 第一章 1.1 節

---

## 與其他來源的關聯

- 強化 [[sources/mythical-man-month]] 的論點：Brooks 說沒有銀彈，但 CLRS 展示演算法選擇本身就是巨大的生產力槓桿——選對演算法可以比選對硬體更有效（→ [[concepts/no-silver-bullet]]）
- 對比 [[sources/clean-code]] 與 [[sources/pragmatic-programmer]]：前兩本關注**程式的可讀性與可維護性**，CLRS 關注**計算的理論效率**——是互補的兩個維度
- 預期關聯 [[sources/sicp]]（待收錄）：SICP 從計算思維角度出發，CLRS 從演算法分析角度出發，同一個計算問題的兩種視角
- 預期關聯 [[sources/ai-modern-approach]]（待收錄）：AI 中的搜尋演算法（BFS/DFS/A*）、動態規劃（強化學習）直接使用 CLRS 的基礎

---

## 待深探問題

1. 漸進記號隱藏了常數因子——在實際工程中，O(n²) 有時比 O(n log n) 更快（n 很小時），如何做工程決策？
2. 動態規劃與遞迴 + 記憶化（memoization）在實踐上的差異？
3. 第四版新增的機器學習章節（梯度下降、聚類）與 AI: A Modern Approach 中的內容有何異同？
4. NP 完全問題的近似演算法在現代 AI/LLM 時代（神經網路近似）是否有新的解法思路？
5. 線上演算法（Online Algorithms）與即時系統設計的關聯？
