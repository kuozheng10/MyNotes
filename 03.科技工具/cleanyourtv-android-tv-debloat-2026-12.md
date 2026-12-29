---
title: CleanYourTV——叫 Claude 清掉 Android TV 廣告，換成乾淨主畫面
source: "[FB Reel S 的 AI 研究所](https://www.facebook.com/reel/1742279660563372)（2026-11-24）、[GitHub Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)"
tags: [Claude Code, Android TV, Google TV, ADB, 去廣告, 智慧家電]
date: 2026-12-29
category: 科技工具
---

# CleanYourTV：叫 Claude 改造電視

> 派哥丟 FB 影片說「記一下 如何改造？」。作者要留言「電視」才給連結，專案網址影片畫面上就有。

## 一句話

電腦透過 Wi-Fi 連到電視，**停用廣告、追蹤和用不到的內建 App**，再裝一個像 Apple TV 的主畫面。免費（MIT 授權），GitHub 約 6.7 萬星（2026-12-29 查）。

## 哪些電視可以

| 電視 | 可不可以 |
|---|---|
| Android TV、Google TV（Sony、小米、TCL、Sharp、Philips、BenQ、Chromecast 等） | ✅ 主畫面要 Android 8 以上 |
| Fire TV | 只能清理，不能換主畫面 |
| Samsung、LG、Roku、Hisense VIDAA | ❌ 不行，只能用遙控器關追蹤 |

同品牌不同型號差很多，先查[機型清單](https://github.com/Gathin23/cleanyourtv/tree/main/examples)。

## 怎麼做

**電視（自己按遙控器）**
1. 設定 → 裝置偏好設定 → 關於 → 在「版本號碼／Build」連按 7 次 OK
2. 返回 → 開發人員選項 → 開「USB 偵錯」；有「網路偵錯／ADB 偵錯」也要開
3. 電視跟 Mac 連同一個 Wi-Fi，電視不要關

**電腦（Claude 做）**
1. 下載專案，讀它的 PROMPT.md，填電視型號
2. 電視跳出「允許 USB 偵錯？」按允許
3. **先備份**，再問你哪些 App 要留、要不要留語音助理和投放
4. 小批停用，每批都檢查遙控器、HDMI、Netflix 有沒有正常
5. 裝新主畫面
6. **最後關掉偵錯**，重開機確認連接埠已關

這台 Mac 還缺 JDK（17～22）和 Android SDK，要換主畫面才需要裝。

## ⚠️ 先知道

- **不能去掉 YouTube 和串流 App 裡面的廣告**，只清主畫面的
- 不刷機、不刪 App，只是停用，有還原腳本。但停錯東西還是可能故障，最慘要恢復原廠設定，App 和帳號要重來
- 可能影響保固
- 偵錯開著等於同一個 Wi-Fi 的人能控制電視，**做完一定要關**，也不要在路由器把它開到外網
- 系統更新後廣告可能跑回來，要再檢查一次
- 官方網站只有 cleanyour.tv 和 GitHub，cleanyourtv.com 不是他們的

## 對派哥

- 要先知道電視品牌型號，才知道能不能做
- 建議先只停用廣告，用幾天沒問題再換主畫面
- 妘妘或家人常用的 App、投放功能，先列出來保留

## 相關筆記

- [[claude-code-wifi-diagnosis-2026-12]] — 用 Claude 看家裡網路
