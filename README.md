# 當企業把決策交給 AI：Palantir、開放權重與企業主權深度導讀

本目錄收錄整合自 Palantir 執行長 Alex Karp 兩場 2026 年 12 月談話的繁體中文深度導讀、兩支影片的完整非官方繁中譯文，以及雙語同步字幕播放器。導讀主線聚焦於一個工程與採購問題：當企業將模型接進內部資料與決策流程後，誰掌握資料、業務邏輯、權限與切換能力？

## 製作聲明與模型分工

> 本導讀的分析、撰稿、翻譯、查證與概念封面均由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

- **素材閱讀與前置整理**：AGY（字幕檢視、Web Search）、Claude Sonnet（時間軸、引文與術語對照）。
- **多模型獨立查證**：AGY、Codex（`gpt-6.1-terra`）、Claude Sonnet 分別核對 SEC 財報／股權申報、國會法案草案與官方公告，彙整於 [research/source-ledger.md](research/source-ledger.md)。
- **主控撰稿與審稿**：Codex（`gpt-6.1-terra`）統合撰稿；Claude Sonnet 獨立事實與結構審稿；Claude Opus 執行 `editor-in-chief` 總編潤稿與重點標示。
- **逐句字幕與譯文**：AGY 批次初譯、Claude Sonnet 逐句修詞、Claude Opus 跨片統一審查。兩支影片譯文均未對照原音逐字校對，僅供研究與對照閱讀。
- **概念封面與圖表**：Codex `imagegen` 生成雙比例無字概念封面；架構示意採用手工撰寫並通過幾何／字級檢查的雙版 SVG 與直向 Mermaid。

## 檔案清單

- [palantir-ai-sovereignty.md](palantir-ai-sovereignty.md) — 整合深度導讀主文（Markdown）
- [index.html](index.html) — 整合深度導讀獨立網頁（含 `.gh-ui` 純 CSS 互動索引）
- [translation-interview.html](translation-interview.html) — 影片 1（外媒專訪）完整繁中譯文
- [player-interview.html](player-interview.html) — 影片 1 中英雙語同步播放器
- [translation-aipcon12.html](translation-aipcon12.html) — 影片 2（AIPCon 12 開場演講）完整繁中譯文
- [player-aipcon12.html](player-aipcon12.html) — 影片 2 中英雙語同步播放器
- [images/hero-16x9.png](images/hero-16x9.png) / [images/hero-9x16.png](images/hero-9x16.png) — 桌面／手機雙比例概念封面
- [images/section-finetune-16x9.png](images/section-finetune-16x9.png) / [images/section-finetune-9x16.png](images/section-finetune-9x16.png) — 微調決策紀錄雙面刃概念插圖
- [images/fig-ontology-zh.svg](images/fig-ontology-zh.svg) / [images/fig-ontology-zh-mobile.svg](images/fig-ontology-zh-mobile.svg) — 企業 AI 主權系統分層動態 SVG 雙版
- [images/fig-decision-flow-zh.svg](images/fig-decision-flow-zh.svg) / [images/fig-decision-flow-zh-mobile.svg](images/fig-decision-flow-zh-mobile.svg) — 企業 AI 導入決策鏈動態 SVG 雙版
- [images/fig-governance-zh.svg](images/fig-governance-zh.svg) / [images/fig-governance-zh-mobile.svg](images/fig-governance-zh-mobile.svg) — Palantir 與 Anthropic 控制權結構對照動態 SVG 雙版

## 原始資料與逐字稿位置

1. **外媒專訪（`NJuVfCYdADc`）**：[YouTube 原片](https://www.youtube.com/watch?v=NJuVfCYdADc)（Deirdre Bosa，2026-12-11，20 分 49 秒）
   - 本地原字幕：`transcription/Palantir's_Alex_Karp_on_Anthropic’s_One_Model_to_Rule_Everything_&_Why_He's_Backing_Open_Source_NJuVfCYdADc.srt`
   - 譯本定稿：`research/v1_interview/cues_final.json`
2. **AIPCon 12 開場演講（`NOeI8IakioU`）**：[YouTube 原片](https://www.youtube.com/watch?v=NOeI8IakioU)（Palantir，2026-12-10，9 分 59 秒）
   - 本地重轉字幕：`transcription/subtitle_251de6e36845c78974de8faa25224c21cb6575d2.srt`（由本機 Whisper `turbo` + `mps` 鎖定英文轉錄）
   - 譯本定稿：`research/v2_aipcon12/cues_final.json`

## 重要一手來源

- [Palantir Ontology 架構文件](https://www.palantir.com/docs/foundry/architecture-center/ontology-system)
- [Palantir & Thinking Machines Lab 聯合公告](https://markets.financialcontent.com/lightport.lightport5/article/bizwire-2026-12-10-palantir-and-thinking-machines-lab-partner-to-enable-commercial-customers-to-train-and-own-their-ai-models)
- [Palantir 2026 Q3 10-Q (SEC)](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm)
- [Anthropic S-1/A (SEC)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm)
- [TRACE Act 議員提案公告](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)
- [波蘭國防部採購 AI 系統公告](https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje)

## 交付狀態

- **已發布（2026-12-12）**
  - 公開網址：https://lushinshang.github.io/palantir-ai-sovereignty/
  - GitHub Repository：https://github.com/lushinshang/palantir-ai-sovereignty （commit `abf6d8a`）
  - 譯文與播放器：
    - [專訪全文譯文](https://lushinshang.github.io/palantir-ai-sovereignty/translation-interview.html)｜[專訪雙語播放器](https://lushinshang.github.io/palantir-ai-sovereignty/player-interview.html)
    - [AIPCon 12 全文譯文](https://lushinshang.github.io/palantir-ai-sovereignty/translation-aipcon12.html)｜[AIPCon 12 雙語播放器](https://lushinshang.github.io/palantir-ai-sovereignty/player-aipcon12.html)
