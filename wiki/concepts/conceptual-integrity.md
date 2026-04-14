---
title: 概念完整性（Conceptual Integrity）
type: concept
tags: [software-engineering, architecture, design]
created: 2026-04-06
updated: 2026-04-06
sources: [mythical-man-month]
---

# 概念完整性（Conceptual Integrity）

## 定義

> *「概念完整性是系統設計最重要的考量。寧可讓系統省略某些奇特的功能和改進，也要反映一套設計思想。」*
> — Fred Brooks

系統的所有部分，從介面到實作，必須體現**同一個設計哲學**，而不是多個設計師各自理念的混合拼貼。

## 為什麼重要

- 使用者面對一致的系統，學習成本低
- 開發者維護一致的架構，認知負擔低
- 不一致的系統會隨時間腐化，因為每個修改都帶入了不同的設計假設

## 如何達成

Brooks 的答案：**讓一個人（或極少數人）掌控架構決策**
- 「外科手術隊」模型：一位主架構師負責所有重大決策
- 不是獨裁，而是確保所有設計通過同一個「濾鏡」

## 張力與代價

- 與**民主式開發文化**有張力（現代 PR review 流程部分解決了此問題）
- 在大型分散式系統中難以維持（微服務的挑戰之一）
- 可能造成瓶頸（架構師成為單點依賴）

## 相關概念

- [[concepts/brooks-law]] — 人多更難維持概念完整性
- [[concepts/no-silver-bullet]] — 概念完整性是應對本質複雜性的工具之一

## 出現在以下來源

- [[sources/mythical-man-month]] — 第四章，核心主張
