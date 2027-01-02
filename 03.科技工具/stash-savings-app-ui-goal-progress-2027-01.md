---
title: Stash 存錢 App 的 UI——不只讓數字變大，讓人看到旅行越來越近
tags: [UI, UX, 動畫, 存錢, 哩程, Muse, 設計]
date: 2027-01-02
source: https://www.threads.com/@faizanless/post/DhpVBXzDkdR
category: 科技工具
---

# Stash：讓人看到目標越來越近

> 派哥 2027-01-02：「學一下，含圖」。
> 來源：[Threads @faizanless](https://www.threads.com/@faizanless/post/DhpVBXzDkdR)，一支 16 秒的設計展示影片。有人問怎麼做，作者說用 Claude Code 或 Codex 就能做。圖是影片截圖，只當參考。

一開始：
![一開始](assets/stash-savings-ui-2027-01/1-start.jpg)
存錢時：
![存錢時](assets/stash-savings-ui-2027-01/2-save.jpg)
存滿：
![存滿](assets/stash-savings-ui-2027-01/3-done.jpg)

## 三個畫面在做什麼

| 畫面 | 平常 | 存錢時 | 存滿 |
|---|---|---|---|
| 松鼠首頁 | 抱橡果、眨眼 | 金幣飛進來、瞇眼笑，按鈕變「Saved!」 | 按鈕變「Goal reached」 |
| 日本行 | 富士山、鳥居、新幹線開過 | 百分比和進度條跟著走 | 撒彩帶，按鈕變「Ready for takeoff!」 |
| 金庫 | 轉盤關著 | 轉盤轉一點 | 門打開，裡面是金幣，「You did it!」 |

## 值得學的

1. **畫目標，不只畫餘額**：存的是錢，看到的是日本
2. **先選金額，再按一顆大按鈕**：$10、$20、$50，最常用的事兩下就好
3. **每按一次都有反應**，而且很短
4. **「還差多少」比「存了多少」更有動力**：「$100 to go」
5. **最後一刻才給大獎勵**：平常小動作，存滿才開金庫、撒彩帶
6. **按鈕的字跟著狀態換**：存入 → 已存 → 達成

## 留言裡最好的意見

有人建議：如果這是同一個 App，讓新幹線撐全場就好。松鼠和金庫講的是錢，火車講的才是旅行，那才是大家存錢的原因。

**我同意：一個 App 只用一個主要比喻。** 三個都放會分心。

## 套到派哥身上：小鴿子飛日本

把錢換成哩程：小鴿子從台灣飛往日本，哩程越多飛越近，中間的旗子是單程票門檻。下圖是範例數字。

![小鴿子飛日本](assets/stash-savings-ui-2027-01/pigeon-miles-sample.jpg)

- 只留一個比喻：飛行。不放金庫、金幣
- 哩程夠不等於有位子，稅金燃油費另外付，所以達成後的按鈕是「去查位子」
- 存股可以套一半：用「張數」當進度、寫還差幾張、到 25／50／75／100% 才慶祝；不要用市值當進度，不放「+1 張」按鈕，每檔分開不加總

提示詞在 [[muse-prompt-library-2026-12]] 的「飛日本」，還沒實測。

## 相關筆記

- [[lutu-travel-app-ui-icons-2027-01]] — 旅圖 App 的可愛繪本風和圖示做法
- [[muse-prompt-library-2026-12]] — 旅行小助理、飛日本的提示詞
- [[emil-kowalski-design-eng-skills-2026-07]] — 動畫要多快、什麼時候不要動
- [[lazboo-expense-app-ideas-for-wallet-trip-2026-12]] — 記帳 App 可以借的點
