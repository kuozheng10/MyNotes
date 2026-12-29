---
title: HyperFrames——打一句話，Claude 寫網頁變成影片（已安裝）
source: "[FB Reel AI懶人報](https://www.facebook.com/reel/946394028153379)（2026-10-16）、[GitHub heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)"
tags: [HyperFrames, HeyGen, Claude Code, 影片, 動畫, skill]
date: 2026-12-29
category: 科技工具
---

# HyperFrames：打一句話，Claude 寫網頁變成影片

> 派哥丟 FB 影片說「記一下 裝」。2026-12-29 已裝在這台 Mac，測試片輸出成功。

## 一句話

**Claude 寫一個網頁，HyperFrames 把它一格一格算成 MP4。** 免費開源（Apache 2.0），HeyGen 官方做的，GitHub 約 11.6 萬星（2026-12-29 查）。

## 怎麼用

跟 Claude 說「用 hyperframes 做一支 30 秒直式影片，介紹 ___」就會開始。影片說最強的是**丟一個網址，它把網站做成宣傳片**。

## 裝了哪 6 個技能

| 技能 | 做什麼 |
|---|---|
| hyperframes | 主技能，做影片先讀它 |
| hyperframes-cli | 檢查、預覽、輸出 |
| hyperframes-registry | 約 450 個現成元件：轉場、字幕、圖表、地圖 |
| media-use | 配樂、音效、圖片、旁白 |
| reverse-any-video | 照一支現有影片重做成可改的版本 |
| style-sampling | 套 5 種現成風格做一集 |

## 安裝記錄

- 版本 0.10.81。裝在 `~/.claude/skills`，Codex 用的 `~/.agents/skills` 也有一份
- 預設會回傳使用紀錄給 HeyGen，**已關掉**（`hyperframes telemetry disable`）
- 安裝程式會順手連到 OpenClaw、Hermes、Cursor、Copilot、Gemini，已把那些捷徑拿掉。**之後跑 `skills update` 可能又會連回去**
- 沒登入 HeyGen 帳號；本機輸出不用帳號
- 測試：6 秒直式 1080×1920、30fps，約 4 秒算完，中文字用 Mac 內建蘋方，正常
- 還沒試：配樂、旁白、丟網址做宣傳片

## 會不會花錢

本機寫網頁＋輸出不用錢，只用 Claude 額度。HeyGen 的雲端編輯器有免費方案，Pro 每月 25 美元，多的是 AI 生成影片、語音、音樂，這些用不到就不用買。

## 跟現有的怎麼分

| 想做 | 用 |
|---|---|
| 字卡、圖表、產品介紹、上字幕 | HyperFrames |
| 有畫風、有角色的動畫短片 | Lemo-Opuscar |
| 真人畫面、從零生成影片 | Muse、Veo |
| 剪自己拍的片 | Claude 直接剪，要加字卡再用 HyperFrames |

## 相關筆記

- [[lemo-opuscar-claude-code-animation-skill-2026-12]] — 外站票影片用的動畫技能
- [[claude-code-video-editing-4-steps-2026-12]] — 用 Claude Code 剪自己拍的影片
- [[muse-video-2-guide-2026-12]] — Muse 生成影片
- [[html-anything-agentic-html-editor-2026-08]] — 之前提過 HyperFrames 的筆記
- [[ai-video-sound-earshot-openverse-elevenlabs-2026-12]] — 讓 AI 剪片聽得見的 3 個聲音工具
