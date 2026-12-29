---
title: 叫 Claude Code 檢查家裡 Wi-Fi：能做什麼、哪些別照做
source: https://www.facebook.com/share/r/1esWUzzUF5/?mibextid=wwXIfr
author: S 的 AI 研究所（FB Reel）
tags: [AI工具, Claude Code, WiFi, 網路, 資安, Mac]
date: 2026-12-03
category: 科技工具
---

# 叫 Claude Code 檢查 Wi-Fi

> 白話：Reel 說打開 Claude Code 打一句「連線到我的路由器，找出拖慢 Wi-Fi 的原因」，再給它路由器密碼，它就會測速、找偷吃頻寬的 App、看鄰居干擾，你回 OK 它就幫你改設定；再一句「列出連到我 Wi-Fi 的裝置」，不認得的幫你封鎖。「網速翻倍」是行銷說法。

## 實際上 Claude Code 能做到的（不用路由器密碼）
在 Mac 上用內建指令就能做「唯讀健檢」：
| 指令 | 看什麼 |
|---|---|
| `networkQuality -s` | macOS 內建測速：上下行、延遲、Responsiveness |
| `system_profiler SPAirPortDataType` | 目前頻道、頻寬、**訊號／雜訊（dBm）**、附近 Wi-Fi 用哪些頻道 |
| `arp -an` | 區網內有哪些裝置（只看得到 IP/MAC，不一定認得出是誰） |

## 哪些別照 Reel 做
- **把路由器管理密碼丟給 AI、讓它直接改設定**：改錯頻道／關掉 DFS／誤封鎖裝置，全家斷網；路由器後台不是每台都有 API，AI 多半是用瀏覽器或 telnet/SSH 亂試
- **「不認得的就封鎖」**：智慧家電、電視盒、手機隨機 MAC 常常看起來都「不認得」，一封就出事
- 路由器貼紙上的通常是 **Wi-Fi 密碼**，不一定是管理後台密碼，Reel 混在一起講
- 安全做法：讓 AI **只診斷、列建議**，要改設定自己進後台改

## 派哥家實測（2026-12-03，書房 Mac）
| 項目 | 結果 | 白話 |
|---|---|---|
| 連線 | 5GHz、Wi-Fi 6、160MHz、DFS 頻道 64 | 設定本身很新 |
| 訊號／雜訊 | **−80 dBm／−91 dBm**（SNR 約 11 dB） | **訊號偏弱**，這才是瓶頸 |
| 傳輸速率 | 204 Mbps（MCS 2） | 訊號弱所以降速 |
| 測速 | 下行 160／上行 122 Mbps，閒置延遲 12ms | 堪用 |
| 上傳反應 | Low（360ms） | 上傳滿載時延遲飆高（buffer bloat） |
| 附近 Wi-Fi | 149 ×3、44 ×2、2.4G 1/6/11 | 64 頻道沒人搶，鄰居干擾不是問題 |

→ 真正要改的不是路由器設定，是**距離／擋牆**：Mac 跟路由器近一點、加 Mesh 或中繼點，或改 80MHz 換穩定度（160MHz 在訊號弱時反而不穩）。

## 續篇：另一支同題材影片＋再測一次（2026-12-30 補）

> 派哥丟 [FB Reel AIharrylee](https://www.facebook.com/reel/2264041227508405)（2026-12-26）問「有用？」。內容跟上面那支幾乎一樣，提示詞要留言「網速」才給。影片說「網速提高 10 倍」，**作者自己的貼文就寫不保證**。

**結論：檢查有用，那段提示詞不用去要。** 直接跟 Claude 說「檢查我家 Wi-Fi，只看不改」就有。

| 同一台書房 Mac | 12-03 | 12-30 |
|---|---|---|
| 訊號／雜訊 | −80／−91 dBm | −81／−93 dBm |
| 下載／上傳 | 160／122 Mbps | **60／43 Mbps** |
| 傳輸速率 | 204 Mbps | **32 Mbps**（單次讀數，會跳動） |
| 滿載時延遲 | 360 ms（上傳） | **846 ms** |
| 閒置延遲 | 12 ms | 12 ms |
| 偷吃頻寬的 App | 沒測 | 沒有（抽樣 5 秒） |

- 兩次訊號都弱，問題一樣是**Mac 離路由器太遠或隔牆**，不是設定，也不是有 App 偷跑
- 各只測一次，數字會隨時段變動
- 先試不花錢的：路由器或 Mac 搬近一點再測一次。有變快就證明是距離，再考慮拉網路線或加 Mesh

## 相關筆記
- [[local-agent-mcp-strategy-2026-08]] — 讓本機 agent 碰系統設定的界線
- [[ai-agent-onboarding-hooks-permissions-claudemd-2026-07]] — agent 權限管理
- [[cleanyourtv-android-tv-debloat-2026-12]] — 用 Claude 清掉 Android TV 廣告
