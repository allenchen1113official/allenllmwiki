# Wiki 索引

> 本索引由 LLM Wiki Agent 自動維護。每次新增或修改頁面後更新。
> 使用方式：查詢前先讀此頁，找到相關頁面後再深入閱讀。

**統計：** 10 個原始資料摘要 ｜ 35 個概念頁 ｜ 17 個實體頁 ｜ 0 個查詢歸檔
**最後更新：** 2026-04-07

---

## 綜覽

| 頁面 | 說明 |
|------|------|
| [[overview]] | 整體知識庫的核心論點與全局綜覽（10 本書完整整合） |

---

## 原始資料摘要（sources/）

| 頁面 | 作者 | 年份 | 核心主題 |
|------|------|------|---------|
| [[sources/mythical-man-month\|The Mythical Man-Month]] | Fred Brooks | 1975/1995 | 軟體管理、複雜性、Brooks' Law |
| [[sources/clean-code\|Clean Code]] | Robert C. Martin | 2008 | 程式品質、工藝、命名、函式 |
| [[sources/pragmatic-programmer\|The Pragmatic Programmer]] | Hunt & Thomas | 2000 | DRY、破窗、務實主義 |
| [[sources/clrs\|Introduction to Algorithms（CLRS）]] | Cormen et al. | 2022 | 演算法、資料結構、複雜度理論 |
| [[sources/ai-modern-approach\|AI: A Modern Approach（AIMA）]] | Russell & Norvig | 2020 | 理性代理人、搜尋、ML、安全 |
| [[sources/sicp\|SICP]] | Abelson & Sussman | 1996 | 抽象、函數式程式設計、直譯器 |
| [[sources/computer-networking\|Computer Networking]] | Bonaventure et al. | 2019 | TCP/IP、協議分層、網路原理 |
| [[sources/data-science-for-business\|Data Science for Business]] | Provost & Fawcett | 2013 | 資料分析思維、商業決策、機器學習應用 |
| [[sources/coders-at-work\|Coders at Work]] | Peter Seibel | 2009 | 工程師訪談、工藝文化、程式設計哲學 |
| [[sources/theory-of-computation\|Theory of Computation]] | Michael Sipser | 2006 | 自動機、可計算性、P vs. NP |

---

## 概念頁（concepts/）

### 軟體工程與工藝

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/brooks-law\|Brooks' Law]] | 追加人手只會讓落後的專案更晚完成 | MMM |
| [[concepts/conceptual-integrity\|概念完整性]] | 系統設計最重要的特質：統一的設計哲學 | MMM |
| [[concepts/no-silver-bullet\|沒有銀彈]] | 本質困難 vs. 意外困難；無技術可讓生產力提升10倍 | MMM |
| [[concepts/second-system-effect\|第二系統效應]] | 工程師第二個系統的過度設計傾向 *(佔位)* | MMM |
| [[concepts/technical-debt\|技術債]] | 短期妥協形成的隱性維護負擔 | MMM / CC / PP |
| [[concepts/dry-principle\|DRY 原則]] | 每個知識只有一個權威來源 | PP / CC |
| [[concepts/broken-windows-theory\|破窗理論]] | 一扇破窗引發整體腐化 | PP / CC |
| [[concepts/boy-scout-rule\|童子軍規則]] | 每次讓程式碼比看到時更好一點 | CC |
| [[concepts/single-responsibility-principle\|SRP]] | 一個類別/函式只有一個改變的理由 | CC |
| [[concepts/orthogonality\|正交性]] | 組件間零耦合的設計原則 | PP |
| [[concepts/tracer-bullets\|曳光彈]] | 先建完整但精簡的端到端路徑 | PP |
| [[concepts/software-craftsmanship\|軟體工藝]] | 程式設計是需要修煉的工藝 | CC / PP |

### 抽象與程式設計基礎

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/abstraction\|抽象]] | 隱藏細節、暴露介面：控制複雜性的唯一工具 | SICP / CC / PP / CLRS |
| [[concepts/higher-order-functions\|高階函式]] | 程序作為第一類物件：map/filter/reduce 的理論根源 | SICP |
| [[concepts/metalinguistic-abstraction\|元語言抽象]] | 透過設計新語言來控制複雜性 | SICP |

### 演算法與複雜度理論

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/asymptotic-notation\|漸進記號]] | O/Ω/Θ：描述演算法效率的通用語言 | CLRS |
| [[concepts/divide-and-conquer\|分治法]] | 分解獨立子問題、遞迴解決、再合併 | CLRS |
| [[concepts/dynamic-programming\|動態規劃]] | 記憶化解決重疊子問題的最佳化典範 | CLRS / AIMA |
| [[concepts/greedy-algorithms\|貪婪演算法]] | 局部最優選擇，期望導向全局最優 | CLRS |
| [[concepts/np-completeness\|NP 完全性]] | 計算複雜度的邊界：哪些問題天生就是難的 | CLRS / AIMA / Sipser |

### 計算理論

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/automata-theory\|自動機理論]] | DFA/PDA/TM：計算能力的層次分類 | Sipser |
| [[concepts/turing-machine\|圖靈機]] | 計算的終極形式模型，Church-Turing 論題 | Sipser / AIMA |
| [[concepts/decidability\|可判定性]] | 停機問題不可判定：計算的根本限制 | Sipser |

### 網路與系統

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/osi-model\|OSI 模型]] | TCP/IP 分層架構：工業規模的抽象設計 | Networking |
| [[concepts/tcp-ip\|TCP/IP]] | 在不可靠 IP 之上建構可靠傳輸的機制 | Networking |
| [[concepts/dns\|DNS]] | 網際網路的分散式命名系統 *(待補全)* | Networking |

### 人工智慧

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/rational-agent\|理性代理人]] | AI 的統一框架：最大化預期績效的決策者 | AIMA |
| [[concepts/search-algorithms\|搜尋演算法]] | A*、BFS、MCTS：問題求解的基礎工具 | AIMA / CLRS |
| [[concepts/bayesian-reasoning\|貝葉斯推論]] | 不確定性下依據觀察更新信念的推理框架 | AIMA |
| [[concepts/reinforcement-learning\|強化學習]] | 從環境反饋中學習最優策略，DP 的隨機延伸 | AIMA / CLRS |
| [[concepts/alignment-problem\|對齊問題]] | 確保 AI 目標符合人類真正偏好的核心難題 | AIMA |

### 資料科學

| 頁面 | 一句話說明 | 來源 |
|------|-----------|------|
| [[concepts/data-analytic-thinking\|資料分析思維]] | 將商業問題結構化為資料問題的核心框架 | DS4B |
| [[concepts/overfitting\|過擬合]] | 學到了噪音而非規律：模型泛化的核心危險 | DS4B / AIMA |
| [[concepts/confusion-matrix\|混淆矩陣]] | 分類模型評估的核心工具，應填商業成本 | DS4B |

> 縮寫：MMM = Mythical Man-Month, CC = Clean Code, PP = Pragmatic Programmer, CLRS = Intro to Algorithms, AIMA = AI Modern Approach, DS4B = Data Science for Business

---

## 實體頁（entities/）

### 人物

| 頁面 | 簡介 | 相關來源 |
|------|------|---------|
| [[entities/fred-brooks\|Fred Brooks]] | IBM System/360 OS 主管，圖靈獎得主 | MMM |
| [[entities/robert-martin\|Robert C. Martin]] | Uncle Bob，SOLID 原則提出者，Agile 簽署人 | CC |
| [[entities/andrew-hunt\|Andrew Hunt]] | Pragmatic Programmers 共同創辦人，Agile 簽署人 | PP |
| [[entities/david-thomas\|David Thomas]] | DRY 原則共同提出者，Ruby 推廣者，Agile 簽署人 | PP |
| [[entities/thomas-cormen\|Thomas Cormen]] | CLRS 第一作者，Dartmouth College 教授 | CLRS |
| [[entities/stuart-russell\|Stuart Russell]] | AIMA 共同作者，AI 安全研究先驅，UC Berkeley | AIMA |
| [[entities/peter-norvig\|Peter Norvig]] | AIMA 共同作者，前 Google 研究總監 | AIMA |
| [[entities/alan-turing\|Alan Turing]] | 圖靈機、圖靈測試奠基者，AI 思想之父 | AIMA / Sipser |
| [[entities/harold-abelson\|Harold Abelson]] | MIT 教授，SICP 共同作者，Creative Commons 創辦人 | SICP |
| [[entities/gerald-sussman\|Gerald Sussman]] | MIT 教授，SICP 共同作者，Scheme 發明者 | SICP |
| [[entities/olivier-bonaventure\|Olivier Bonaventure]] | 魯汶大學教授，Computer Networking 主要作者 | Networking |
| [[entities/foster-provost\|Foster Provost]] | NYU Stern 教授，計算廣告先驅 | DS4B |
| [[entities/tom-fawcett\|Tom Fawcett]] | ROC 分析研究者，DS4B 共同作者 | DS4B |
| [[entities/peter-seibel\|Peter Seibel]] | Coders at Work 作者，技術採訪者 | Coders |
| [[entities/donald-knuth\|Donald Knuth]] | TAOCP 作者，TeX 發明者，演算法分析之父 | Coders |
| [[entities/ken-thompson\|Ken Thompson]] | Unix/C/UTF-8/Go 發明者，1983 圖靈獎 | Coders |
| [[entities/michael-sipser\|Michael Sipser]] | MIT 前數學院長，計算理論教科書作者 | Sipser |

---

## 查詢歸檔（queries/）

*尚無資料。*

---

## 待收錄資料佇列

| 書名 | 狀態 |
|------|------|
| The Mythical Man-Month | ✅ 已收錄（2026-04-06） |
| Clean Code | ✅ 已收錄（2026-04-07） |
| The Pragmatic Programmer | ✅ 已收錄（2026-04-07） |
| Introduction to Algorithms (CLRS) | ✅ 已收錄（2026-04-07） |
| AI: A Modern Approach (AIMA) | ✅ 已收錄（2026-04-07） |
| SICP | ✅ 已收錄（2026-04-07） |
| Computer Networking | ✅ 已收錄（2026-04-07） |
| Data Science for Business | ✅ 已收錄（2026-04-07） |
| Coders at Work | ✅ 已收錄（2026-04-07） |
| Introduction to Theory of Computation | ✅ 已收錄（2026-04-07） |
