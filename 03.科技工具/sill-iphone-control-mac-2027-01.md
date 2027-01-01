---
title: Sill——用 iPhone 遠端操作家裡的 Mac
source: "[Threads @raymond0917（雷蒙）](https://www.threads.com/@raymond0917/post/DhqH6W2EnDE)"
github: https://github.com/Saffsanity/sill
tags: [Sill, Tailscale, 遠端桌面, iPhone, Mac, AI Agent]
date: 2027-01-02
category: 科技工具
---

# Sill：用 iPhone 遠端操作家裡的 Mac

> 派哥丟連結說「研究一下」。只讀了說明文件和 GitHub，**沒有安裝、沒有實測**。

**一句話：免費開源，把 Mac 的一個視窗（或整個桌面）放到 iPhone 上，用手指操作。在外面用要再加裝 Tailscale。**

雷蒙的用法：出門不帶筆電，用 iPhone Duo 連回家裡的 Mac Studio。平常用文字下指令，AI 助理卡在授權視窗時再切過去按。

## 基本資料（2027-01-02 查）

| 項目 | 內容 |
|---|---|
| 價錢 | 免費，沒廣告、不用註冊帳號 |
| 需求 | Mac：macOS 14 以上；iPhone／iPad：iOS 17 以上 |
| 版本 | 0.7.0（2026-12-09），台灣 App Store 有上架 |
| GitHub | 5,716 星，2026 年 9 月才開始，更新很勤，還有 253 個未結項目（含提案） |
| 中文 | 0.7.0 還沒有。雷蒙補的繁中已經合併，等下一版 |

## 能做什麼

- 只傳一個視窗，會調成手機好讀的大小，比把整個桌面縮小好按
- 打中文用手機自己的輸入法，打完送到 Mac
- 剪貼簿互通、手機傳檔案和照片到 Mac、聽得到 Mac 的聲音
- Mac mini 沒接螢幕也能用
- 在外面預設降畫質省流量

## 安全

- 手機和 Mac 直接連，中間沒有伺服器，連線加密
- 每支手機要先掃碼配對，沒配對的連不進來
- 在外面連線（Remote Access）**預設關閉**，要自己開。文件提供兩種方式：自己的 VPN（例如 Tailscale），或在路由器開連接埠。**用 Tailscale，不要在路由器開洞**
- 「需要配對」（Require pairing）不要關
- 要給「螢幕錄製」和「輔助使用」兩個權限，等於它看得到、按得到 Mac 上所有東西。沒查到第三方資安檢測

## 限制

- Mac 要醒著、Sill 要開著，它不一定叫得醒睡著的 Mac
- **Mac 重開機後，要有人登入 Sill 才會啟動**，所以出遠門時停電或自動更新重開就連不上
- 虛擬螢幕用了 Apple 沒公開的功能，macOS 更新後可能壞
- 一次只看一個視窗或整個桌面

## 跟 TG 遙控 Claude 比

| 情況 | 用什麼 |
|---|---|
| 下指令、查資料、記筆記 | TG 就夠，更快更省流量 |
| Mac 跳出系統授權視窗、要重新登入 Google、某個 App 卡住 | TG 按不到，Sill 才有用 |

所以它是**備援**，不是取代 TG。平常在家或不出遠門，不急著裝。

## 派哥決定：先不裝（2027-01-02）

已經改用 **Chrome 遠端桌面**（Google，免費），同樣能在外面看到 Mac、按授權視窗。TeamViewer 要錢，不用了。

Sill 比較好的地方是單一視窗會調成手機大小，比較好按。哪天覺得手機上看整個桌面太小，再考慮。

## 要裝的話

1. Mac 到 [getsill.app](https://getsill.app) 下載，iPhone 到 App Store 搜「Sill – Mac Streaming」
2. 同一個 Wi-Fi 先配對、試用
3. Mac 和 iPhone 都裝 Tailscale，登入同一個帳號
4. Mac 的 Sill 打開 Remote Access，手機在家先連一次，它才記得在外面怎麼連
5. 關掉 Wi-Fi 用行動網路試一次，成功才算裝好

## 相關筆記

- [[muse-taiwan-usage-notes-2026-12]] — 裡面有 Tailscale 是什麼
- [[vscode-dev-agents-remote-tunnel]] — 用瀏覽器連回本機開發
- [[boris-15-claude-code-tips]] — Claude Code 內建的 `/remote-control`
