---
title: Artificial Intelligence — A Modern Approach（AIMA）第四版
type: source
tags: [ai, machine-learning, deep-learning, search, reasoning, agents, nlp, ethics]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/Artificial.Intelligence.A.Modern.Approach.4th.Edition.Peter.Norvig. Stuart.Russell.Pearson.9780134610993.EBooksWorld.ir.pdf
author: Stuart Russell & Peter Norvig
year: 2020（第四版）/ 1995（初版）
chapters: 28 章，7 大部分
pages: 1127
---

# Artificial Intelligence — A Modern Approach（AIMA）第四版

## 一句話總結

AI 的核心框架是**理性代理人（Rational Agent）**：在任何環境下，做出使預期效用最大化的行動——這個統一觀點串起了搜尋、推理、學習、感知、自然語言等所有 AI 子領域。

---

## 核心論點

### 1. AI 的四種定義
Russell & Norvig 將 AI 研究分成四個象限，兩個維度：
- 「像人類」vs「理性地」
- 「思考」vs「行動」

| | 像人類（Human-like） | 理性地（Rationally） |
|---|---|---|
| **思考** | 思考像人類（認知科學）| 理性地思考（邏輯推論） |
| **行動** | 行動像人類（圖靈測試）| **理性地行動（本書立場）** |

AIMA 選擇「**理性地行動**」作為統一框架，因為：
- 不需要模擬人類（人類本身就不總是理性的）
- 可以有精確的數學定義與衡量標準
- 涵蓋比「正確推論」更廣的行為（如反射動作也可以是理性的）

### 2. 理性代理人框架（Rational Agent Framework）
全書的核心概念：

> **理性代理人的定義**：對於每個可能的感知序列（percept sequence），理性代理人應選擇一個預期能最大化績效衡量（performance measure）的行動，根據感知序列所提供的證據以及代理人的內建知識。

**PEAS 框架**（分析任務環境的工具）：
- **P**erformance measure：成功的衡量標準
- **E**nvironment：代理人所在的環境
- **A**ctuators：代理人可執行的動作
- **S**ensors：代理人感知環境的方式

範例——自動駕駛計程車：
| PEAS 元素 | 內容 |
|-----------|------|
| P（績效） | 安全、快速、合法、舒適的行程；最大化收益 |
| E（環境） | 道路、其他車輛、行人、天氣 |
| A（動作） | 方向盤、油門、煞車、喇叭 |
| S（感知） | 攝影機、雷達、GPS、速度計 |

**理性 ≠ 完美**：理性是最大化**預期**績效，不是**實際**績效（無法預見的事不算失誤）。

### 3. AI 的七大基礎學科
AIMA 梳理出 AI 的智識根源，涵蓋：
- **哲學**：亞里斯多德的形式邏輯、笛卡兒的心身問題、功利主義
- **數學**：形式邏輯、機率論、計算理論
- **經濟學**：效用理論（Utility Theory）、賽局理論
- **神經科學**：神經元結構、腦的計算類比
- **心理學**：行為主義、認知心理學
- **語言學**：Chomsky 的形式語法
- **控制論（Cybernetics）**：Norbert Wiener 的回饋控制理論

### 4. AI 的歷史循環
書中梳理出 AI 發展的週期性模式：

```
樂觀期 → 過度承諾 → AI 冬天 → 新典範崛起 → 再次樂觀
```

重要里程碑：
- **1956**：達特茅斯會議，AI 作為一個領域正式誕生（McCarthy、Minsky、Shannon）
- **1966–1973**：第一個 AI 冬天，機器翻譯、感知機失敗
- **1980s**：專家系統（Expert Systems）熱潮，然後又冬天
- **1986**：反向傳播（Backpropagation）重新發現
- **1997**：Deep Blue 擊敗西洋棋世界冠軍 Kasparov
- **2012**：AlexNet，深度學習時代開始
- **2016**：AlphaGo 擊敗 Lee Sedol（圍棋 Move 37 事件）
- **2020s**：大型語言模型（LLMs）、GPT 系列

### 5. 三大問題解決典範
書的前半部（問題解決與推理）以演算法為核心：

**搜尋演算法（Search）**：
- 無資訊搜尋：BFS（廣度優先）、DFS（深度優先）、一致代價搜尋
- 有資訊搜尋：**A\* 演算法**（利用啟發式函數 h(n) 保證最優解）
- 對抗搜尋：Minimax、Alpha-Beta 剪枝、蒙地卡羅樹搜尋（MCTS）

**邏輯推論（Logical Reasoning）**：
- 命題邏輯、一階謂詞邏輯（FOL）
- 知識庫代理人（Knowledge-Based Agents）

**機率推論（Probabilistic Reasoning）**：
- 貝葉斯網路（Bayesian Networks）
- 隱馬可夫模型（Hidden Markov Models）
- 動態貝葉斯網路（Dynamic Bayesian Networks）

### 6. 機器學習與深度學習（第四版強化部分）
第四版大幅擴充了機器學習與深度學習內容：

**監督學習（Supervised Learning）**：決策樹、線性回歸/分類、SVM、整體學習

**深度學習（Deep Learning）**：
- 前饋神經網路 + 反向傳播
- CNN（卷積神經網路）：電腦視覺
- **Transformer 架構**（第 24 章）：自注意力機制、BERT、GPT 系列
- 詞嵌入（Word Embeddings）：Word2Vec、GloVe

**強化學習（Reinforcement Learning）**：
- 本質上是[[concepts/dynamic-programming]]（Bellman 方程）的延伸
- Q-learning、策略梯度（Policy Gradient）
- AlphaGo 使用 MCTS + 深度強化學習的結合

### 7. AI 安全與倫理（第四版新增核心主題）
> *"The problem of achieving agreement between our true preferences and the objective we put into the machine is called the alignment problem."*
> （中譯：讓機器的目標與我們真正的偏好一致，這個問題稱為對齊問題。）

**對齊問題（Alignment Problem）**：
- 標準模型（Standard Model）假設可以精確指定目標函數，但現實中幾乎不可能
- 自動駕駛例子：「安全到達目的地」的目標函數，如果嚴格執行，答案是「永遠待在車庫」

**主要風險類別**：
- 失業與財富不均：AI 可能取代不只「舊工作」，也取代「新工作」
- 安全關鍵應用：自動駕駛、醫療 AI 的致命錯誤
- **人工超級智慧（ASI）**：Turing（1951）、Bostrom（2014）的警告

---

## 重要概念

- [[concepts/rational-agent]] — 理性代理人：AIMA 的核心框架
- [[concepts/search-algorithms]] — 搜尋演算法（A*、BFS、MCTS）：問題解決的基礎
- [[concepts/bayesian-reasoning]] — 貝葉斯推論：不確定性下的理性決策
- [[concepts/reinforcement-learning]] — 強化學習：從環境反饋中學習最優策略
- [[concepts/alignment-problem]] — 對齊問題：如何確保 AI 目標符合人類真正的偏好
- [[concepts/dynamic-programming]] — 動態規劃：強化學習（Bellman 方程）的數學基礎（已有頁面）
- [[concepts/np-completeness]] — NP 完全性：許多 AI 規劃問題是 NP 難（已有頁面）

## 重要實體

- [[entities/stuart-russell]] — 共同作者，UC Berkeley，AI 安全研究先驅
- [[entities/peter-norvig]] — 共同作者，前 Google 研究總監
- [[entities/alan-turing]] — 圖靈測試提出者，AI 思想的奠基人

---

## 金句與關鍵段落

> *"AI is concerned with not just understanding but also building intelligent entities—machines that can compute how to act effectively and safely in a wide variety of novel situations."*
> （中譯：AI 不只關心理解，也關心建造智能實體——能夠在各種新情境中有效且安全地計算出如何行動的機器。）— 第一章

> *"Rationality maximizes expected performance, while perfection maximizes actual performance."*
> （中譯：理性最大化預期績效，完美最大化實際績效。）— 第二章，理性 ≠ 完美

> *"A rational agent should be autonomous—it should learn what it can to compensate for partial or incorrect prior knowledge."*
> （中譯：理性代理人應該是自主的——它應該盡可能學習，以補償不完整或不正確的先驗知識。）— 第二章

> *"In the early period of AI it seemed plausible that new forms of symbolic computation made much of classical theory obsolete. This led to a form of isolationism in which AI became largely separated from the rest of computer science. This isolationism is currently being abandoned."*
> （中譯：AI 早期，符號計算彷彿能讓古典理論過時。這導致了一種孤立主義，讓 AI 與電腦科學其他領域脫節。這種孤立主義正在被放棄。）— 第一章歷史回顧，McAllester（1998）

---

## 與其他來源的關聯

- 強化 [[sources/clrs]] 的論點：A* 搜尋用到漸進記號（O 分析）；強化學習（Bellman 方程）是[[concepts/dynamic-programming]]的直接延伸；許多 AI 規劃問題是 NP 完全的（→[[concepts/np-completeness]]）
- 呼應 [[sources/mythical-man-month]] 的論點：Brooks「沒有銀彈」的本質困難概念，在 AIMA 的對齊問題（Alignment Problem）中找到具體實例——為 AI 設定正確目標函數，本質上是個無法完全解決的難題
- 對比 [[sources/clean-code]] 與 [[sources/pragmatic-programmer]]：前兩本著重**人寫的程式碼的品質**，AIMA 著重**機器自己學習的系統的設計**——代表了兩種截然不同的軟體創造哲學
- 預期關聯 [[sources/sicp]]（待收錄）：SICP 的計算模型（Lambda calculus）與 AIMA 的邏輯代理人有深刻的理論連結

---

## 待深探問題

1. Transformer 架構（第 24 章）讓 LLM 成為可能——這是否打破了 Brooks 的「沒有銀彈」預測？還是本質困難依然存在，只是被轉移了？
2. 「理性代理人」框架是否足以描述 LLM？LLM 沒有明確的「感知序列」和「行動」，更像是一個靜態函數。
3. 對齊問題的技術解法（RLHF、Constitutional AI）是否已有系統性的理論框架？AIMA 的「輔助遊戲（Assistance Games）」方向是否可行？
4. AlphaGo Move 37 作為「創造力」的例子——機器是否真的在「創造」，還是只是高維度統計？
5. 強化學習（AIMA Ch.22）與動態規劃（CLRS Ch.14）：同樣的 Bellman 方程，在確定性環境（CLRS）vs 隨機環境（AIMA）下的差異？
