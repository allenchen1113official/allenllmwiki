---
title: DNS（域名系統）
type: concept
tags: [networking, dns, distributed-systems, naming]
created: 2026-04-07
updated: 2026-04-07
sources: [computer-networking]
---

# DNS（域名系統）

## 定義

DNS（Domain Name System）是將人類可讀的域名（如 `google.com`）轉換為 IP 位址（如 `142.250.190.78`）的分散式命名系統。

## 詳細說明

*待補全*

DNS 是網際網路上最成功的分散式系統之一，採用層次化的樹狀命名空間，根（Root）→ 頂級域（TLD：`.com`, `.org`）→ 二級域（`google.com`）→ 子域（`maps.google.com`）。

快取（Caching）機制大幅減少查詢延遲，TTL（Time-to-Live）控制快取有效期。

## 相關概念

- [[concepts/tcp-ip]] — DNS 查詢通常使用 UDP（port 53），大型回應用 TCP
- [[concepts/osi-model]] — DNS 是應用層協議

## 出現在以下來源

- [[sources/computer-networking]] — 第四章：命名與定址

## 演進與矛盾

- **DNS 汙染（DNS Poisoning）**：原始 DNS 設計無驗證機制，DNSSEC 是事後補救
- **DoH（DNS over HTTPS）**：將 DNS 查詢加密，提升隱私，但也讓網路監控更困難
