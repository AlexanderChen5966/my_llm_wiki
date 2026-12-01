---
title: "RSSHub 破 3.6 萬星「萬物皆可 RSS」開源神器教學：自動抓取 X、YouTube、GitHub 動態再餵給 AI 生成每日早報"
source: "https://www.aiposthub.com/rsshub-36k-open-source-ai-news-aggregator-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "RSSHub 破 3.6 萬星開源教學！透過 Docker 自架把 X、YouTube、GitHub Releases、Telegram 與 PTT 通通轉成標準 RSS，再串接 Python 與 LLM 每天早上 8 點自動生成個人與團隊 AI 科技早報。"
tags:
  - "clippings"
status: "inbox"
---
每天早上打開電腦，你是不是也陷入一樣的資訊焦慮循環？先滑二十分鐘 X（Twitter）看海外 AI 大神昨晚發了什麼新專案，再點開 YouTube 看技術頻道有沒有上新片，接著切到 GitHub 檢查常用開源套件有沒有重大版本更新，順手還要瞄一眼 PTT、Telegram 頻道與政府公告。一輪刷下來四十五分鐘過去了，腦袋塞滿演算法硬推的吵架文，真正攸關工作的核心更新卻常常漏接。

更麻煩的是，如果你想用 AI 幫自己寫「每日科技早報」，第一步就卡死在 **資料輸入源**——現代社群平台為了把用戶鎖在自家 App 裡看廣告，幾乎全面拔掉了原生 RSS 訂閱功能，甚至把官方 API 漲成天價。沒有乾淨、結構化的資料流，再強的模型也無從幫你消化資訊。

GitHub 上突破 3.6 萬星、由華人開發者 DIYgod 發起的開源傳奇專案 **RSSHub** （`DIYgod/RSSHub`），口號就只有霸氣的四個字：「 **萬物皆可 RSS** 」。它集結了全球上千位社群貢獻者維護的數千條路由（Routes），能把 X、YouTube、GitHub、Telegram、Instagram、PTT、巴哈姆特乃至各國官方公告，全部即時轉換成乾淨標準的 RSS／JSON Feed。當你把 RSSHub 自架起來並接上 LLM，你就能徹底奪回資訊主導權，每天早上八點準時在信箱或通訊軟體收到一份零演算法干擾、量身打造的 AI 情報早報。

![RSSHub 破 3.6 萬星「萬物皆可 RSS」開源神器教學：自動抓取 X、YouTube、GitHub 動態再餵給 AI 生成每日早報](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-27.png)

RSSHub 官方視覺與技術參考（來源：https://github.com/DIYgod/RSSHub）

![](https://www.youtube.com/watch?v=ItLI_uUW5rU)

官方影片與實作參考。

## RSSHub 是什麼？為什麼在 AI 時代反而比以前更重要？

很多人以為 RSS 是十年前部落格時代的產物，早就被社群媒體淘汰了。但在 2026 年的 AI Agent 與自動化浪潮下，RSS 反而迎來了最強勢的文藝復興——因為 **LLM 與自動化管線最需要的就是標準化、輕量、按時間排序且無廣告干擾的純文字結構** ，而這正是 RSS 協議的天生強項。

RSSHub 本質上是一個以 Node.js 與 TypeScript 打造的開源 RSS 生成器中間層。當你向自己的 RSSHub 伺服器發送一個特定路徑的請求（例如 `/github/release/ollama/ollama`），它會在背景抓取來源資料、清洗雜訊、寫入 Redis 快取，然後吐回一份標準的 XML 或 JSON 格式清單（只要在網址後面加上 `?format=json` 就能直接拿給程式處理）。

與市面上付費的 RSS 轉換工具或自己從頭寫爬蟲相比，自架 RSSHub 的優勢非常明顯：

| 比較項目 | RSSHub（開源自架） | RSS.app／FetchRSS（付費 SaaS） | 平台官方 API／自寫爬蟲 |
| --- | --- | --- | --- |
| **使用費用** | MIT 授權完全免費（僅需輕量主機） | 免費版限 2–5 條來源，進階方案月費 US\\$10–50+ | X 等平台 API 月費高昂；自寫維護工時大 |
| **支援平台廣度** | 數千條社群維護路由（含 PTT、Telegram、GitHub 等） | 主流社群為主，台灣在地站點支援弱 | 每新增一個網站就得重寫解析邏輯 |
| **結構化輸出格式** | 支援 RSS、Atom、JSON Feed，極適合餵給 AI | 多為標準 RSS | 完全自訂 |
| **更新與維護成本** | 網站改版通常由開源社群快速修補，拉新映像檔即修復 | 由廠商維護 | 只要來源改版就會壞，需自行追蹤修復 |
| **存取權限與隱私** | 可設 Access Key 獨享，Cookie 與帳號憑證留在自己主機 | 無法處理需私密 Cookie 的來源 | 高度可控 |
| **搭配 AI 工作流彈性** | 極高（內建過濾參數、全文輸出與 JSON 模式） | 中等 | 極高 |

除了拿來當 AI 早報的資料管線，RSSHub 還內建了非常實用的 **查詢參數過濾器** 。例如你可以在任何一條路由後方加上 `?filter=AI|LLM|Agent&limit=10`，只抓取標題或內文包含指定關鍵字的最新 10 筆內容，在資料進到 LLM 之前就先幫你省下一大筆無效的 Token 費用。

## 5 分鐘 Docker Compose 自架 RSSHub：含 Redis 快取與防濫用設定

雖然官方有提供公開測試實例 `rsshub.app`，但因為全球流量極大，公開節點經常觸發來源網站的頻率限制（Rate Limit），也無法配置私人的登入憑證（例如 X 或部分社群所需的 Cookie）。 **強烈建議花 5 分鐘用 Docker Compose 自架專屬實例** ，搭配 Redis 快取不但回應速度飛快，還能在 512MB 至 1GB 記憶體的小型主機上穩定長跑。

先建立專案資料夾並產生一組安全金鑰：

```bash
mkdir -p ~/rsshub && cd ~/rsshub
```

建立 `docker-compose.yml`：

```yaml
services:
  rsshub:
    image: diygod/rsshub:latest
    container_name: rsshub
    restart: unless-stopped
    ports:
      - "1200:1200"
    environment:
      NODE_ENV: production
      CACHE_TYPE: redis
      REDIS_URL: "redis://redis:6379/"
      # 設定私密存取金鑰，避免公開被爬蟲耗盡資源
      ACCESS_KEY: "your_strong_secret_key_here"
      # 快取時間（秒），設為 1800 代表同路由 30 分鐘內直接讀 Redis
      CACHE_EXPIRE: 1800
      # 如需處理動態渲染網站，可取消下方註解並啟用 browserless
      # PUPPETEER_WS_ENDPOINT: "ws://browserless:3000"
    depends_on:
      - redis
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:1200/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: redis:alpine
    container_name: redis
    restart: unless-stopped
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

啟動服務：

```bash
docker compose up -d
```

啟動後，你可以用 `curl` 測試是否運作正常（記得帶入你設定的 `key`）：

```bash
curl "http://localhost:1200/github/release/ollama/ollama?key=your_strong_secret_key_here&format=json" | head -c 500
```

如果你需要抓取高度依賴瀏覽器渲染的網站，可以在同一份 `docker-compose.yml` 中補上 `browserless/chrome` 容器並打開 `PUPPETEER_WS_ENDPOINT`。不過對 80% 以上的開發者與媒體早報需求而言，光是基礎的 `rsshub + redis` 雙容器組合就已經足夠輕快省資源。

## 台灣科技人與團隊必訂的 10 大 RSSHub 實用路由清單

架好之後，到底該訂閱哪些路由最有感？以下精選台灣工程師、產品經理、行銷人員與 AI 實務者最常用的路由格式，你可以直接套用到自己的實例網址 `http://localhost:1200` 後方：

| 來源平台 | RSSHub 路由範例 | 實務用途與情報價值 |
| --- | --- | --- |
| **GitHub 專案版本發布** | `/github/release/:owner/:repo` | 第一時間追蹤 Ollama、vLLM、LangGraph 等關鍵套件的新版更新與 Breaking Changes |
| **GitHub 每日熱門榜** | `/github/trending/daily/any` | 掌握全球最新爆紅開源專案，比社群轉發早 1–2 天挖到潛力工具 |
| **YouTube 頻道新片** | `/youtube/user/@頻道代號` 或 `/youtube/channel/:id` | 不被首頁演算法分心，只追蹤精選技術頻道與官方發表會 |
| **Telegram 公開頻道** | `/telegram/channel/:username` | 聚合 AI 快訊、開源情報或優惠資訊頻道，免開 App 就能讓 AI 摘要 |
| **X（Twitter）特定帳號** | `/twitter/user/:id`（需配置憑證） | 盯緊前沿模型實驗室與核心研究員動態，濾除時間軸噪音 |
| **PTT 看板熱門文章** | `/ptt/bbs/:board`（如 `Soft_Job`、`Tech_Job`） | 追蹤台灣科技業職場趨勢、硬體情報或社群討論熱點 |
| **Hacker News 精選** | `/hackernews/best` | 每天快速吸收矽谷工程師與創業者最關注的深度技術討論 |
| **arXiv 最新論文** | `/arxiv/cs.AI` 或 `/arxiv/cs.CL` | 搭配關鍵字過濾，每天自動篩選特定領域的前沿論文摘要 |
| **Product Hunt 每日榜** | `/producthunt/today` | 產品經理與獨立開發者必看，快速掌握最新 AI SaaS 與工具創意 |
| **通用網頁轉 RSS** | 搭配官方文件各國媒體與政府公告路由 | 將沒有原生 RSS 的新聞專區、更新日誌統一納入標準化管線 |

小技巧：如果你只需要某個 GitHub 專案的正式版、不想被 `alpha` 或 `beta` 測試版洗版，只要在網址加上 `?filterout=alpha|beta|rc` 即可自動剔除測試版本。

## 實戰教學：用 60 行 Python 串接 RSSHub＋LLM，每天早上 8 點自動推播 AI 早報

接下來我們直接把 RSSHub 變成一套真正能每天跑的「個人／團隊 AI 科技早報系統」。這套腳本只依賴標準的 `feedparser` 與 `httpx`，每天早上定時抓取過去 24 小時內的所有新動態，去重後交給 LLM 歸納分類，最後直接推播到 Telegram 群組或個人對話（你也可以輕鬆替換成 Discord Webhook 或 Email）。

先安裝兩個輕量套件：

```bash
pip install feedparser httpx
```

建立 `daily_briefing.py`：

```python
import os, time, feedparser, httpx
from datetime import datetime, timedelta, timezone

RSSHUB_BASE = os.environ.get("RSSHUB_BASE", "http://localhost:1200")
RSSHUB_KEY = os.environ["RSSHUB_KEY"]

# 自由增減你的專屬情報來源清單
FEEDS = [
    ("GitHub 每日熱門", f"{RSSHUB_BASE}/github/trending/daily/any?key={RSSHUB_KEY}&limit=8"),
    ("Ollama 更新", f"{RSSHUB_BASE}/github/release/ollama/ollama?key={RSSHUB_KEY}&limit=3"),
    ("Hacker News 精選", f"{RSSHUB_BASE}/hackernews/best?key={RSSHUB_KEY}&limit=8"),
    ("PTT 科技業討論", f"{RSSHUB_BASE}/ptt/bbs/Soft_Job?key={RSSHUB_KEY}&limit=6"),
]

def collect_recent_items(hours=24):
    cutoff = datetime.now(timezone.utc) - timedelta(hours=hours)
    collected = []
    for source_name, url in FEEDS:
        parsed = feedparser.parse(url)
        for entry in parsed.entries:
            pub = entry.get("published_parsed") or entry.get("updated_parsed")
            if pub:
                dt = datetime(*pub[:6], tzinfo=timezone.utc)
                if dt < cutoff:
                    continue
            title = entry.get("title", "").strip()
            link = entry.get("link", "").strip()
            summary = entry.get("summary", "").strip()[:240]
            collected.append(f"- [{source_name}] {title}\n  連結：{link}\n  節錄：{summary}")
    return "\n".join(collected)

def generate_briefing(raw_text):
    if not raw_text.strip():
        return "過去 24 小時內沒有新的追蹤項目。"
    prompt = f"""你是台灣資深科技主編。請根據以下過去 24 小時透過 RSSHub 收集到的原始動態，撰寫一份精簡、高含金量的「每日 AI 與科技早報」（繁體中文）：

【原始資料】
{raw_text[:12000]}

【輸出格式要求】
1. 挑出最值得關注的 5–8 則重點，依「開源工具與更新」、「產業與工程討論」分類。
2. 每則用 2 句話講清楚「是什麼」以及「為什麼值得在意」，並保留原始連結。
3. 最後附上一段 80 字以內的「今日行動建議」（例如某個套件值得測試、某個趨勢值得團隊留意）。
4. 嚴禁編造資料中沒有的數字或事實。"""

    res = httpx.post(
        os.environ["LLM_API_URL"],
        headers={"Authorization": f"Bearer {os.environ['LLM_API_KEY']}"},
        json={
            "model": os.environ.get("LLM_MODEL", "gemini-2.5-flash"),
            "messages": [{"role": "user", "content": prompt}],
            "temperature": 0.3,
        },
        timeout=60,
    )
    res.raise_for_status()
    return res.json()["choices"][0]["message"]["content"]

def push_telegram(text):
    url = f"https://api.telegram.org/bot{os.environ['TG_BOT_TOKEN']}/sendMessage"
    # Telegram 單則訊息上限 4096 字，分段送出避免截斷
    for i in range(0, len(text), 3800):
        httpx.post(url, json={"chat_id": os.environ["TG_CHAT_ID"], "text": text[i:i+3800]}, timeout=20)

if __name__ == "__main__":
    raw = collect_recent_items(hours=24)
    report = generate_briefing(raw)
    today = datetime.now().strftime("%Y-%m-%d")
    push_telegram(f"☀️ {today} AI 科技情報早報\n\n{report}")
```

最後只要在伺服器的 `crontab -e` 加上一行排程，設定每天台灣時間早上 8 點自動執行：

```
0 8 * * * cd /home/user/rsshub && /usr/bin/python3 daily_briefing.py >> briefing.log 2>&1
```

如果團隊本身已經有用閱讀器（如 Miniflux、FreshRSS、Inoreader 或 Follow），你也可以一邊用閱讀器手動瀏覽原文，一邊讓這套腳本每天早上把濃縮版推送到公司 Slack 或 Telegram 頻道，讓非技術同事三分鐘內就能跟上產業脈動。

## 進階玩法：把 RSSHub 變成企業情報室與自動化工作流的統一入口

除了個人每日科技早報，RSSHub 在台灣新創團隊、公關行銷與軟體研發部門還有三種極具爆發力的自動化用法，能幫團隊每週省下數小時的人工巡檢工時：

1. **研發團隊「開源套件安全與升級雷達」** ：現代專案動輒依賴數十個核心套件（如 Next.js、FastAPI、Ollama、Docker、PostgreSQL）。工程團隊可以把這些專案的 `/github/release/:owner/:repo` 全部串進 RSSHub，再透過自動化流程過濾出標題含有 `security`、`breaking` 或主版本號變動的更新，由 AI 摘要成三點「升級影響評估」，直接發到團隊的 Slack 技術頻道，再也不用等線上環境出事才發現漏掉安全修補。
2. **行銷與內容團隊「熱門題材早鳥雷達」** ：將產業關鍵 KOL 的 YouTube 頻道、Product Hunt 每日榜單、GitHub Trending 以及 PTT 相關看板全部集中訂閱，每晚由排程腳本丟給 LLM 進行主題聚類與熱度評分，隔天一早編輯會議打開文件就能看到「過去 24 小時全球討論度竄升最快的前五個 AI 工具與台灣社群反應」，徹底告別盲目跟風。
3. **結合閱讀器打造「零演算法深度閱讀流」** ：如果你偏好自己挑選想深讀的原文，可以把自架的 RSSHub 網址直接匯入開源閱讀器（如 FreshRSS、Miniflux）或現代跨平台閱讀器（如 Follow、NetNewsWire）。透過 RSSHub 內建的 `?mode=fulltext` 全文輸出參數，連原本只給兩行預覽的網站都能在閱讀器內完整展開，讓你把寶貴的注意力只留給真正值得細讀的長文。

## 長期穩定維運的四大關鍵細節

把 RSSHub 當作團隊日常情報中樞時，以下四個維運習慣決定它能不能穩跑一整年都不出包：

1. **善用 Redis 快取與合理輪詢頻率** ：切忌把同一條路由設成每分鐘抓取一次。對 X、Instagram 或 YouTube 這類風控嚴格的平台，把 `CACHE_EXPIRE` 設在 `1800`（30 分鐘）至 `3600`（1 小時）最安全，既不會錯過重要消息，也不會觸發 IP 封鎖。
2. **定期更新 Docker 映像檔** ：因為外部網站前端結構與 API 隨時可能微調，RSSHub 社群幾乎每週都有路由修補。建議每兩週執行一次 `docker compose pull && docker compose up -d`（或搭配 Watchtower 自動更新），就能保持路由高可用率。
3. **為需要登入的平台建立專用小號** ：像 X（Twitter）等部分路由若需要配置認證 Token 或 Cookie，請務必使用專門的追蹤小號，並透過環境變數注入容器，切勿把自己的主力帳號直接放上公開伺服器。
4. **控制輸入 LLM 的字數與成本** ：當你訂閱超過 30 條路由時，一天可能累積上百篇文章。實務上建議先在 RSSHub 網址端用 `limit` 與 `filter` 做第一層篩選，進到 Python 腳本後再依來源權重截斷字數，最後交給性價比高的輕量級模型（或本地 Ollama）做摘要，一整個月的 API 成本往往不到一杯超商咖啡的錢。

透過 RSSHub 把散落各處的碎片資訊收斂成乾淨的資料流，你不再是被演算法牽著鼻子走的滑手機觀眾，而是擁有一座 24 小時全自動運作的個人情報室。

## 延伸閱讀

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/)

## 常見問題（FAQ）

### Q1：RSSHub 一定要自己架設嗎？直接用官方公開網址 rsshub.app 不行嗎？

偶爾測試一兩條訂閱源可以直接用官方公開節點，但如果要搭配自動化腳本每天抓取、或訂閱 X／YouTube／PTT 等熱門來源，強烈建議自架。公開節點因為全球共享流量，經常出現 `429 Too Many Requests` 限流錯誤，且無法讓你填入個人 Cookie 或設定專屬存取金鑰。

### Q2：現在還抓得到 X（Twitter）的推文動態嗎？需要付費買官方 API 嗎？

可以，而且不需要購買高昂的 X 官方付費 API。RSSHub 社群維護了透過帳號憑證（Cookie／Auth Token）運作的 X 路由，只要在自己的 `docker-compose.yml` 環境變數中填入對應設定即可正常運作。不過仍建議使用專門的追蹤帳號並搭配 Redis 長快取，避免過於頻繁請求導致帳號被風控。

### Q3：如果我想追蹤的台灣本地網站或公司公告不在 RSSHub 支援清單裡怎麼辦？

你有兩個選擇：第一，RSSHub 支援社群開源貢獻，熟悉 JavaScript／TypeScript 的開發者通常只需寫 30 至 50 行 Cheerio 解析程式就能新增一條自訂路由；第二，如果你的需求只是單純盯某個公告網頁有沒有新文字出現，反而更適合搭配 Changedetection.io 直接做網頁異動偵測。

### Q4：除了 Telegram，這套 AI 早報腳本也能推播到 LINE、Discord 或 Email 嗎？

完全可以。腳本中最後的 `push_telegram()` 函式只有短短幾行，你可以輕鬆換成 Discord Incoming Webhook（只要一行 HTTP POST）、Slack Webhook、LINE Messaging API 的 Push 端點，或是透過 Gmail SMTP／Resend API 每天早上寄出一封排版精美的 HTML 電子報給全團隊。

### Q5：自架 RSSHub 會很吃伺服器硬體資源嗎？家裡的舊電腦或便宜 VPS 跑得動嗎？

非常省資源。在沒有啟用 Puppeteer 瀏覽器渲染的情況下，`rsshub + redis` 兩個容器合計通常只佔用 200MB 到 400MB 記憶體，連最入門的 1 vCPU、1GB RAM 雲端主機或家中 NAS 都能輕鬆負荷。只有當你大量訂閱需要無頭瀏覽器渲染的動態網站時，才需要升級到 2GB 以上的記憶體規格。