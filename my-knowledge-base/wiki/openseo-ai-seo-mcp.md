---
title: OpenSEO：把 SEO 分析封裝成 MCP + AI Skills 的開源工具
date: 2026-07-03
tags: [ai/agent, ai/mcp, type/concept]
source: https://tools.wingzero.tw/article/sn/3966
type: article
status: processed
asset_value: 55
---

OpenSEO 是專為 AI Agent 打造的開源 SEO 工具，把關鍵字研究、SERP 分析、排名追蹤、網站健檢、競對分析封裝成可直接安裝的 **AI Skills**，並內建 **MCP Server**，讓 Claude Code、Codex 等 Agent 直接呼叫真實 SEO 資料完成分析。是 Semrush / Ahrefs 的開源替代。

## T（核心論點）

LLM 本身無法取得即時 SEO 數據。OpenSEO 的核心價值是把 SEO 能力封裝成 AI 可直接呼叫的技能（Skills）+ MCP 工具，讓模型不只給建議，而是能取得真實資料並完成分析——把重複性 SEO 工作交給 Agent 自動化。

## B（適用場景）

- SEO 顧問、數位行銷團隊、技術 SEO 工程師
- AI Agent 開發者、想建 AI SEO Workflow 的企業、Indie Hacker
- 規劃新網站內容（自動關鍵字研究+SERP）、營運期定期追排名/競對/產報告

## R（主要內容）

**定位**：不是單純網站分析工具，而是完整 AI SEO 工具，支援自架部署，透過 MCP Server 提供給各種支援 MCP 的 Agent。

**功能**：關鍵字研究、SERP 分析、排名追蹤、網域分析、競對分析、反向連結分析、網站健檢、MCP Server 整合、AI Agent Skills、自架部署。

**兩大特色**：
- **內建 Skills 系統**：官方把常見 SEO 工作封裝成可直接安裝的 Skills，Agent 不需每次重設計 Prompt 或查詢流程即可執行關鍵字分析、跨站表現比較、競對資料整理。
- **MCP 支援**：內建 MCP Server，Agent 需查關鍵字/分析網站/取排名時直接經 MCP 呼叫，貼近即時資料而非模型推測。

**成本**：開源自架、依實際使用量選資料來源；SEO 資料主要來自第三方供應商，查詢成本依串接服務而定（非固定訂閱）。

## C（對自身的啟發）

- [ ] 「把領域能力封裝成 Skills + MCP 供 Agent 呼叫」是本知識庫 kit 的同一設計哲學（對照 paper-discovery 經 MCP 搜尋）
- [ ] Skills（本地封裝工作流）+ MCP（連即時外部資料）的分工，呼應 agent-skills-vs-mcp
- [ ] 開源自架 + 第三方資料按量計費的模型，可作為工具選型參考

## 補充資料

**2026-12-15 補充（來源：AI Post Hub〈Claude SEO 是什麼？3.1 萬星 Claude Code SEO 技能組與 GEO 實戰教學〉，Philo，2026-11-23，https://www.aiposthub.com/agricidaniel-claude-seo-universal-skill/ ）**：同類工具——把 SEO 做成 Claude Code 外掛（skills＋subagents）。⚠️ 星數、「3,888 項測試」、自家站 12 週 10.8K 點擊、成本對比表**皆轉述作者 README、未實測**；作者另有付費 Pro 搶先版。
- **AgriciDaniel/claude-seo**（MIT）：29 個子技能＋20 個專責代理，做成 `/seo` 指令；`/seo audit <url>` 先辨識網站類型（SaaS／電商／在地／媒體／代理商）調整權重，再**最多平行派 17 個代理**，產出依影響力與修正成本排序的行動清單
- **與 OpenSEO 的差別**：OpenSEO 走 MCP 取第三方即時 SEO 資料；claude-seo 以本機爬取＋分析為主，GSC／GA4／PageSpeed／CrUX、SE Ranking、Profound、Bing IndexNow 等是 9 項選配擴充（需各自憑證）
- **值得看的指令**：`/seo geo`（被 AI Overviews／ChatGPT／Perplexity 引用的可能性）、`/seo agentic`（llms.txt、Markdown 版本、WebMCP、Lighthouse Agentic Browsing）、`/seo drift`（SQLite 快照 baseline／compare，抓改版後誤設 `noindex`、canonical 錯指、sitemap 遺漏）
- **模型分工**：內容、叢集、GEO 等分析派 Opus，其餘用 Sonnet
- **安裝**：需 Claude Code 1.0.33 以上，`/plugin marketplace add AgriciDaniel/claude-seo` → `/plugin install` → `/seo setup`（建隔離 Python 環境與 Chromium）；Windows 建議 clone 後跑 `install.ps1`，**避免 `irm | iex`**
- 平行 subagent 審查架構可對照 [[research/ai-marketing-suite-claude-skills]]；GEO／llms.txt 概念見 [[aeo-implementation-llms-txt]]、[[aeo-seo-geo-llmo-glossary]]

## 相關連結

- [[agent-skills-vs-mcp]] — Skills vs MCP 分工
- [[mcp-fastmcp-server]] — MCP Server 建置
- [[firecrawl-web-scraping-for-agents]] — 為 Agent 設計的網頁擷取
- [[trek-self-hosted-travel-planner]] — 自架應用內建 MCP 供 Agent 操作（同類案例）
