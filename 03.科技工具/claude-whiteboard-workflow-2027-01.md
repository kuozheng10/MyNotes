---
title: Claude 白板怎麼用：先畫流程、留言修改，做完一格塗滿一格
source: https://www.threads.com/@allenma8945/post/Dhl_y1PDceb
author: Allen Ma（Threads）
tags: [AI工具, Claude, 白板, 工作流程, AI Agent]
date: 2027-01-01
category: 科技工具
---

# Claude 白板怎麼用

> 白話：流程一長，用聊天講會忘記哪個決定改過、哪步做了沒。改成畫在一張共用白板上，你跟 Claude 都能改。
> 官方說明：[Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards)

## 作者的做法
1. 叫 Claude 先把流程畫出來
2. 在白板上留言，Claude 修改
3. 定案後存成**空心**版（只有邊框）
4. 開工，做完的改成**實心**，一眼看出哪塊沒做
5. 分層：第一頁放全景，每個關鍵步驟再開一頁畫細節

留言補充：每一步標「誰負責」，不然圖再清楚也會卡在等回覆。

## 怎麼開（官方）
- 任何聊天直接說「開一個白板，把 ○○ 流程從頭到尾畫出來」
- 或 Artifacts 分頁 → Whiteboard
- 所有方案都有，含免費版（免費版不能分享）；陸續開放中，可能還沒看到
- 用量算在原本方案額度裡

## 常用操作
| 想做 | 怎麼做 |
|---|---|
| 改某一格 | 點 Comment（快捷鍵 C）留言，傳給 Claude |
| 改一整區 | 空白處按右鍵 → Comment on an area… → 點兩個對角 |
| 找漏洞 | 問「這兩步中間少了什麼」 |
| 分層 | 左上角 Pages 加頁、巢狀；打 @ 可連到別頁 |
| 變成文件或簡報 | 叫 Claude「把這張白板變成專案計畫」 |
| 存檔 | Share → Export → PNG（沒有 PDF） |

## 限制
- 手機 App 可以看和改，但白板上沒有「Ask Claude」，要回聊天裡講
- Claude 改的東西，你按 Undo 退不回來；大改前先在標題選單 Duplicate 一份
- 一張最多 3,000 個物件

## 可以直接貼的提示詞

> 開一個白板，把「○○」的流程從頭到尾畫出來。每一步寫清楚誰負責、做完的標準。還沒做的用空心框，做完的用實心綠色。先畫圖就好，等我留言改完、說「開工」再動手。每做完一步，就把那一格改成實心。

## 對派哥
- 適合步驟多、要跨天的事：旅行準備、新自動化、溝通板專案。一兩步的小事直接講比較快
- 派哥主要用 Telegram：在 TG 說「畫白板：○○」，我建好傳連結

## 相關筆記
- [[kanban-ai-agent-human-in-loop-2026-07]]：用看板管 AI 做事
- [[drawio-skill-arch-diagrams]]：要正式架構圖檔用 draw.io
- [[claude-google-maps-mcp-2026-12]]：示範白板用的主題
