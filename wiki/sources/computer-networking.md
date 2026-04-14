---
title: Computer Networking：Principles, Protocols and Practice
type: source
tags: [networking, tcp-ip, protocols, distributed-systems]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/computer-networking.pdf
author: Olivier Bonaventure et al.
year: 2019
---

# Computer Networking：Principles, Protocols and Practice

## 一句話總結

從實體位元到應用層 HTTP，本書以「如何建構可靠的通訊」為主線，帶你理解網際網路為何能在混沌中運作。

## 核心論點

1. **分層架構是管理協議複雜性的根本方法**
   TCP/IP 協議棧的每一層只需要與鄰層溝通，獨立演進。這是在整個 CS 領域最成功的「正交性」應用案例之一。→ [[concepts/osi-model]]

2. **可靠性是在不可靠基礎上建構的**
   IP 層不保證傳遞，TCP 層在上面用確認（ACK）、序號、重傳機制建構可靠性。複雜系統的分層設計原理。→ [[concepts/tcp-ip]]

3. **命名與定址是分散式系統的核心難題**
   DNS 把人類可讀的名稱轉換為 IP 位址，揭示了「命名」在大規模系統中的深刻重要性。→ [[concepts/dns]]

4. **頻寬共享的公平性問題**
   TCP 的擁塞控制（Congestion Control）是多方資源競爭的協調機制，本質是博弈論在網路上的具體實現。

5. **安全是後來才加的**
   TLS/HTTPS 的存在，說明最初的網際網路設計沒有考慮安全性——這是「事後打補丁」的典型案例，與 SICP 強調的「從設計之初就考慮抽象層」形成對比。

## 重要概念

- [[concepts/osi-model]] — 分層協議架構，OSI 七層 vs. TCP/IP 四層
- [[concepts/tcp-ip]] — 傳輸控制協議的可靠性機制
- [[concepts/dns]] — 域名系統：分散式命名服務

## 重要實體

- [[entities/olivier-bonaventure]] — 作者，比利時魯汶大學教授

## 金句與關鍵段落

> *"The main difference between OSI and TCP/IP is that OSI is a theoretical model while TCP/IP is a practical implementation that grew organically."*
> （中譯：OSI 與 TCP/IP 的主要差異在於，OSI 是理論模型，TCP/IP 是有機成長的實際實現。）— Chapter 1

> *"Reliability is not a property of the physical layer; it must be built on top of an unreliable service."*
> （中譯：可靠性不是實體層的屬性；它必須建立在不可靠的服務之上。）— Transport Layer

## 與其他來源的關聯

- 體現 [[sources/pragmatic-programmer]] 的正交性原則：→[[concepts/orthogonality]]，TCP/IP 分層是正交設計的最大規模工程案例
- 連接 [[sources/clrs]] 的圖演算法：路由協議（OSPF）使用 Dijkstra 最短路徑演算法——演算法直接驅動基礎設施
- 與 [[sources/ai-modern-approach]] 的連結：現代 AI 訓練依賴大規模分散式系統，網路協議是其基礎

## 待深探問題

- HTTP/1.1 → HTTP/2 → HTTP/3（QUIC）的演進：每次演進解決了什麼問題？
- BGP（邊界閘道器協議）：路由協議的政治性（AS 間的信任問題）
- WebSocket vs. REST vs. gRPC：現代 API 協議選擇的取捨
