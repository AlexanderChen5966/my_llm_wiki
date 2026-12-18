---
title: "Claude SEO 是什麼？3.1 萬星 Claude Code SEO 技能組與 GEO 實戰教學"
source: "https://www.aiposthub.com/agricidaniel-claude-seo-universal-skill/"
author:
  - "[[Philo]]"
published: 2026-11-23
created: 2026-11-30
description: "解析 GitHub 破 3.1 萬星的 AgriciDaniel/claude-seo：整合技術 SEO、E-E-A-T、Schema 驗證、AI 搜尋（GEO）與 Agent 就緒度檢測的 Claude Code 免費外掛教學。"
tags:
  - "clippings"
status: processed
---
做網站 SEO 健檢最花時間的，往往不是看不懂報表，而是工具太分散：技術爬蟲開一個軟體、Core Web Vitals 跑另一個網站、Schema 驗證開第三個分頁，最後還得自己整理優先順序寫成簡報。

在 GitHub 累積突破 31,726 顆星的開源專案 **AgriciDaniel/claude-seo** ，直接把整支專業 SEO 顧問團隊搬進你的終端機。只要在 Claude Code 輸入 `/seo audit <網址>`，10 到 15 分鐘就能產出完整的行動清單。

這套以 MIT 授權開源的 Claude Code 外掛，結合了技術 SEO、內容品質（E-E-A-T）、結構化資料、AI 搜尋引擎最佳化（GEO）以及代理就緒度（Agent Readiness），目前在 GitHub 上已有超過 3,888 項測試通過驗證。

![AgriciDaniel/claude-seo GitHub 官方專案封面圖，展示 Claude Code 萬用 SEO 技能組與 20 位專業代理](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/agricidaniel-claude-seo-universal-skill-official.png)

Claude SEO 將 29 個子技能與 20 位專責代理整合進 Claude Code，一次涵蓋技術 SEO、E-E-A-T 與 AI 搜尋 GEO。（圖／GitHub AgriciDaniel/claude-seo） 圖片來源： [GitHub AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo?ref=aiposthub.com) 。

## 為什麼它跟一般 SEO 工具不一樣？從「給警告」變成「給計畫」

傳統 SEO 健檢工具一次會吐出幾百條黃色與紅色警告，卻不會告訴你哪一條影響營收、該先改哪一頁。更麻煩的是，許多商業 SaaS 工具的檢查規則還沒跟上 Google AI Overviews 與 ChatGPT 搜尋引用邏輯。

Claude SEO 在最新架構中（依官方 README 記載，已從早期 26 項擴充至 **29 個子技能與 20 位專業代理** ），執行健檢時最多會同時派出 **17 位專責代理** 平行掃描網站，最後整合成依影響力排序的優先行動計畫。

每條建議都會明確交代「依據什麼標準判斷」、「前後相依條件是什麼」，以及「改完之後要怎麼驗證確實有效」。此外，專案也內建自家網站實測數據：新站上線前 12 週即取得 10.8K 次 Google Search Console 點擊與 99 分行動版 PageSpeed 成績。

延伸閱讀： [Google 開源 stitch-skills 與 modern-web-guidance：用 SKILL.md 終結 AI 寫出過時前端碼的痛點](https://www.aiposthub.com/stitch-skills-modern-web-guidance-agent-skill-md/)

## 六大核心指令群組與專責代理分工總覽

在 Claude Code 中輸入 `/seo` 即可看到所有指令。官方將 30 個核心與擴充指令劃分為六大領域，並指派對應的 Claude Sonnet 或 Opus 專責代理處理：

| 指令群組 | 代表指令與功能 | 對應專責代理範例 |
| --- | --- | --- |
| **健檢與規劃** | `/seo setup`、`/seo doctor`、`/seo audit <url>`、`/seo page <url>`、`/seo plan <type>` | 依 SaaS、電商、在地商家、媒體或代理商自動調整權重 |
| **技術 SEO** | `/seo technical`、`/seo sitemap`、`/seo images`、`/seo hreflang`、`/seo google`、`/seo drift` | `seo-technical`、`seo-sitemap`、`seo-performance`、`seo-drift` |
| **內容與 E-E-A-T** | `/seo content`、`/seo content-brief`、`/seo cluster`、`/seo sxo`、`/seo competitor-pages` | `seo-content`（Opus）、`seo-cluster`（Opus）、`seo-sxo`（Opus） |
| **Schema 與 AI 搜尋** | `/seo schema`、`/seo geo`（AI Overviews/GEO）、`/seo agentic`（llms.txt、WebMCP） | `seo-schema`、`seo-geo`（Opus）、`seo-agentic` |
| **在地、外鏈與電商** | `/seo local`、`/seo maps`、`/seo backlinks`、`/seo ecommerce` | `seo-local`、`seo-maps`、`seo-backlinks`、`seo-ecommerce` |
| **擴充整合工具** | `/seo image-gen`、`/seo seranking`、`/seo profound`、`/seo bing`、`/seo unlighthouse` | 支援 Bing IndexNow 提交、Unlighthouse 整站跑分與 AI 引用追蹤 |

其中特別值得台灣網站經營者注意的，是 `/seo geo` 與 `/seo agentic` 兩個現代化檢查項目。前者專注評估網頁被 Google AI Overviews、ChatGPT、Perplexity 與 Gemini 引用的機率；後者則檢查 `llms.txt`、Markdown 支援度、WebMCP 與 Lighthouse Agentic Browsing 就緒度。

而 `/seo drift` 更內建 SQLite 快照監控（`baseline | compare | history`），能幫企業內部的 SEO 團隊或接案顧問追蹤網站改版前後的指標飄移，避免工程師上線新功能時不小心把 `noindex` 或 `robots.txt` 改壞。

## 深入拆解三大關鍵新戰場：GEO、Agent 就緒度與內容工作流

許多台灣網站經營者已經發現，2026 年的搜尋流量不再只看 Google 傳統十條藍色連結。當使用者直接向 ChatGPT、Perplexity、Gemini 或 Google AI Overviews 提問時，網站是否「容易被 AI 引用」成了全新指標。

Claude SEO 針對這波趨勢，將多項高階分析交給推理能力較強的 **Claude Opus** 代理負責，包含以下三個最具實務價值的模組：

1. **AI 搜尋最佳化（`/seo geo`）** ：由 `seo-geo` 代理檢查網頁的實體明確度、事實陳述結構與權威引用訊號，評估內容被 Google AI Overviews、AI Mode、ChatGPT 與 Perplexity 收錄引用的機率。
2. **Agent 就緒度檢測（`/seo agentic`）** ：由 `seo-agentic` 代理實際檢測網站對 AI 代理的友善度，包含 `llms.txt` 設定、純文字／Markdown 版本支援、 **WebMCP** 介面以及 **Lighthouse Agentic Browsing** 評分。
3. **主題叢集與搜尋體驗（`/seo cluster` 與 `/seo sxo`）** ：前者依據真實 SERP 搜尋結果進行語意分群，避免網站內部文章互相搶關鍵字；後者則結合使用者故事與人物誌，優化頁面轉換體驗。

此外，對於需要經營多國市場的跨境電商或 SaaS 團隊，`/seo hreflang` 能自動檢查多語系標記是否互指正確並協助生成標準 XML 語法；`/seo programmatic` 則能協助規劃大規模程式化 SEO 著陸頁架構，避免掉入低品質重複內容的陷阱。

延伸閱讀： [Anthropic 官方 2.3 萬星 Claude 免費互動課程懶人包：從提示工程、Tool Use 到提示詞評測一次上手](https://www.aiposthub.com/anthropic-courses-23k-stars-claude-tutorials/)

## 成本與隱私比較：自備 Claude Code 方案 vs 商業 SEO 軟體

多數商業 SEO 平台（如 Ahrefs、Semrush 或企業級爬蟲）月費動輒 99 至 999 美元，且所有網站數據與競品清單都必須上傳到第三方伺服器。請專業顧問公司做一次完整健檢，報價更常落在數千美元起跳。

Claude SEO 的優勢在於完全運行於你自己的電腦上，健檢報告直接以 Markdown、JSON 檔案保存，也能透過 `/seo google report` 串接 Google Search Console、GA4、PageSpeed 與 CrUX 數據，轉為美觀的 PDF 交付客戶。

以下整理自官方 README 的市場方案對比，讓企業與接案顧問能快速評估導入效益：

| 評估維度 | 傳統人工手動檢查 | 委外 SEO 顧問公司 | 商業 SEO SaaS 軟體 | Claude SEO（開源外掛） |
| --- | --- | --- | --- | --- |
| **單次健檢耗時** | 4 至 8 小時 | 1 至 3 週 | 10 至 45 分鐘 | **10 至 15 分鐘** |
| **預估花費** | 內部工程與行銷工時 | 專案約 2,000 至 15,000+ 美元 | 每月 99 至 999 美元 | **免費（僅需既有 Claude Code 方案）** |
| **資料隱私歸屬** | 留存本機 | 需提供給外部團隊 | 上傳至第三方雲端平台 | **完全留存於本機電腦** |
| **AI 搜尋（GEO）覆蓋** | 視人員經驗而定 | 視團隊能力而定 | 常落後最新規範數個月 | **內建 GEO 與 Agent 就緒度檢查** |
| **產出交付格式** | 試算表或文件 | 簡報檔案 | 網頁儀表板與 CSV | **可保留的 Markdown、PDF 與 JSON** |

## 安裝與第一次執行教學：三行指令完成環境部署

使用前需先確認本機已安裝 **Claude Code 1.0.33 或更新版本** 。打開 Claude Code 終端機後，依序輸入以下三行外掛指令即可完成安裝：

```bash
/plugin marketplace add AgriciDaniel/claude-seo
/plugin install claude-seo@agricidaniel-claude-seo
/seo setup
```

執行 `/seo setup` 時，系統會自動建立獨立隔離的 Python 執行環境與無頭瀏覽器（Chromium），不會弄亂你本機原本的 Python 套件。安裝後隨時可執行 `/seo doctor` 檢查環境健康度。

若你習慣手動安裝或想先檢視腳本內容，macOS 與 Linux 使用者也能透過 Git 複製安裝：

```bash
git clone --depth 1 https://github.com/AgriciDaniel/claude-seo.git
bash claude-seo/install.sh
```

Windows 使用者則建議採用 `git clone` 搭配 PowerShell 執行 `install.ps1`（官方特別提醒避免直接用 `irm | iex`，以免觸發安全防護攔截）：

```powershell
git clone --depth 1 https://github.com/AgriciDaniel/claude-seo.git
powershell -ExecutionPolicy Bypass -File claude-seo\install.ps1
```

環境準備就緒後，只要在終端機啟動 `claude`，接著輸入 `/seo audit https://example.com`，就能看著 17 位 AI 代理同步對目標網站進行全面體檢。

## 實戰健檢流程拆解：從網站辨識到九項擴充整合

當你對一個網址發起 `/seo audit` 時，Claude SEO 並不是盲目套用同一張檢查表，而是會依序走完三個明確階段：

1. **商業型態自動辨識** ：系統會先判斷目標網站屬於 SaaS 軟體服務、在地實體商家、電商購物站、內容媒體出版商或行銷代理商，並動態調整技術權重與結構化資料檢查標準。
2. **多代理平行掃描（Fan-out）** ：主控流程最多同時分派 17 位專責代理，分別檢視爬蟲索引、Core Web Vitals、E-E-A-T 內容深度、Schema JSON-LD 語法、GEO 引用潛力與圖片最佳化。
3. **產出可驗證的優先行動清單** ：所有問題會依「影響力與修正成本」排序，明確指出某項錯誤會影響哪個指標，以及修正後該用哪一項工具或指令覆核。

若你是專業接案顧問或企業內部行銷團隊，還可以搭配專案提供的 **9 項選配擴充（Optional Extensions）** ，把即時第三方 SEO 數據接進同一份報告中：

- **Google 官方數據串接** ：透過 `/seo google` 整合 Google Search Console（GSC）、GA4、PageSpeed Insights、CrUX 實地體驗數據與 Indexing API，直接把真實曝光與點擊趨勢寫進 PDF 報告。
- **AI 搜尋市佔率與引用追蹤** ：利用 `/seo seranking` 追蹤網站在 ChatGPT、Gemini、Perplexity、AI Overviews 與 AI Mode 的曝光比例；搭配 `/seo profound` 則可檢視時間序列的 LLM 引用變化。
- **整站跑分與自動化送審** ：透過 `/seo unlighthouse` 在本機對全站多頁面執行 Lighthouse 效能與無障礙檢測，並用 `/seo bing` 透過 IndexNow 主動推送更新網址給搜尋引擎。
- **視覺與資產輔助** ：支援 `/seo image-gen` 產出符合 SEO 情境的頁面配圖，以及 `seo-posthog` 代理協助分析使用者行為漏斗。

## 台灣團隊導入建議：三個立即可用的高報酬指令

面對多達 30 個指令，剛上手的台灣網站團隊不必一次全跑，建議先從以下三個高投資報酬率的情境切入：

- **新文章上線前檢查（`/seo content` 與 `/seo schema`）** ：請代理檢查文章是否具備清楚的作者專業度訊號（E-E-A-T）、段落結構是否利於 AI 摘要抽取，並自動補齊 `Article` 與 `FAQPage` 的 JSON-LD 結構化資料。
- **改版上線前後比對（`/seo drift baseline` 與 `compare`）** ：網站每次大改版或更換前端框架前，先建立 SQLite 基準快照，上線後立刻比對是否有重要頁面被誤設 `noindex`、Canonical 指向錯誤或 Sitemap 遺漏。
- **在地門市與電商衝刺（`/seo local` 與 `/seo ecommerce`）** ：台灣中小企業或門市品牌可優先檢查 Google 商家檔案（GBP）與評論策略；電商網站則可針對商品頁規格、庫存標記與分類頁內鏈結構進行深度體檢。

延伸閱讀： [讓 AI 像人一樣幫你滑滑鼠填表單！Browser Use 12.1 萬星開源瀏覽器代理完整實戰與避坑指南](https://www.aiposthub.com/browser-use-121k-stars-ai-browser-agent-automation-guide/)

## 常見問題（FAQ）

### Q1: Claude SEO 完全免費嗎？需要額外付費買 API 嗎？

Claude SEO 本體採用 MIT 授權完全免費開源。執行時使用你本機的 Claude Code 訂閱額度；只有當你主動啟用 Google Search Console、SE Ranking 或 Profound 等 9 項選配擴充時，才需要對應服務的憑證或帳號。

### Q2: 執行 /seo setup 會不會影響我電腦裡原本的 Python 環境？

不會。根據官方說明，`/seo setup` 會建立完全隔離的 Python 虛擬環境與專用 Chromium，不會更動系統全域的 Python 設定。

### Q3: 它支援繁體中文網站或台灣在地商家 SEO 嗎？

支援。技術 SEO、Core Web Vitals、Schema.org 結構化資料、Hreflang 多語系設定以及 `/seo local`（Google 商家檔案與地圖排名）皆為通用網頁標準，繁體中文網站與台灣電商同樣適用。

### Q4: 這個工具適合誰使用？不會寫程式的行銷人員能用嗎？

非常適合 SEO 代理商、企業內部行銷團隊與自由接案顧問。只要會打開終端機啟動 Claude Code 並輸入 `/seo audit <網址>` 等斜線指令，就能產出結構化的 Markdown 與 PDF 報告，不需手寫程式碼。

### Q5: 公開免費版跟 AI Marketing Hub Pro 版本有什麼差別？

GitHub 上以 MIT 授權釋出的 `AgriciDaniel/claude-seo` 已包含完整的 29 個子技能、20 位專業代理與 30 項斜線指令，功能完全開放給所有人免費使用。作者另外在社群提供 Pro 搶先體驗版，主要是讓成員提早測試尚未公開的新功能。