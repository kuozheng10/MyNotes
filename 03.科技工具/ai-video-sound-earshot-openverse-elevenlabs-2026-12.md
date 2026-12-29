---
title: 讓 AI 剪片「聽得見」——Earshot、Openverse、ElevenLabs
source: "[FB Reel 傑少 Jay Cheng](https://www.facebook.com/reel/1181434470875670)（2026-11-16）、[GitHub Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)"
tags: [Claude Code, 剪片, 音效, 配樂, Earshot, Openverse, ElevenLabs]
date: 2026-12-29
category: 科技工具
---

# 讓 AI 剪片「聽得見」：3 個聲音工具

> 派哥丟 FB 影片說「記一下」。作者要留言「音效」才給連結，下面是我自己查的。

## 一句話

**Claude 剪片剪不好，常常是因為聽不到。** 音效放哪、多大聲都用猜的，這三個工具補這一塊。

| 工具 | 做什麼 | 費用 |
|---|---|---|
| **Earshot** | 用一句話生音效；也能聽檔案，講出像什麼、多大聲、時間點對不對 | 免費（MIT） |
| **Openverse** | 搜尋開放授權的音效和音樂，影片說 500 多萬筆 | 免費 |
| **ElevenLabs** | AI 音效、複製自己的聲音做旁白 | 付費 |

## Earshot（最值得看）

- GitHub：Leonxlnx/earshot，約 8,100 星（2026-12-29 查）
- 922 種音效用程式算出來，只用 CPU，生出來的可以自由用
- 「聽」的功能要另外下載模型，約佔 2.2 GB；只生音效約 350 MB
- **不是配樂工具**：內建音樂只有 3 段短循環
- 它能量音量、對時間、描述聲音，但**好不好聽還是要人決定**
- 從 GitHub 裝，PyPI 上同名的 `earshot` 是別人的專案：
  `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`

## Openverse 要注意授權

不是全部都「免版權」。每筆授權不同：

- **CC0**：最省事，不用標作者
- **CC BY**：可以用，要標作者
- **有 NC 的**：不能商用

搜尋時勾 CC0 就好。實測搜 whoosh＋CC0 有 240 筆，字卡滑入的音效夠用。

## 對派哥

- 你的影片現在：旁白是免費的微軟語音，配樂和音效是 Claude 用程式算的，所以比較陽春
- **先做**：下一支改從 Openverse 挑 CC0 音樂和音效，不用裝東西也不用錢
- **再考慮**：Earshot，讓 Claude 自己檢查音效有沒有對到畫面
- **先不買**：ElevenLabs，除非想用自己的聲音當旁白。只複製自己的聲音，不要拿家人或別人的

## 相關筆記

- [[claude-code-video-editing-4-steps-2026-12]] — 用 Claude Code 剪片 4 步驟
- [[hyperframes-heygen-html-to-video-2026-12]] — HyperFrames 做影片
- [[lemo-opuscar-claude-code-animation-skill-2026-12]] — 動畫短片
