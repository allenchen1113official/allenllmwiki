---
title: TCP/IP 協議與可靠傳輸
type: concept
tags: [networking, tcp, reliability, protocols]
created: 2026-04-07
updated: 2026-04-07
sources: [computer-networking]
---

# TCP/IP 協議與可靠傳輸

## 定義

TCP（Transmission Control Protocol）是建立在不可靠 IP 層之上的可靠傳輸協議，透過序號、確認（ACK）、重傳、流量控制、擁塞控制等機制，確保資料有序、完整地抵達目的地。

## 詳細說明

### 核心機制

**1. 三次握手（Three-Way Handshake）**
建立連線的儀式：
```
Client → SYN → Server
Client ← SYN-ACK ← Server
Client → ACK → Server
（連線建立）
```
確保雙方都確認對方可以發送和接收。

**2. 序號與確認（Sequence Numbers & ACKs）**
每個位元組都有序號，接收方回應 ACK 確認已收到。若一段時間未收到 ACK，發送方重傳。這確保了：
- 重複資料會被丟棄（序號相同）
- 亂序資料會被重排（依序號排列）
- 遺失資料會被重傳（ACK 超時）

**3. 滑動窗口（Sliding Window）**
不等每個封包確認才送下一個，而是維護一個「窗口」，同時允許多個封包在途。這大幅提升了吞吐量。

**4. 擁塞控制（Congestion Control）**
TCP 會主動探測網路狀態，動態調整發送速率：
- **慢啟動（Slow Start）**：從小窗口開始，指數增長
- **擁塞避免（Congestion Avoidance）**：到達閾值後線性增長
- **快速重傳/快速恢復**：三個重複 ACK 後立即重傳

### TCP vs. UDP 的設計取捨

| 特性 | TCP | UDP |
|------|-----|-----|
| 可靠性 | 有（重傳） | 無 |
| 順序 | 保證 | 不保證 |
| 連線 | 有狀態 | 無狀態 |
| 延遲 | 較高 | 較低 |
| 適用場景 | HTTP, 檔案傳輸, Email | DNS, 串流, 遊戲 |

UDP 不是「壞的 TCP」，而是「把可靠性決策權交給應用層」的設計——HTTP/3（QUIC）就在 UDP 上自己實現了選擇性重傳。

### IP 的角色：盡力而為（Best-Effort）

IP 層承諾「盡力傳遞」，但不保證：
- 封包可能遺失（路由器緩衝區溢位）
- 封包可能亂序到達（不同路徑有不同延遲）
- 封包可能重複（重傳造成）

TCP 在這個「不可靠基礎」上建構可靠性，是「在不可靠環境中建構可靠系統」的教科書範例——與分散式系統的容錯設計哲學相同。

## 相關概念

- [[concepts/osi-model]] — TCP 在分層架構中的位置（傳輸層）
- [[concepts/dns]] — 應用層協議，通常使用 UDP

## 出現在以下來源

- [[sources/computer-networking]] — 傳輸層章節的核心內容

## 演進與矛盾

- **TCP 頭部阻塞（Head-of-Line Blocking）**：HTTP/2 在一個 TCP 連線上多工，但一個封包遺失會阻塞所有 stream——HTTP/3 改用 QUIC/UDP 解決此問題
- **TCP 的地理限制**：光速決定了 RTT 的下限，從台灣到美國的往返時間約 150ms，不論 TCP 多優化都無法改變物理現實
