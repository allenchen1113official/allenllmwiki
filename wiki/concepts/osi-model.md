---
title: OSI 模型與 TCP/IP 分層架構
type: concept
tags: [networking, protocols, abstraction, tcp-ip]
created: 2026-04-07
updated: 2026-04-07
sources: [computer-networking]
---

# OSI 模型與 TCP/IP 分層架構

## 定義

OSI 模型（Open Systems Interconnection）是將網路通訊切分為七個邏輯層次的參考模型，每層只與鄰層溝通，各自獨立演進。TCP/IP 是實際部署的四層簡化實現。

## 詳細說明

### OSI 七層 vs. TCP/IP 四層

| OSI 層次 | 名稱 | TCP/IP 對應 | 代表協議 |
|---------|------|------------|---------|
| 7 | 應用層（Application） | 應用層 | HTTP, DNS, SMTP |
| 6 | 表示層（Presentation） | 應用層 | TLS, ASCII |
| 5 | 會話層（Session） | 應用層 | RPC |
| 4 | 傳輸層（Transport） | 傳輸層 | TCP, UDP |
| 3 | 網路層（Network） | 網際網路層 | IP, ICMP |
| 2 | 資料鏈結層（Data Link） | 網路介面層 | Ethernet, Wi-Fi |
| 1 | 實體層（Physical） | 網路介面層 | 電纜, 光纖, 無線電 |

OSI 是**理論參考模型**；TCP/IP 是**有機成長的實際實現**。實際工程中以 TCP/IP 為準，OSI 用於教學和思考框架。

### 分層的核心原則

1. **封裝（Encapsulation）**：每一層將上層資料包裝成自己的格式，加上 header（控制資訊），傳給下層。接收端逐層拆包。

2. **服務介面（Service Interface）**：每層只透過定義好的介面使用下層服務，不需要知道下層實現細節——這是[[concepts/abstraction]]在網路設計中的完整實現。

3. **獨立演進**：HTTP/1.1 → HTTP/2 → HTTP/3（QUIC）的演進，底層 TCP 不需要改變。反之，Wi-Fi 的演進（802.11n → 802.11ac → 802.11ax），上層協議不受影響。

### 為何 TCP/IP 勝出 OSI？

- OSI 是委員會設計的「理想」協議棧，TCP/IP 是研究人員解決實際問題的產物
- ARPANET 已在用 TCP/IP，網路效應使其成為事實標準
- OSI 過於複雜（七層），TCP/IP 更務實（四層）
- 這個案例常被引用：「夠好的解方 + 早期採用」勝過「更好的設計 + 晚到」

## 相關概念

- [[concepts/tcp-ip]] — TCP 協議的可靠性機制細節
- [[concepts/abstraction]] — 分層架構是抽象原則的大規模工程應用
- [[concepts/orthogonality]] — 每層正交獨立，符合正交設計原則

## 出現在以下來源

- [[sources/computer-networking]] — 全書的組織框架，第一章即建立分層概念

## 演進與矛盾

- **HTTP/3 跨層**：QUIC 協議在 UDP 上重新實現了連線管理，某種程度上是「跨層優化」——打破了嚴格分層的哲學，但帶來顯著效能提升
- **分層的成本**：每次封裝/拆包都有效能代價，高效能網路系統（如 DPDK）會繞過作業系統網路棧，直接操作更底層——抽象 vs. 效能的永恆張力
