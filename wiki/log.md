# 操作日誌

> 本日誌為只增不減的時間序列記錄。格式：`## [YYYY-MM-DD] 類型 | 標題`
> 快速查看最近 5 筆：`grep "^## \[" wiki/log.md | tail -5`

---

## [2026-04-06] setup | Wiki 初始化建立

**操作：** 初始化整個 LLM Wiki 系統架構

**建立的檔案：**
- `CLAUDE.md` — Schema 規則文件（v1.0）
- `wiki/index.md` — 內容目錄
- `wiki/log.md` — 本操作日誌
- `wiki/overview.md` — 整體綜覽（空白模板）
- 目錄結構：`wiki/sources/`、`wiki/concepts/`、`wiki/entities/books/`、`wiki/queries/`

**重要決策：**
- 語言：全程繁體中文
- 主題定位：CS 經典書籍知識庫
- 已識別 10 本待收錄書籍，位於 `raw/CS/Top 10 CS Book/`
- Slug 規則：英文小寫 + 連字號

**待完成：**
- ~~第一本書的 ingest~~ → 完成（見下方）

---

## [2026-04-06] ingest | The Mythical Man-Month（示範文摘）

**操作：** 建立示範文摘，供 Allen 確認 wiki 格式方向

**建立的頁面：**
- `wiki/sources/mythical-man-month.md` — 原始資料摘要（基於書籍已知內容，待 PDF 工具就緒後補全）
- `wiki/entities/fred-brooks.md` — Fred Brooks 人物頁
- `wiki/concepts/brooks-law.md` — Brooks' Law 概念頁
- `wiki/concepts/conceptual-integrity.md` — 概念完整性頁
- `wiki/concepts/no-silver-bullet.md` — 沒有銀彈概念頁
- `wiki/index.md` — 更新索引

**重要決策：**
- 示範文摘基於 Brooks 著作的廣為人知內容製作，非直接讀取 PDF
- poppler 安裝中，完成後可直接讀取 PDF 補全細節
- 格式確認後，將以相同流程收錄其餘 9 本書

**格式確認結果（Allen 2026-04-06）：**
- 金句：加英文原文，格式為英文在上、中譯在下
- 斷連概念頁：立即建立佔位頁（方案 b）
- 深度分工：摘要頁列論點＋連結，細節由概念頁承載（方案 A）

---

## [2026-04-07] ingest | AI: A Modern Approach（AIMA）第四版

**操作：** 正式收錄 AIMA，直接讀取 PDF（1127 頁，pypdf 解析）

**建立的頁面：**
- `wiki/sources/ai-modern-approach.md`
- `wiki/entities/stuart-russell.md`
- `wiki/entities/peter-norvig.md`
- `wiki/entities/alan-turing.md`
- `wiki/concepts/rational-agent.md`
- `wiki/concepts/search-algorithms.md`
- `wiki/concepts/bayesian-reasoning.md`
- `wiki/concepts/reinforcement-learning.md`
- `wiki/concepts/alignment-problem.md`

**修改的頁面：**
- `wiki/overview.md` — 首次加入跨書核心論點（三大主題）
- `wiki/concepts/dynamic-programming.md` — 補充與 RL（Bellman 方程）的連結
- `wiki/concepts/np-completeness.md` — 補充 AI 規劃問題是 NP 難的關聯

**重要發現：**
- AIMA 是唯一同時連接「軟體工程哲學群」與「演算法理論群」的書——搜尋演算法直接引用 CLRS 的圖演算法；對齊問題是 Brooks「沒有銀彈」的 AI 版本
- 強化學習（Bellman 方程）= 動態規劃（CLRS）的隨機環境延伸，跨書連結已建立
- AIMA 第四版（2020）已收錄 Transformer 架構（Ch.24），這是目前 LLM 時代的核心
- overview.md 首次有了實質性的跨書綜合論點，標誌 wiki 進入「知識整合」階段

---

## [2026-04-07] ingest | Introduction to Algorithms（CLRS）第四版

**操作：** 正式收錄 CLRS，直接讀取 PDF（1312 頁，pypdf 成功解析）

**建立的頁面：**
- `wiki/sources/clrs.md`
- `wiki/entities/thomas-cormen.md`
- `wiki/concepts/asymptotic-notation.md`
- `wiki/concepts/divide-and-conquer.md`
- `wiki/concepts/dynamic-programming.md`
- `wiki/concepts/greedy-algorithms.md`
- `wiki/concepts/np-completeness.md`

**重要發現：**
- CLRS 第四版新增機器學習章節（Ch.33）+ 平行演算法（Ch.26）+ 線上演算法（Ch.27）+ 二部圖匹配（Ch.25），顯示演算法教科書正在回應 AI 時代的需求
- NP 完全性概念與 Brooks「沒有銀彈」的本質困難論述形成深刻的跨書連結：NPC 是「本質困難」的數學版本
- 動態規劃與強化學習（Bellman 方程）的連結，預期在收錄 AI: A Modern Approach 後進一步深化
- pdfminer 無法解析此 PDF（加密/特殊格式），改用 pypdf 成功

---

## [2026-04-07] ingest | Clean Code（Robert C. Martin）

**操作：** 正式收錄 Clean Code，直接讀取 PDF

**建立的頁面：**
- `wiki/sources/clean-code.md`
- `wiki/entities/robert-martin.md`
- `wiki/concepts/boy-scout-rule.md`
- `wiki/concepts/single-responsibility-principle.md`
- `wiki/concepts/software-craftsmanship.md`（與 PP 共享）

**修改的頁面：**
- `wiki/concepts/technical-debt.md` — 升級為完整頁，加入 Clean Code 論述

**重要發現：**
- Clean Code 第一章直接引用了 Pragmatic Programmer 的「破窗理論」——兩書的跨引用已在 wiki 中體現
- LeBlanc's Law（「之後 = 永遠不」）是 Clean Code 的核心金句，值得單獨列出

---

## [2026-04-07] ingest | The Pragmatic Programmer（Hunt & Thomas）

**操作：** 正式收錄 The Pragmatic Programmer，直接讀取 PDF

**建立的頁面：**
- `wiki/sources/pragmatic-programmer.md`
- `wiki/entities/andrew-hunt.md`
- `wiki/entities/david-thomas.md`
- `wiki/concepts/dry-principle.md`
- `wiki/concepts/broken-windows-theory.md`
- `wiki/concepts/orthogonality.md`
- `wiki/concepts/tracer-bullets.md`
- `wiki/concepts/software-craftsmanship.md`（CC 與 PP 共享）

**重要發現：**
- 三本書（MMM、CC、PP）的作者圈高度重疊：Hunt、Thomas、Martin 都是 Agile Manifesto 簽署人，且相互引用
- 「破窗理論」是 PP → CC 的直接影響，wiki 已建立雙向連結
- DRY 的定義比「不複製貼上」廣得多，是知識層的原則

---

## [2026-04-07] ingest | SICP（Structure and Interpretation of Computer Programs）

**操作：** 正式收錄 SICP 第二版，pypdf 解析（883 頁）

**建立的頁面：**
- `wiki/sources/sicp.md`
- `wiki/entities/harold-abelson.md`
- `wiki/entities/gerald-sussman.md`
- `wiki/concepts/abstraction.md` — 三層抽象理論（程序、資料、語言）
- `wiki/concepts/higher-order-functions.md` — map/filter/reduce 的理論根源
- `wiki/concepts/metalinguistic-abstraction.md` — 透過設計語言控制複雜性

**重要發現：**
- SICP 的「程式是寫給人讀的」（1984）比 Clean Code（2008）早了 24 年，是整個工藝運動的思想源頭
- 三層抽象理論（程序→資料→語言）為跨書的「抽象」主題提供了最系統化的理論框架
- 元語言抽象（regex = 有限自動機的 DSL）將 SICP 與計算理論（Sipser）直接連結
- SICP 的函數式哲學 vs. OOP 的狀態管理，是整個 CS 歷史上最持久的設計哲學爭議

---

## [2026-04-07] ingest | Computer Networking：Principles, Protocols and Practice

**操作：** 正式收錄 Computer Networking 第三版（413 頁）

**建立的頁面：**
- `wiki/sources/computer-networking.md`
- `wiki/entities/olivier-bonaventure.md`
- `wiki/concepts/osi-model.md` — OSI 七層 vs. TCP/IP 四層分層架構
- `wiki/concepts/tcp-ip.md` — 在不可靠基礎上建構可靠傳輸的機制
- `wiki/concepts/dns.md` — 域名系統（佔位頁）

**重要發現：**
- TCP/IP 分層是「正交設計」（PP）在工業規模的最完整實現——每層真正獨立演進
- 路由協議（OSPF）直接使用 Dijkstra 演算法（CLRS），演算法教科書的內容驅動了網際網路基礎設施
- HTTP/3（QUIC）跨層優化案例：打破嚴格分層換取效能，是抽象 vs. 效能張力的最新範例

---

## [2026-04-07] ingest | Data Science for Business

**操作：** 正式收錄 Data Science for Business（Provost & Fawcett，2013，409 頁）

**建立的頁面：**
- `wiki/sources/data-science-for-business.md`
- `wiki/entities/foster-provost.md`
- `wiki/entities/tom-fawcett.md`
- `wiki/concepts/data-analytic-thinking.md` — 商業問題→資料問題的結構化框架
- `wiki/concepts/overfitting.md` — 過擬合：學到噪音而非規律
- `wiki/concepts/confusion-matrix.md` — 分類評估工具（佔位頁）

**重要發現：**
- 本書是唯一以「商業思維」為核心的書，彌補了技術書單在「問題定義」層面的缺口
- 「顧問颶風法蘭西絲」案例：正確的問題框架比任何演算法都重要——與 Brooks 的「本質困難」呼應
- 過擬合概念連接 AIMA（機器學習章節），並揭示「學習代替設計」的根本限制

---

## [2026-04-07] ingest | Coders at Work

**操作：** 正式收錄 Coders at Work（Peter Seibel，2009，636 頁）

**建立的頁面：**
- `wiki/sources/coders-at-work.md`
- `wiki/entities/peter-seibel.md`
- `wiki/entities/donald-knuth.md` — TAOCP 作者，演算法分析之父
- `wiki/entities/ken-thompson.md` — Unix/C/UTF-8/Go 發明者

**重要發現：**
- 所有受訪者共同強調「閱讀程式碼」的重要性——這是工藝書（CC/PP）的田野驗證
- Knuth 和 Thompson 的對比：同等偉大但截然不同的工程風格，說明「優秀工程師」沒有唯一路徑
- Coders at Work 是整個書單中唯一的「定性研究」——其他 9 本書提供理論，本書提供真實工程師的人生驗證

---

## [2026-04-07] ingest | Introduction to the Theory of Computation（Sipser）

**操作：** 正式收錄 Sipser 計算理論（第二版，98 頁主體 + 附錄）

**建立的頁面：**
- `wiki/sources/theory-of-computation.md`
- `wiki/entities/michael-sipser.md`
- `wiki/concepts/automata-theory.md` — DFA/PDA/TM 計算能力層次
- `wiki/concepts/turing-machine.md` — 圖靈機與 Church-Turing 論題
- `wiki/concepts/decidability.md` — 停機問題不可判定性的對角線論證

**修改的頁面：**
- `wiki/concepts/np-completeness.md` — 加入 Sipser 的計算複雜度理論連結
- `wiki/entities/alan-turing.md` — 加入與 Sipser 書的連結

**重要發現：**
- 停機問題不可判定 = 計算的終極邊界：靜態分析工具（lint、型別檢查器）是在這個邊界上工作的保守近似
- 哥德爾不完備定理（數學）和 Turing 停機問題（計算）在 1930 年代幾乎同時出現，揭示了數學和計算的雙重限制
- Rice 定理進一步說明：無法一般性地判斷任何程式的行為——「程式驗證」問題是本質困難的計算理論版本

---

## [2026-04-07] update | 完成全部 10 本書收錄，更新綜覽與索引

**操作：** 收錄最後 5 本書後，更新 overview.md 和 index.md

**修改的頁面：**
- `wiki/overview.md` — 全面更新為 10 本書的完整跨書綜合，新增主題四（學習代替設計）和主題五（計算的物理限制與人文意義）
- `wiki/index.md` — 統計更新為 10 源頁 / 35 概念頁 / 17 實體頁

**Wiki 當前狀態：**
- **10 本書** 全部收錄完畢
- **35 個概念頁**（含 4 個佔位頁待補全：second-system-effect, dns, confusion-matrix）
- **17 個實體頁**
- **5 個跨書主題** 在 overview.md 系統整合

---

## [2026-04-06] update | 格式確認後更新示範文摘

**操作：** 依 Allen 確認的格式規則更新示範文摘與 Schema

**修改的檔案：**
- `CLAUDE.md` — 新增「格式規則（已確認）」區塊，寫入三條正式規則
- `wiki/sources/mythical-man-month.md` — 金句補上英文原文
- `wiki/concepts/second-system-effect.md` — 新增佔位頁
- `wiki/concepts/technical-debt.md` — 新增佔位頁
