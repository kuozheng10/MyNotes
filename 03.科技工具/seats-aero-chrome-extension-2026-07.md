# Seats.aero Chrome 擴充功能：Google Flights 內直接看哩程票

> 來源：派哥貼文（無 URL，全文貼上）
> 儲存日期：2026-07-23
> 標籤：#miles #award-travel #seats-aero #chrome-extension #google-flights

---

## 是什麼

Seats.aero 推出的 Chrome 擴充功能，把 Seats.aero 的里程票資料庫直接嵌進 Google Flights 介面。查現金機票的同時，旁邊會自動標示該班機能不能換哩程票，不用再切換分頁去 Seats.aero 或各航空官網查獎勵機位。

安裝方式：Chrome 線上應用程式商店搜尋 `seats.aero`。

## 核心亮點

1. **直接嵌入 Google Flights**：現金價旁自動出現藍色標籤（如 `→ 7.5k pts`），沒有哩程票則顯示灰色 `Award Not Available`
2. **多計畫比價**：一次列出哪些常客計畫（Aeroplan、Alaska、United、American、Qantas、Flying Blue…）可兌換該航班
3. **懸浮視窗細節**：所需里程數、剩餘機位數、稅金（Taxes & Fees）、資料更新時間（Just now / 1 day ago / 14 days ago）、估算點數價值（cents per point, c/pt）

## 實例（TPE → NRT）

| 航班 | 現金價 | 最便宜哩程兌換 | 備註 |
|------|--------|----------------|------|
| 星宇航空 | NT$7,821 | Alaska 7.5k pts + $35.50 稅 | 103.8 c/pt，剩 1 席，剛更新 |
| 長榮航空 | NT$9,559 | Aeroplan 15k pts + CA$60.60（vs United 17.5k pts + $15.40） | Aeroplan 哩程少、United 稅金略低 |
| 日本航空 | NT$9,800 | Alaska 15k pts + $35.50，65.1 c/pt，9 席 | 另有 AA 20k / Qantas 23k / Flying Blue 35k 可選 |

## 免費版 vs Pro 會員

| | Free | Pro |
|---|------|-----|
| 搜尋時間範圍 | 未來 60 天內 | 未來 365 天（一年） |
| 適用場景 | 臨時出發、last-minute 清倉票 | 熱門航線長程商務/頭等艙、連假機票（多數航空在起飛前 330~355 天放第一波獎勵機位，只有 Pro 才抓得到） |
| **費用**（原文未提供，另外查證） | 免費 | **US$9.99/月，或 US$99.99/年**（年繳約 US$8.33/月，省 ~17%） |

## 使用提醒

- 懸浮視窗會標更新時間，太久遠（如 14 天前）建議點進去或到官網再確認機位還在
- 灰底 `Award Not Available` 代表 Seats.aero 沒追蹤到該航班放票，省去逐一查官網的時間

## 2026-10-07補：Seats.aero 改版——月曆檢視＋國泰／Lifemiles 全年票況（點數旅人）

> 來源：[FB 點數旅人](https://www.facebook.com/share/1EoYg8KgdD/?mibextid=wwXIfr)，派哥丟連結說「save sop」。

**三個新功能**：
1. **月曆檢視（訂閱版）**：查完航線後可以切成月曆，哪天有票一眼看出來；最有用的是看得出「星期幾比較常放票」
2. **國泰全年票況**：還不是即時，但能一次看很大範圍，看完再回國泰官網確認（解決官網一次只能查一天的問題）。作者靠這個抓到前陣子北美商務艙大放票
3. **Lifemiles 全年票況**：作者覺得最有價值。Lifemiles 官網本身很難查、準確度跟設定細節有關，這下解決「有哩程卻找不到票」

**免費版限制**（作者留言）：只能查 **60 天內**的票，**沒有月曆功能**

**作者對 Lifemiles（哥倫比亞航空）的看法**：
- 兩極：票規簡單、稅費低、兌換划算，長榮商務艙、部分頭等艙大約是**現金價 3～5 折**
- 缺點：退改票不便宜、客服出名難搞，出問題很花時間
- 6～7 年前是黃金年代；現在很多航線難找票，穩定放票的航線不多
- 最近又出現一批罕見的長程商務艙票

**對派哥**：派哥的目標是長榮商務艙（[[citi-thankyou-eva-air-2026-07]]），Lifemiles 是另一條開長榮商務艙的路，現在 Seats.aero 能全年查票，找票難度降低了。要不要訂閱 Seats.aero，看之後查票頻率再決定。

## 相關筆記

- [[roame-eva-mile-ticket-tool-2026-08]] — 專攻長榮官網一次查一年票況的互補工具
- [[gemini-tasks-weekly-flight-search-cathay-status-2026-11]] — Gemini Tasks 每週自動查機票＋會籍積分每點成本
- [[muse-seats-aero-award-monitor-2026-12]] — Muse＋Seats.aero API 每小時監控哩程票，官網核實三件事才通知
