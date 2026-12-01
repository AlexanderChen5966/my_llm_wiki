---
title: "SearXNG 破 2 萬星開源無追蹤元搜尋引擎教學：零 API 費用幫 Open WebUI、Dify 與本地 AI Agent 加上即時聯網能力"
source: "https://www.aiposthub.com/searxng-open-source-private-metasearch-ai-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "SearXNG 是 GitHub 破 2 萬星的開源元搜尋引擎，整合 70+ 搜尋來源並去除廣告追蹤；開啟 JSON 格式即可零 API 費用為 Open WebUI、Dify、Perplexica 與本地 AI Agent 加上即時聯網搜尋能力。"
tags:
  - "clippings"
status: "inbox"
---
許多開發者在自己的電腦或伺服器上成功跑起 Ollama、Open WebUI、Dify 或是自寫的 LangGraph 多代理系統後，很快就會撞上第一道現實高牆： **本地模型不懂今天剛發生的事，一旦要讓 AI Agent 連網查最新資料，搜尋 API 的帳單馬上開始飆升** 。

無論是專為 AI 設計的 Tavily、Serper、Brave Search API，還是 Google Custom Search API，免費額度往往在幾天密集的 Agent 測試與深度研究（Deep Research）迴圈中就消耗殆盡，接著就得開始按次計費。更麻煩的是，有些商業搜尋 API 還會記錄你的查詢軌跡，對重視隱私或企業內部研究場景來說並不理想。

這正是 **SearXNG（`searxng/searxng`）** 在 GitHub 突破 2 萬顆星、成為整個開源 AI 社群「標配聯網後端」的原因。它是一套免費、開源、無廣告且不追蹤使用者的 **元搜尋引擎（Metasearch Engine）** ，能夠同時向 Google、Bing、DuckDuckGo、Wikipedia、GitHub、arXiv 等超過 70 個搜尋引擎發起請求、彙整去重後回傳乾淨結果；更重要的是，只要修改一行設定開啟 `json` 輸出格式，你就能零 API 費用為 Open WebUI、Dify、Perplexica 與任何自研 AI Agent 裝上無限額度的即時聯網大腦。

![SearXNG 破 2 萬星開源無追蹤元搜尋引擎教學：零 API 費用幫 Open WebUI、Dify 與本地 AI Agent 加上即時聯網能力](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-25.jpg)

SearXNG 官方視覺與技術參考（來源：https://github.com/searxng/searxng）

![](https://www.youtube.com/watch?v=m_gnqic6u_Q)

官方影片與實作參考。

## SearXNG 的核心運作原理：為什麼是本地 AI 的最佳聯網後端？

SearXNG 本身並不自己爬遍整個網際網路建立索引，而是扮演「隱私代理與結果聚合器」的角色。當使用者或 AI Agent 送出一個查詢詞（例如 `2026 Docker Compose 最佳實踐`）時，SearXNG 會依照設定的分類與權重，並行呼叫多個上游搜尋引擎，自動剝除廣告連結、追蹤參數（如 UTM、點擊跳轉追蹤碼），將所有來源的標題、摘要與網址重新排序並去重，最後輸出給前端。

對 AI 應用開發者而言，SearXNG 帶來四個無可取代的實戰優勢：

1. **零 API 費用與無硬性請求配額** ：自架在自己主機或內網的 SearXNG 沒有每個月 1,000 次免費額度的天花板，特別適合需要連續發起 10–30 次子查詢的 Deep Research Agent 或自動化資料蒐集管線。
2. **原生支援結構化 JSON 輸出** ：只要在設定檔啟用 `json` 格式，呼叫 `/search?q=關鍵字&format=json` 就能直接拿回乾淨的結構化陣列（包含 `title`、`url`、`content`、`engine`、`score`），不需要寫脆弱的 HTML 爬蟲解析網頁版面。
3. **跨來源多元視角（70+ 引擎自由開關）** ：你可以針對不同任務客製化搜尋範圍——寫程式代理只開啟 `github`、`stackoverflow`、`arch wiki`；學術研究代理只開啟 `arxiv`、`google scholar`、`pubmed`；新聞摘要代理則鎖定 `google news`、`bing news` 與 `duckduckgo`，大幅降低雜訊。
4. **開源 AI 生態系原生支援度最高** ：包含 Open WebUI、Dify、Perplexica（開源版 Perplexity）、OpenHands 與主流 MCP Server，幾乎都在設定介面內建了 SearXNG 選項，填入網址就能立刻接上。

## SearXNG vs Tavily vs Serper vs Brave Search API：成本與適用場景對比

在決定是否自架 SearXNG 前，先客觀比較它與目前主流商業 AI 搜尋 API 的優缺點與成本差異，避免在不適合的場景踩雷：

| 比較項目 | SearXNG（開源自架） | Tavily API | Serper（Google 代理） | Brave Search API |
| --- | --- | --- | --- | --- |
| **API 呼叫費用** | **完全免費** （僅自架主機與頻寬成本） | 免費 1,000 次／月，超額約 USD 0.008／次起 | 一次性贈送 2,500 次，之後約 USD 0.001／次 | 免費 2,000 次／月，付費方案約 USD 3–5／千次 |
| **每月 5 萬次查詢成本** | **USD 0** （需注意分散請求避免被擋） | 約 USD 350–400／月 | 約 USD 50／月 | 約 USD 150–250／月 |
| **多引擎聚合能力** | **最強** （70+ 來源：Google、Bing、arXiv、GitHub 等） | 專為 LLM 優化的自有聚合與網頁抽取 | 單純對應 Google 搜尋結果 | Brave 獨立自有搜尋索引 |
| **內文自動清洗（Markdown）** | 僅回傳標題、網址與摘要（需另搭 Crawl4AI／Jina 抓全文） | **原生內建** ，可直接回傳清洗後的網頁全文 | 僅回傳 SERP 摘要，抓全文需另付費 | 回傳摘要與結構化片段 |
| **高併發穩定性與風控** | 單一資料中心 IP 高頻打 Google 易觸發驗證碼 | 極高，免擔心 IP 封鎖 | 極高，官方處理反爬蟲 | 極高，正規 API 授權 |
| **隱私保護程度** | **最高** ，查詢紀錄完全留在本地 | 查詢經由第三方雲端伺服器 | 查詢經由第三方雲端伺服器 | 隱私友善，但仍須連外呼叫 |

從實務經驗來看，最聰明的做法不是二選一，而是 **分層配置** ：個人日常使用 Open WebUI、團隊內部 20 人以內的 AI 知識助理、開發測試階段的 Agent 迴圈，全部優先走免費自架的 **SearXNG** ，直接省下 90% 以上的搜尋帳單；若你的產品需要面向外部數千名用戶提供高併發商業搜尋服務，再考慮購買 Serper 或 Tavily 作為主線或備援，避免單一主機 IP 遭上游搜尋引擎限流。

## Docker Compose 自架 SearXNG 完整教學（關鍵：開啟 JSON API 給 AI 呼叫）

部署 SearXNG 非常輕量，只需要一個主容器加上選配的 Valkey（Redis 相容快取，用於限流與快取結果），記憶體佔用不到 256MB。但新手最常卡關的地方在於： **官方預設為了防止公開實例被爬蟲濫用，預設關閉了 `json` 輸出格式** 。只要照著下面步驟修改 `settings.yml`，3 分鐘就能打通 AI 聯網。

### 步驟一：建立目錄結構與設定檔

```bash
mkdir -p ~/searxng/searxng && cd ~/searxng
```

在 `~/searxng/searxng/settings.yml` 建立客製化設定檔（請將 `secret_key` 換成 `openssl rand -hex 32` 產生的亂數）：

```yaml
use_default_settings: true

server:
  # 務必替換為隨機 64 字元十六進位金鑰
  secret_key: "replace_with_your_64_char_random_hex_secret"
  limiter: false # 僅限內網或個人私用時可關閉限流，公開對外請改為 true
  image_proxy: true

search:
  safe_search: 0
  autocomplete: "google"
  default_lang: "zh-TW"
  # 關鍵設定：必須明確加入 json，Open WebUI、Dify 與 Python 才能呼叫 API
  formats:
    - html
    - json

engines:
  - name: google
    disabled: false
  - name: bing
    disabled: false
  - name: duckduckgo
    disabled: false
  - name: wikipedia
    disabled: false
  - name: github
    disabled: false
  - name: arxiv
    disabled: false
```

### 步驟二：撰寫 docker-compose.yml 並啟動

在 `~/searxng/docker-compose.yml` 寫入以下內容：

```yaml
services:
  searxng:
    image: docker.io/searxng/searxng:latest
    container_name: searxng
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./searxng:/etc/searxng:rw
    environment:
      - SEARXNG_BASE_URL=http://localhost:8080/
      - TZ=Asia/Taipei
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
    logging:
      driver: "json-file"
      options:
        max-size: "1m"
        max-file: "1"
```

啟動服務並用 `curl` 驗證 JSON API 是否正常吐出繁體中文搜尋結果：

```bash
docker compose up -d

# 測試 JSON API 是否成功啟用
curl -s "http://127.0.0.1:8080/search?q=SearXNG+Open+WebUI&format=json&language=zh-TW" | head -c 500
```

只要終端機印出 `{"query": "SearXNG Open WebUI", "results": [...]}` 這樣的標準 JSON 結構，就代表你的免費私有搜尋引擎已經完全就緒，可以馬上接進各種 AI 平台了。

## 三大實戰串接教學：Open WebUI、Dify 與 Python AI Agent

### 1\. 串接 Open WebUI（幫本地 Ollama 加上一鍵聯網搜尋）

這是最受個人開發者與中小企業歡迎的組合。打開你的 Open WebUI 管理員後台，依照以下路徑設定：

1. 進入 **管理員面板（Admin Panel）→ 設定（Settings）→ 網路搜尋（Web Search）** 。
2. 開啟「啟用網路搜尋（Enable Web Search）」。
3. 在「網路搜尋引擎（Web Search Engine）」下拉選單選擇 **`searxng`** 。
4. 在「SearXNG Query URL」欄位填入： - 若 Open WebUI 與 SearXNG 在同一個 Docker Network：`http://searxng:8080/search?q=<query>` - 若透過本機埠口互連：`http://host.docker.internal:8080/search?q=<query>`
5. 建議將「搜尋結果數量（Search Result Count）」設為 `5`（兼顧上下文長度與回答準確度），點擊儲存。

完成後，回到一般對話視窗點亮輸入框下方的地球圖示（Web Search），你本機跑的 Qwen、Llama 或 Gemma 模型立刻就能上網查最新新聞、套件版本與技術文件，並附上可點擊的來源引用標記。

### 2\. 串接 Dify 工作流（打造零費用即時研究 Agent）

在自架的 Dify 平台中，可以直接在「工具（Tools）」市集啟用內建的 **SearXNG 插件** ，或是使用「HTTP 請求節點」呼叫你的私有端點：

- **使用內建工具** ：填入 SearXNG 基礎網址（例如 `http://searxng:8080`），在 Agent 或 Workflow 節點中選擇搜尋分類（`general`、`news`、`science`、`it`）即可使用。
- **進階搭配全文抓取** ：因為 SearXNG 回傳的是搜尋結果摘要，若工作流需要閱讀整篇網頁長文，可以在 Dify Workflow 中把 SearXNG 吐出的前 3 筆 `url`，串接開源的 **Crawl4AI** 或 **Firecrawl** 節點轉為乾淨 Markdown 後，再餵給 LLM 進行深度分析，這套全開源組合的效果幾乎媲美付費版 Perplexity Pro。

### 3\. 封裝為 Python AI Agent 工具（適用於 LangGraph／MCP）

如果你想在自己開發的 Python Agent 或 MCP Server 裡加入免費聯網能力，只需要不到 25 行程式碼就能把 SearXNG 封裝成標準工具函式：

```python
import requests

SEARXNG_URL = "http://127.0.0.1:8080/search"

def search_web_via_searxng(query: str, max_results: int = 5, categories: str = "general") -> list[dict]:
    """透過自架 SearXNG 進行零費用即時聯網搜尋"""
    params = {
        "q": query,
        "format": "json",
        "language": "zh-TW",
        "categories": categories,
    }
    resp = requests.get(SEARXNG_URL, params=params, timeout=15)
    resp.raise_for_status()
    data = resp.json()

    cleaned = []
    for item in data.get("results", [])[:max_results]:
        cleaned.append({
            "title": item.get("title", ""),
            "url": item.get("url", ""),
            "snippet": item.get("content", ""),
            "engine": item.get("engine", ""),
        })
    return cleaned

if __name__ == "__main__":
    for idx, res in enumerate(search_web_via_searxng("PostgreSQL pgvector HNSW 調校"), 1):
        print(f"{idx}. {res['title']}\n   {res['url']}\n   {res['snippet']}\n")
```

### 4\. 串接 Perplexica 與本地 MCP Server：打造零月費深度研究工作站

除了 Open WebUI、Dify 與自寫 Python 腳本之外，SearXNG 也是開源社群打造「自架版 Perplexity」的核心拼圖。例如極受歡迎的開源 AI 搜尋引擎 **Perplexica** ，其官方 Docker Compose 預設就直接內嵌一個 SearXNG 容器：當你提出一個複雜的研究問題（例如「比較 2026 年三大開源向量資料庫在千萬級資料下的記憶體消耗」），系統會先由 LLM 拆解出多組精準搜尋關鍵字，交給 SearXNG 並行檢索網頁與學術論文，再透過 Embedding 模型對抓回來的網頁片段做語意重排，最後生成一篇附帶完整參考來源的結構化報告。

此外，對於每天使用 Claude Desktop、Cursor 或其他支援 **MCP（Model Context Protocol）** 開發環境的工程師來說，也可以直接掛載社群開源的 `mcp-searxng` 伺服器，只需在設定檔中指定 `SEARXNG_URL=http://127.0.0.1:8080`，就能讓寫程式的 AI 代理在遇到陌生報錯訊息、新版框架語法變動或第三方套件文件更新時，自動透過你的本機 SearXNG 上網查最新官方文件與 GitHub Issues，完全不用額外申請任何付費搜尋金鑰。

## 針對不同 AI 任務調校 settings.yml：提升檢索準確率的進階技巧

多數人把 SearXNG 跑起來後就再也沒動過設定檔，其實只要花五分鐘針對 AI 查詢的特性微調 `settings.yml`，就能讓聯網回答的品質與回應速度明顯跳升一截：

- **精簡啟用引擎清單以降低尾端延遲** ：預設同時開啟過多冷門引擎會拖慢整體回應速度，因為 SearXNG 需要等待多個上游回傳。建議日常 AI 問答只保留 `google`、`bing`、`duckduckgo`、`brave`、`wikipedia` 五個主力綜合引擎，並將 `outgoing.request_timeout` 設為 `3.0` 秒、`max_request_timeout` 設為 `6.0` 秒，避免單一上游卡住整段 AI 對話。
- **依任務類型明確傳入 `categories` 與 `time_range` 參數** ：在開發 Agent 工具時，不要讓所有問題都無腦丟進 `general`。遇到程式錯誤排查就指定 `categories=it`，查詢近期科技動態或政策公告就加上 `categories=news&time_range=week`，查詢論文則指定 `categories=science`，能直接過濾掉大量內容農場與過時 SEO 文章。
- **搭配 Valkey（Redis）快取重複查詢** ：如果是多人共用的團隊 Open WebUI 或自動化新聞監控排程，極容易在短時間內重複搜尋相似關鍵字。在 `docker-compose.yml` 補上一個輕量 `valkey/valkey:8-alpine` 容器並於 `settings.yml` 填入 `valkey.url`，不僅能大幅加快重複查詢的回應速度，還能有效降低對上游搜尋引擎的請求頻率，減少被限流的機率。

## 實戰避坑指南：解決被 Google 封鎖、回傳空陣列與效能調校

自架 SearXNG 跑起來很簡單，但要讓它長期穩定不掉鏈子，以下四個實戰踩雷點一定要掌握：

| 常見異常狀況 | 背後真正原因 | 建議解決方案 |
| --- | --- | --- |
| **呼叫 API 回傳 `403 Forbidden`** | `settings.yml` 未開啟 `json` 格式，或觸發內建限流 | 確認 `search.formats` 包含 `json`，且內網私用環境將 `server.limiter` 設為 `false` |
| **Google 引擎頻繁逾時或無結果** | 雲端機房（如 AWS／GCP／DigitalOcean）IP 被 Google 視為機器人 | 在 `settings.yml` 同時啟用 `bing`、`duckduckgo`、`brave`、`qwant` 分散來源，或將 SearXNG 跑在住宅寬頻網路 |
| **Open WebUI 報錯連線失敗** | 容器間無法透過 `localhost` 互通 | 讓 Open WebUI 與 SearXNG 加入同一個 Docker Network，並改用容器名稱 `http://searxng:8080` 連線 |
| **AI 抓到太多過時舊文章** | 查詢未帶時間範圍參數 | 呼叫 API 時加上 `time_range=week` 或 `month`（支援 `day`、`week`、`month`、`year`），強迫回傳最新資訊 |

最後提醒一個資安底線： **千萬不要把關閉了 `limiter` 且開啟 `json` 格式的 SearXNG 直接暴露在公開網際網路上** ，否則不出兩天就會被全世界的自動化爬蟲掃到並拿去當免費跳板，很快把你的伺服器 IP 打進各大搜尋引擎黑名單。將它嚴格限制在 `127.0.0.1`、內部 Docker Network 或加上反向代理 Basic Auth 驗證，就能安全無虞地享受零費用的 AI 聯網體驗。

## 延伸閱讀

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/)

## 常見問題（FAQ）

### Q1：自架 SearXNG 拿來給個人或公司內部 AI Agent 搜尋，會不會有法律或合規問題？

SearXNG 是採用 AGPL-3.0 授權的合法開源元搜尋專案，個人或小型團隊在合理頻率下透過它聚合公開網頁搜尋結果屬於常見的技術實踐。但仍應避免對單一上游搜尋引擎發起高併發、短時間數萬次的惡意抓取，以免違反上游服務條款或導致 IP 被封鎖；若為大型商業對外產品，建議改採官方授權的商業搜尋 API。

### Q2：為什麼我在 Open WebUI 裡輸入中文問題，SearXNG 回傳的卻多是英文網頁？

這通常是 `settings.yml` 中的 `default_lang` 仍停留在預設值 `all` 或 `en`。請將 `default_lang` 改為 `zh-TW`，並在 Open WebUI 的 SearXNG Query URL 加上語言參數（例如 `http://searxng:8080/search?q=<query>&language=zh-TW`），繁體中文結果的排序權重就會大幅提升。

### Q3：SearXNG 跟 Perplexica（或 Vane）是什麼關係？

SearXNG 負責底層的「多引擎即時搜尋與結果聚合」，而 Perplexica 則是建立在 SearXNG 之上的「開源 AI 搜尋問答介面（對標 Perplexity）」。當你部署 Perplexica 時，它的底層預設就是透過 Docker 串接一個 SearXNG 容器來幫你上網找資料，再交由本地 Ollama 或雲端 LLM 撰寫附帶引用的深度解答。

### Q4：一台樹莓派（Raspberry Pi）或家裡 NAS 可以順暢跑 SearXNG 嗎？

完全沒問題。SearXNG 本身非常輕量，支援 `linux/amd64` 與 `linux/arm64` 架構，在樹莓派 4／5 或家用 NAS 上僅需約 150MB–250MB 記憶體即可流暢運作。而且跑在家用住宅寬頻網路上的最大好處，是住宅 IP 不容易像大型雲端機房 IP 那樣被 Google 或 Bing 誤判為爬蟲，搜尋成功率反而更高。

### Q5：除了文字網頁，SearXNG 的 JSON API 也能幫 AI 搜尋新聞、圖片或學術論文嗎？

可以。只要在請求參數中指定 `categories`，例如 `categories=news` 搜尋最新新聞、`categories=science` 鎖定 arXiv 與學術資料庫、`categories=it` 聚焦 GitHub 與技術文件，或是 `categories=images` 搜尋圖片網址，就能讓你的多模態或多代理系統針對不同任務取得最精準的資料來源。