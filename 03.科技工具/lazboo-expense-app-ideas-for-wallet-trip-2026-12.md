---
title: Lazboo 懶懶記——自動記帳 App，My Wallet Trip 可以借的 3 個點
source: "[Threads @jason8607](https://www.threads.com/@jason8607/post/Dhh5U4IIcRv)"
tags: [記帳, App, My Wallet Trip, 發票, 載具, Muse, Claude]
date: 2026-12-29
category: 科技工具
---

# Lazboo 懶懶記：刷卡通知一來，帳就記好

> 派哥丟連結問「哪些可參考」，再說「記一下，用 Muse 還是用 Claude？」。作者自己做的 App，還在 TestFlight 測試，沒上架。

## 它做什麼

- 刷卡通知（Apple Pay、銀行 App、LINE Pay）自動先記一筆；同一筆跳兩次通知只記一次
- 匯入載具發票後，自動併到刷卡那筆並補上品項
- 有疑慮的放「待處理」，等人確認
- 打字或說「午餐 120，用現金」就能記
- 不登入時帳只留在手機，備份到自己的 iCloud；家人共用帳本才要登入
- 帳單對帳支援：台北富邦、國泰世華、永豐、玉山、聯邦、星展、台新
- 要 iOS 26 以上；通知自動記帳要 iOS 27

## 對照 My Wallet Trip

| 功能 | 派哥現況 | 要不要學 |
|---|---|---|
| 打一句話記帳 | 沒有，要逐格填 | ⭐ 第 1 個做，現金最容易漏 |
| 首頁大數字＋預算 | 沒有預算 | 第 2 個做 |
| 待處理頁 | 每月 TG 月報＋回「入帳」 | 可以做 |
| 發票併刷卡、補品項 | 已有（每天 22:00 同步） | 不用 |
| 帳單匯入、拍收據、外幣、固定支出 | 已有 | 不用 |
| 刷卡通知即時記帳 | 沒有 | 先不碰，要防止跟帳單重複 |

不直接改用：還在測試版；支援的帳單沒列到滙豐、中信、AMEX；匯入發票要在它的 App 輸入載具的手機號碼和驗證碼。

## 用 Muse 還是 Claude？

**結論：用 Claude，改在 My Wallet Trip。**

| | Muse | Claude（現有系統） |
|---|---|---|
| 帳放哪 | 它自己的空間，變成第二本帳 | 現有的 Notion，跟刷卡、發票同一本 |
| 帳單、發票 | 要從頭接 | 已接好 |
| 銀行通知 | 要讓它定時讀信 | 不用另外開權限 |
| 適合 | 臨時、獨立的小工具（購物清單、旅行打包） | 長期、要跟現有資料對起來的東西 |

另一個做法參考：[Threads @aidagongzi](https://www.threads.com/@aidagongzi)（12/19）用 iPhone 捷徑把銀行通知寄成信，Muse 定時掃信入帳，再用發票去重。這等於讓 Muse 讀信箱裡的消費資料，派哥已有系統，不需要。

## 下一步

- [ ] 打一句話記帳：先寫一頁規格，派哥看過再動手

## 相關筆記

- [[my-wallet-trip-setup]] — My Wallet Trip 設定
- [[muse-taiwan-usage-notes-2026-12]] — 裡面有用 Muse 空間做記帳本的例子
- [[muse-prompt-library-2026-12]] — 適合交給 Muse 的小工具提示詞
- [[japan-receipt-tracker]] — 日本旅遊收據記帳
