---
title: 用 Gemini Tasks 每週自動查機票：國泰會籍積分「每點成本」比價報告寄 Gmail
source: https://www.facebook.com/share/1D3mJjGz13/?mibextid=wwXIfr
author: 我是老爸，我不要當爸！（FB）
tags: [AI工具, Gemini, Gemini Tasks, Google Flights, 機票, 國泰航空, 會籍積分, 自動化]
date: 2026-11-30
category: 科技工具
---

# Gemini Tasks 每週幫你查機票（國泰會籍積分版）

> 白話：作者今年在衝**國泰鑽石卡**，所以比機票時除了看價錢，還看「每拿到 1 點會籍積分要花多少錢」。他把查票交給 **Gemini 的 Tasks（任務模式）**，每週一早上 8 點自動透過 Google Flights 查台北出發、約 3 天來回的國泰亞洲航線，算好每點成本，整理成報告寄到 Gmail。要不要飛還是自己決定。

## 作者給 Gemini 的指令（原文）
> 「每週一早上 8:00 幫我查當週從台北出發、約 3 天來回的國泰航空亞洲航線（涵蓋東南亞甜區、日本第五航權與主要樞紐），依最新會籍積分表算出『每 1 點積分的平均成本』，挑出適合拍航空題材的航點，寄完整報告到我的 Gmail。」

- 用之前要先在 Gemini 切到**任務模式（Tasks）**
- Gemini 有串 **Google Flights**，所以查得到即時票價
- 留言確認：要**付費版 Gemini**（AI Pro 之類）才有

## 報告範例
| 航點 | 艙等 | 來回票價 | 會籍積分 | 每點成本 |
|---|---|---|---|---|
| 宿霧 | 商務艙 | NT$26,224 | 120 點 | 約 218.5 元 |
| 雅加達 | 商務艙 | NT$30,569 | 140 點 | 約 218.4 元 |

> 會籍積分（Status Points）是升等會員用的，跟拿來換機票的亞洲萬里通哩程是兩回事。

**作者提醒**：AI 給的價格只是參考，訂之前一定要回官網確認票價、艙等、積分；有些航點刷特定信用卡有折扣。沒適合的就不要硬飛。

## 留言區重點
- 國泰鑽卡過來人：真正有感的是**香港機場貴賓室**，年底會送年度飛行軌跡影片；但只有常去中國或在香港轉機去東南亞才划算，沒這需求選國籍航空比較好
- 有人說最後都在 **Momondo** 找到最便宜的票
- 有人想看華航版

## 派哥可以怎麼用
- 同一招可以改成派哥自己的需求，例如：「每週一查台北出發、2027/5 日本 3 人長榮商務艙／經濟艙票價」或「松山⇄羽田四段外站票價」，寄到 Gmail
- **派哥 kuo.zheng 帳號有 Google AI Pro**（2026-12-01 App 截圖確認），任務模式可以直接用；自動化腳本那邊的 Gemini 仍是走 API key，兩者分開
- 里程票（不是現金票）還是要用 seats.aero／Roame 這類工具，Google Flights 只查得到現金票

## 相關筆記
- [[google-ai-pro-black-friday-annual-3250-2026-11]] — Google AI Pro 訂閱（含 Gemini Tasks）黑五價
- [[skyscanner-chrome-extension-flight-search]] — Skyscanner 查票擴充
- [[seats-aero-chrome-extension-2026-07]] — 里程票查詢
- [[roame-eva-mile-ticket-tool-2026-08]] — 長榮里程票工具
- [[cathay-cube-tree-points-airline-2027-cut-2026-10]] — 國泰 CUBE 小樹點換亞萬
- [[meta-muse-free-ai-agent-2026-09]] — 任務模式另一個用法：跨區註冊 Meta Muse
- [[muse-seats-aero-award-monitor-2026-12]] — Muse＋Seats.aero API 每小時監控哩程票，官網核實三件事才通知
