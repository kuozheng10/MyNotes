---
title: Meta Muse＋Seats.aero API：每小時自動監控哩程機票
source: [Trip+ 部落格（Nana Tseng）](https://blog.tripplus.cc/zh/213543/nana_meta_muse_seats_aero_award_tickets_search)，FB 貼文 https://m.facebook.com/story.php?story_fbid=pfbid02vjYNHA3EGL7mXSr1gqFQUMa4A8ikqrwpH2Tk7jrDqur95VvkcaASppfAbkPqmMaGl&id=100068628994126
tags: [Muse, Seats.aero, 哩程, 商務艙, 自動化, AI排程, 監控]
date: 2026-12-14
category: 科技工具
---

# Meta Muse＋Seats.aero API：每小時自動監控哩程機票

> Muse 開放台灣居民使用後，Trip+ 分享用 Muse 的「自動排程」打 Seats.aero API，每小時查商務艙哩程票，還會**到航空公司官網核實**才通知。

## 為什麼要這樣做

- 美台線商務艙哩程票像限量球鞋，一放出來很快就沒
- Seats.aero 內建 Alert 常常太慢，看到時位子已經沒了，或是「幽靈機位」
- Muse 跟 ChatGPT／Claude 不同處：**可以設自動排程任務**，「有票才通知，沒事不吵」

## 前置條件

- **Seats.aero 付費會員**：帳戶 → Developer Tools → 拿 API Key，貼給 Muse
- Muse 帳號（推薦碼 48 小時內在「設定」輸入可拿 10 億 Muse 代幣）

## 作者的查詢條件（美國→台灣）

| 條件 | 設定 |
|------|------|
| 出發 | 美國西岸所有機場 |
| 目的 | TPE |
| 日期 | 2026-12-20 ~ 12-31 |
| 艙等 | 商務艙 |
| 哩程 | 單程 ≤ 100,000 哩 |
| 轉機 | 最多 1 次 |
| 排除 | 菲律賓航空 (PR) |
| 偏好（只排序不過濾） | 星宇、長榮、華航、全日空、日航 |
| 頻率 | 每小時 |

## 關鍵：官網核實三件事，不符就不通知

Seats.aero 顯示的哩程不一定準（可能實際要更多哩，或是商務＋經濟混艙）。查到後要 Muse 到航空公司官網搜同一航班確認：

1. 官網真的查得到這個機位
2. 官網顯示的哩程數一致
3. 不是「商務艙＋經濟艙」混艙

三項都過才算；任何一項不符 → 標「無效機位」，不通知。

## 通知內容

日期／出發地／航班／航空公司／哩程計畫／所需哩程／剩餘座位數，偏好航空公司排前面並標註。

## 權限：只查詢＋通知

- 明確寫：**不可自行兌換、不可從其他帳戶轉點、不可購買或動帳號**
- 若真要讓 Muse 代兌換，要另外明確授權哪些哩程計畫可以操作，遇到簡訊驗證要停下來問人

## 指令範本（重點改寫）

```
我的 Seats.aero API Key：[XXXX]
用 Seats.aero API 建一個每小時執行的哩程機票監控排程：
出發地 [ ] / 目的地 [ ] / 日期 [ ]~[ ] / 艙等 [商務艙]
條件：單程不超過 [ ] 哩、最多轉機 [1] 次
排除航空公司 [ ]；偏好航空公司（只排序不過濾）[ ]
查到後去 [航空公司] 官網用哩程搜尋核實同一航班：
  1. 官網有機位 2. 哩程數一致 3. 不是混艙
三項都符合才通知，否則排除不通知。
通知列出：日期/出發地/航班/航空公司/哩程計畫/所需哩程/剩餘座位，偏好航空公司排前面。
此任務不可兌換、不可轉點、不可做任何購買或帳號操作。
```

## 對派哥的意義

- 派哥本來就在等 **2027/5 月長榮商務艙 3 人日本**（週四/五去、週一/二回）的哩程票，這招可以直接套：目的地日本、艙等商務、座位數 ≥3、只要 BR
- 前提是要付費 Seats.aero；不想付費的話，[[roame-eva-mile-ticket-tool-2026-08]] 專門查長榮
- 安全面：API Key 交給 Muse 等於給第三方，權限一定要寫死「只查不換」
- Muse 在台灣的使用心得見 [[muse-taiwan-usage-notes-2026-12]]

## 相關筆記

- [[muse-taiwan-usage-notes-2026-12]] — Muse 台灣使用心得
- [[meta-muse-free-ai-agent-2026-09]] — Meta Muse 免費 AI Agent 介紹
- [[seats-aero-chrome-extension-2026-07]] — Seats.aero Chrome 擴充
- [[roame-eva-mile-ticket-tool-2026-08]] — 長榮哩程票查詢工具
- [[gemini-tasks-weekly-flight-search-cathay-status-2026-11]] — Gemini Tasks 每週自動查機票（同樣是 AI 排程查票）
- [[muse-prompt-library-2026-12]] — Muse 提示詞庫，整段複製就能用
