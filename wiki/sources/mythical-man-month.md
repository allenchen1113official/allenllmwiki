---
title: The Mythical Man-Month — Essays on Software Engineering
type: source
tags: [software-engineering, project-management, team-dynamics, classic]
created: 2026-04-06
updated: 2026-04-06
source_path: raw/CS/Top 10 CS Book/Brooks 1974 The Mythical Man-Month- Essays on Software Engineering, Anniversary Edition (2nd Edition).pdf
author: Frederick P. Brooks Jr.
year: 1975（初版）/ 1995（20週年版）
---

# The Mythical Man-Month

## 一句話總結

軟體工程的根本困難在於其本質複雜性，而非工具或方法論的不足——用人月來衡量軟體進度，是一個危險的神話。

---

## 核心論點

### 1. 人月謬誤（The Mythical Man-Month）
Brooks 最著名的論點：**人月不是可互換的資源**。
- 工作量（man-months）≠ 時間 × 人數
- 原因：軟體任務通常有**循序依賴**（sequential constraints），無法無限平行化
- 追加人手到落後的專案，只會讓它更晚完成（Brooks' Law）

> *「向落後的軟體專案追加人手，只會讓它更加落後。」*
> — Brooks' Law（本書最著名的一句話）

### 2. 焦油坑（The Tar Pit）
大型系統程式設計像掉進焦油坑：
- 做出來的東西能跑，但每前進一步都異常費力
- 「程式」容易寫，「程式產品」（可用、可維護、有文件）卻難十倍
- 四種產品複雜度：程式 → 程式產品 → 程式系統 → 程式系統產品

### 3. 外科手術隊（The Surgical Team）
Brooks 提出的理想開發團隊模型：
- 由一位頂尖工程師（外科醫生）主導架構與關鍵決策
- 其他成員作為支援角色（副手、文件員、工具師等）
- 目的：保持概念完整性（Conceptual Integrity），避免設計由委員會稀釋

### 4. 概念完整性（Conceptual Integrity）
Brooks 認為這是**系統設計最重要的特質**：
- 整個系統必須體現一個統一的設計哲學
- 寧可少一些功能，也要保持一致的概念
- 這也是為何一位強大的架構師勝過十個委員會

### 5. 沒有銀彈（No Silver Bullet）— 20週年版新增
1986 年的著名論文，提出兩種困難的區分：
- **本質困難**（Essential）：軟體本身的複雜、變動、不可見、不一致
- **意外困難**（Accidental）：工具、語言、環境帶來的摩擦

結論：**沒有任何技術突破能在十年內讓軟體生產力提升一個數量級**。

---

## 重要概念

- [[concepts/brooks-law]] — Brooks' Law：追加人手只會讓落後的專案更晚
- [[concepts/conceptual-integrity]] — 概念完整性：系統設計最高指導原則
- [[concepts/no-silver-bullet]] — 沒有銀彈：本質困難 vs. 意外困難
- [[concepts/second-system-effect]] — 第二系統效應：工程師做第二個系統時的過度設計傾向
- [[concepts/technical-debt]] — 技術債（間接相關，Brooks 早期形式）

## 重要實體

- [[entities/fred-brooks]] — 作者，IBM System/360 OS 的專案經理
- [[entities/books/mythical-man-month]] — 本書實體頁（出版資訊、版本、影響力）

---

## 金句與關鍵段落

> *"All programmers are optimists."*
> （中譯：所有的程式設計者都是樂觀主義者。）— 第一章

> *"Conceptual integrity is the most important consideration in system design. It is better to have a system omit certain anomalous features and improvements, but to reflect one set of design ideas, than to have one that contains many good but independent and uncoordinated ideas."*
> （中譯：概念完整性是系統設計最重要的考量。寧可讓系統省略某些奇特的功能和改進，也要反映一套設計思想，勝過包含許多優秀但各自獨立、缺乏協調的想法。）— 第四章

> *"How does a project get to be a year late? One day at a time."*
> （中譯：一個專案是怎麼晚了一年的？一天一天晚的。）— 第十四章

> *"The first system an engineer designs is thrown away; he designs it a second time."*
> （中譯：工程師設計的第一個系統會被丟棄；他會重新設計第二次。）— 第十一章（第二系統效應）

---

## 與其他來源的關聯

（待其他書籍收錄後填入）

- 預期強化關聯：[[sources/pragmatic-programmer]]（工藝精神互補）
- 預期強化關聯：[[sources/clean-code]]（程式品質哲學相通）
- 預期對比：現代敏捷方法論（Agile 部分回應了 Brooks 的問題）

---

## 待深探問題

1. Brooks' Law 在現代小型敏捷團隊中是否仍然成立？
2. 「外科手術隊」模型與現代扁平化工程文化的張力？
3. 「沒有銀彈」發表後，AI 輔助程式設計（GitHub Copilot、LLM）是否構成反例？
4. 概念完整性在微服務架構中如何實現？
