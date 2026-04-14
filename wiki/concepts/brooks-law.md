---
title: Brooks' Law（布魯克斯定律）
type: concept
tags: [software-engineering, project-management, team-dynamics]
created: 2026-04-06
updated: 2026-04-06
sources: [mythical-man-month]
---

# Brooks' Law（布魯克斯定律）

## 定義

> **「向落後的軟體專案追加人手，只會讓它更加落後。」**
> — Frederick P. Brooks Jr.

## 詳細說明

新加入的成員需要：
1. **學習成本**：理解現有程式碼、架構、業務邏輯（耗費資深成員的時間）
2. **溝通開銷**：n 個人需要 n(n-1)/2 條溝通管道，人數增加通訊成本呈指數成長
3. **整合複雜度**：更多人意味著更多平行工作需要最終整合

原理上，當專案已落後，新成員反而是**淨負擔**（至少在短期內），因為舊成員必須花時間帶新人，而非交付功能。

## 例外與邊界條件

- 若任務可以**完全獨立平行化**且學習成本低，追加人手是有效的
- 早期加入（專案初期）比後期加入影響小
- 現代的文件化、測試覆蓋率良好的專案，新人學習成本較低

## 相關概念

- [[concepts/conceptual-integrity]] — 概念完整性，人多時更難維持
- [[concepts/no-silver-bullet]] — 更廣泛的軟體工程本質困難論述

## 出現在以下來源

- [[sources/mythical-man-month]] — 第二章，核心論點
