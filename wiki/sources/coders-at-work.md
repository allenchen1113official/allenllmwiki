---
title: Coders at Work
type: source
tags: [programming-culture, interviews, software-history, craft]
created: 2026-04-07
updated: 2026-04-07
source_path: raw/CS/Top 10 CS Book/coders-at-work.pdf
author: Peter Seibel
year: 2009
---

# Coders at Work

## 一句話總結

15 位定義了現代程式設計的傳奇工程師，談各自對 debug、閱讀程式、設計哲學的看法——共識比分歧更令人驚訝。

## 核心論點

1. **閱讀程式碼是被低估的核心技能**
   幾乎每位受訪者都強調：成為優秀程式師的方式是大量閱讀他人的程式碼，就像作家閱讀文學一樣。這與 [[sources/clean-code]] 的「程式碼被讀的次數遠多於被寫的次數」呼應。

2. **Debug 是最能反映工程師水準的能力**
   Knuth、Thompson 等人均指出：好的工程師不是不犯錯，而是能系統性地縮小問題範圍。Debug 是科學方法在工程上的實踐——建立假設、測試、排除。

3. **沒有人認為現有的程式語言是完美的**
   從 Lisp 到 C 到 Haskell，每位工程師都有自己理想語言的圖像，都在用現有工具的同時對其保持批判。語言設計是持續演進的妥協。

4. **個人風格 vs. 工業標準的永恆張力**
   Knuth 手寫程式、Thompson 直接寫 C——這些大師的工作方式不一定適合團隊，但他們的思維方式揭示了工藝的本質。

5. **職業生涯的共同模式：從實作到設計到系統思維**
   幾乎所有受訪者都描述了同樣的軌跡：從寫具體程式碼開始，逐漸轉向系統設計、架構思維、對整個領域的影響。

## 受訪者與貢獻

| 人物 | 代表性貢獻 |
|------|-----------|
| [[entities/donald-knuth]] | The Art of Computer Programming, TeX, 演算法分析 |
| [[entities/ken-thompson]] | Unix, C, UTF-8, Go |
| Peter Norvig | AIMA, Google 研究總監（→[[entities/peter-norvig]]）|
| Joshua Bloch | Effective Java, Java Collections API |
| Joe Armstrong | Erlang 創造者，容錯系統 |
| Simon Peyton Jones | Haskell 設計者，純函數式程式設計 |
| Guy Steele | Common Lisp, Scheme, Java |
| Dan Ingalls | Smalltalk, BitBlt |
| Peter Deutsch | Ghostscript, JIT 編譯理論 |
| Bernie Cosell | ARPANET，早期網路 |
| Jamie Zawinski | Netscape, XEmacs |
| Brad Fitzpatrick | LiveJournal, memcached |
| Douglas Crockford | JSON 設計者 |
| Brendan Eich | JavaScript 創造者 |
| Frances Allen | 第一位獲圖靈獎的女性，編譯器優化 |

## 重要實體

- [[entities/donald-knuth]] — TAOCP 作者，演算法分析之父
- [[entities/ken-thompson]] — Unix/C/UTF-8 發明者
- [[entities/peter-norvig]] — 已收錄（AIMA 共同作者）

## 金句與關鍵段落

> *"I have always felt that a programmer's job is to make things that work correctly, efficiently, and clearly — and these three are in conflict."*
> （中譯：我一直認為程式師的工作是讓事情正確、有效率、清晰地運作——而這三者是相互衝突的。）— Donald Knuth 訪談

> *"The key to good debugging is to be systematic about it. You have to actually think like a scientist."*
> （中譯：良好 debug 的關鍵是系統性。你必須像科學家一樣思考。）— 多位受訪者共同論點

> *"Reading code is harder than writing it. That's why everyone writes new code instead of reading old code."*
> （中譯：讀程式碼比寫程式碼難。這就是為什麼大家都寫新的程式，而不是讀舊的。）— 訪談綜合

## 與其他來源的關聯

- 提供 [[sources/clean-code]] 與 [[sources/pragmatic-programmer]] 的「田野調查」版本：理念相符，但由真實工程師的人生來驗證
- Thompson 的 Unix 設計哲學直接影響 [[sources/computer-networking]] 所描述的 TCP/IP 生態
- Knuth 對演算法的嚴格分析態度，是 [[sources/clrs]] 所繼承的學術傳統
- Norvig 的訪談連接 [[sources/ai-modern-approach]]，提供其個人工程觀

## 待深探問題

- Knuth 的「文學程式設計（Literate Programming）」：為何這個想法未能普及？
- Armstrong 的 Erlang 與 Golang 的設計哲學比較：兩者都強調容錯，路徑卻不同
- JavaScript 的「意外成功」：Eich 在 10 天內設計的語言如何統治了 Web？
