---
title: "Blinko 是什麼？GitHub 破 1.8 萬星開源 AI 卡片筆記神器：專為碎片靈感設計、內建 RAG 語意檢索與本地模型支援"
source: "https://www.aiposthub.com/blinko-open-source-ai-card-notes-rag-guide-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "Blinko 是 GitHub 破 1.8 萬星的開源 AI 卡片筆記工具，專為捕捉碎片靈感打造，原生內建 pgvector RAG 語意問答與自動標籤，支援本地 Ollama 與雲端 API，徹底解決筆記越存越找不到痛點。"
tags:
  - "clippings"
status: processed
---
打開你的 LINE 一人群組、手機內建備忘錄，或是那個建了幾十個資料夾的 Notion 工作區——裡面是不是也躺著數百則「當下覺得超有啟發、隨手記下來，結果三個月後完全忘記它存在」的靈感碎片？傳統長文筆記軟體的致命傷在於「記錄門檻太高、回顧成本更高」：你得先想好這段話該放進哪個資料夾、取什麼標題、打哪些標籤，結果靈感早就跑掉了；就算硬著頭皮存起來，只要忘記當初用的精確關鍵字，再也搜不出來。

在 GitHub 上突破 1.8 萬顆星的開源專案 **Blinko（`blinko-space/blinko`）** ，正是專為「碎片化思考」與「AI 主動喚醒記憶」而生的次世代卡片筆記神器。它融合了經典卡片筆記（類似 Flomo、Memos）的極速輸入體驗，並把 **AI RAG 語意檢索** 直接內建在核心架構裡，更支援串接本地 **Ollama** 模型或主流雲端 API。

這意味著你從今以後不需要強迫自己整理複雜的資料夾樹，只要把想法、書摘、會議金句或程式碼片段隨手丟進 Blinko，剩下的分類、關聯與檢索全交給 AI。這篇教學將帶你完整認識 Blinko 的運作機制、與 Flomo／Obsidian／Memos 的差異對照、完整的 Docker Compose 自架教學，以及如何串接本地 Ollama 打造零月費、100% 隱私不外洩的個人第二大腦。

![Blinko 是什麼？GitHub 破 1.8 萬星開源 AI 卡片筆記神器：專為碎片靈感設計、內建 RAG 語意檢索與本地模型支援](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-24.jpg)

Blinko 官方視覺與技術參考（來源：https://github.com/blinko-space/blinko）

![](https://www.youtube.com/watch?v=W4QVu_BTGcw)

官方影片與實作參考。

## Blinko 的核心設計哲學：為什麼卡片筆記天生最適合 AI RAG？

很多人試過把上萬字的超長會議紀錄或論文丟進筆記 AI，結果檢索品質參差不齊；反觀卡片筆記每一則通常只有 50 到 300 字，剛好聚焦在「單一概念、單一靈感或單一待辦」，這在 RAG（檢索增強生成）領域其實是天然最理想的「語意分塊（Semantic Chunk）」。Blinko 正是抓準這個特性，打造出四大核心亮點：

- **雙模式切換（Blinko 閃念 vs Note 長文）** ：日常捕捉靈感時使用「閃念（Blinko）」卡片流，免填標題、輸入完按下快捷鍵立刻送出；當累積了足夠多的碎片想法準備整合成文章、報告或專案規格時，可以一鍵轉換或撰寫完整的 Markdown 長文（Note），同時兼顧輕量與深度。
- **原生內建 RAG 語意問答（基於 PostgreSQL＋pgvector）** ：你不需要自己額外架設向量資料庫或寫 Python 腳本。每當你新增一則筆記，Blinko 會自動呼叫設定好的 Embedding 模型將文字轉成向量存入底層的 `pgvector`。日後只要在搜尋框或 AI 對話介面用自然語言提問（例如：「我上個月看過一篇講快取雪崩的解法，裡面提到哪三個步驟？」），即使筆記裡完全沒出現「快取雪崩」這四個字，AI 也能憑語意精準撈出原始卡片並幫你總結。
- **AI 自動打標籤與靈感改寫** ：輸入完碎片想法後，AI 可以自動根據既有標籤體系推薦或補上 `#標籤`，也能幫你把口語雜亂的語音轉文字筆記，一鍵潤飾成條理分明的待辦清單或社群貼文草稿。
- **全平台跨裝置與資料完全自主** ：Blinko 提供響應式網頁版（支援 PWA 安裝到手機桌面）以及基於 Tauri 打造的輕量級桌面／行動端應用（支援 macOS、Windows、Linux、iOS 與 Android），所有文字、圖片與向量資料都存在你自己的伺服器或 NAS 中，徹底擺脫雲端筆記突然漲價、停服或審查內容的風險。

## Blinko vs Flomo vs Memos vs Obsidian：個人筆記工具完整對比

市場上已經有許多優秀的卡片筆記與知識管理軟體，Blinko 的定位到底跟它們差在哪裡？以下透過一張實戰對比表幫你快速判斷哪一款最契合你的使用習慣：

| 比較維度 | Blinko（開源自架） | Flomo 浮墨筆記（SaaS） | Memos（開源自架） | Obsidian（本地檔案） |
| --- | --- | --- | --- | --- |
| **核心定位** | AI 原生碎片靈感＋RAG 卡片筆記 | 純粹流暢的雲端卡片靈感筆記 | 極簡輕量、類 Twitter 動態牆筆記 | 深度雙向連結、長文與個人知識庫 |
| **內建 AI RAG 語意問答** | **原生內建** （pgvector＋自動向量化） | 僅高階付費方案提供有限 AI 功能 | 無原生內建，需靠外部外掛或腳本 | 需自行安裝 Copilot／Smart Connections 等外掛 |
| **本地免費模型（Ollama）** | **原生完整支援** （對話＋Embedding） | 不支援（純雲端封閉服務） | 需透過第三方整合 | 需透過社群外掛設定 |
| **資料隱私與主權** | 100% 自架掌控（PostgreSQL） | 存放於官方雲端伺服器 | 100% 自架掌控（SQLite／Postgres） | 100% 存於本機 Markdown 檔 |
| **費用與同步成本** | **完全免費** （自備伺服器或本機 Docker） | 進階會員約新台幣 1,200–2,000 元／年 | 完全免費 | 本體免費，官方跨裝置同步 USD 4–8／月 |
| **最適合的讀者族群** | 想靠 AI 整理碎片靈感、重視隱私的自架愛好者 | 不想碰技術部署、追求極簡手機記錄體驗者 | 只需要輕量公開／私密動態牆的極簡主義者 | 習慣深度寫作、自訂外掛與本機檔案控管者 |

可以看到，Blinko 精準填補了 **Memos 缺乏原生 AI 檢索** 以及 **Flomo 無法自架且 AI 功能受限** 的市場空白。對於每天在通勤、閱讀或寫程式過程中會冒出大量零碎想法的開發者、文字創作者與產品經理來說，Blinko 幾乎是目前開源生態中開箱體驗最完整的 AI 卡片筆記方案。

## Docker Compose 自架 Blinko 教學（3 分鐘快速啟動含 pgvector）

Blinko 採用 Next.js（tRPC）全端框架搭配支援 `pgvector` 的 PostgreSQL 資料庫，整個系統只需要兩個容器就能跑起來，對硬體資源非常友善，家裡的舊電腦、Mac Mini、Synology NAS 或一台每月 5 美元（約新台幣 160 元）的雲端 VPS 都能輕鬆勝任。

### 步驟一：建立目錄並撰寫 docker-compose.yml

建立獨立目錄並在其中新增 `docker-compose.yml`（請務必將 `NEXTAUTH_SECRET` 與資料庫密碼改為你自己產生的強隨機字串）：

```yaml
services:
  blinko-website:
    image: blinkospace/blinko:latest
    container_name: blinko-website
    environment:
      NODE_ENV: production
      NEXTAUTH_URL: "https://notes.example.com"
      # 請用 openssl rand -hex 32 產生安全隨機金鑰
      NEXTAUTH_SECRET: "replace_with_your_random_64_char_secret"
      DATABASE_URL: "postgresql://blinko:StrongBlinkoPass123!@postgres:5432/blinko"
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    ports:
      - "1111:1111"
    volumes:
      - blinko_files:/app/.blinko

  postgres:
    image: pgvector/pgvector:pg16
    container_name: blinko-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: blinko
      POSTGRES_USER: blinko
      POSTGRES_PASSWORD: "StrongBlinkoPass123!"
      TZ: Asia/Taipei
    volumes:
      - blinko_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U blinko -d blinko"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  blinko_files:
  blinko_pgdata:
```

> 特別留意：資料庫映像檔必須使用 `pgvector/pgvector:pg16` 而非一般的 `postgres:16`，這樣 Blinko 才能正常建立向量索引並啟用內建 RAG 功能。

### 步驟二：啟動服務與完成首次註冊

執行啟動指令：

```bash
docker compose up -d
docker compose logs -f blinko-website
```

等待容器顯示伺服器在 `1111` 埠口就緒後，打開瀏覽器輸入 `http://<伺服器IP>:1111`，即可建立你的第一個管理員帳號。完成註冊後，強烈建議進入「設定（Settings）→ 基本設定」將「允許新使用者註冊」關閉，確保這座個人知識庫只屬於你或受邀的家人／團隊成員。

## 零月費 100% 離線隱私：串接本地 Ollama 與雲端 API 設定指南

Blinko 最強大的地方在於其靈活的 AI 供應商架構。你可以在後台自由混搭「對話生成模型（LLM）」與「向量嵌入模型（Embedding）」，甚至讓兩者完全跑在自己電腦的本地 Ollama 上，日記、財務規劃與公司點子一字都不會離開你的主機。

### 本地 Ollama 推薦模型組合（針對繁體中文最佳化）

如果你是在個人電腦（如 Mac Apple Silicon 16GB+ 統一記憶體，或配備 8GB–16GB VRAM 顯卡的 Windows／Linux 主機）同時跑 Ollama 與 Blinko，建議先在終端機拉取對繁體中文語意理解最精準的 Embedding 模型與對話模型：

```bash
# 拉取繁體中文檢索表現優異的多語系 Embedding 模型
ollama pull bge-m3

# 拉取輕量快速的中文對話模型（若記憶體充裕可改用 14b 或 32b）
ollama pull qwen2.5:7b
```

接著在 Blinko 左側選單進入 **設定 → AI 設定** ，依照以下參數填入即可啟用全本地 RAG：

| 設定欄位 | 本地 Ollama 範例填法 | 雲端高性價比 API 範例填法 |
| --- | --- | --- |
| **AI Provider（供應商）** | `Ollama` | `OpenAI` 或相容介面（Gemini／DeepSeek／OpenRouter） |
| **API Endpoint（位址）** | `http://host.docker.internal:11114`（預設埠為 `11434`，Docker 連宿主機常用 `host.docker.internal:11434`） | 依各供應商官方端點（如 `https://api.openai.com/v1`） |
| **Chat Model（對話模型）** | `qwen2.5:7b` | 依需求選擇輕量高速模型（兼顧速度與成本） |
| **Embedding Model（向量模型）** | `bge-m3`（或 `nomic-embed-text`） | `text-embedding-3-small` |
| **Embedding Dimensions（維度）** | `1024`（`bge-m3` 對應維度） | `1536` |

> **避坑提醒** ：Linux 主機上的 Docker 容器預設可能無法解析 `host.docker.internal`，可以在 `docker-compose.yml` 的 `blinko-website` 服務底下加上 `extra_hosts: ["host.docker.internal:host-gateway"]`，並確認本機 Ollama 已設定 `OLLAMA_HOST=0.0.0.0` 允許容器網段存取。設定完成後，別忘了點擊「重建向量索引（Rebuild Embedding）」，讓既有筆記全部完成向量化。

## 日常高效率用法：把 Blinko 變成你的自動知識捕手

光有好工具不夠，搭配正確的使用習慣才能讓 Blinko 發揮最大威力。許多人剛裝好卡片筆記時會充滿熱情，兩週後卻又打回原形，原因通常是「輸入路徑太長」與「沒有建立固定回顧節奏」。以下分享四個台灣使用者最實用的日常工作流，幫你把碎片靈感真正轉化成可用資產：

1. **手機桌面捷徑＋語音輸入秒記靈感** ：把 Blinko 網址透過 iOS Safari 或 Android Chrome「加入主畫面」安裝為 PWA，搭配手機內建語音輸入，通勤想到文章標題、客戶痛點或專案點子時，5 秒鐘就能說完存檔，回到電腦前再請 AI 一鍵整理成條列大綱，大幅降低動筆阻力。
2. **Webhook／API 串接 LINE 或 Telegram 機器人** ：Blinko 提供標準的存取金鑰（Access Token）與建立筆記 API。你可以用幾行腳本或自動化平台，把平常傳給自己 Telegram Bot 的網頁連結、書摘圖片或程式碼片段直接寫入 Blinko，徹底取代雜亂無章、完全無法語意搜尋的「LINE 一人群組」。
3. **每週五讓 AI 幫你做「靈感週報覆盤」** ：每週結束前打開 Blinko 的 AI 對話視窗，輸入：「幫我整理這七天內所有關於『AI 工作流』或『產品點子』的閃念，歸納出三個最值得下週優先執行的行動項目」，原本沉睡的碎片瞬間變成可執行的產出與寫作大綱。
4. **「閃念轉長文」的漸進式寫作法** ：平時看到好數據或觀點，不要強迫自己當下寫成千字長文，只要先用 Blinko 卡片記下核心論點與出處連結並加上主題標籤；等到準備寫部落格文章、技術提案或季報時，先用 RAG 語意檢索把過去三個月相關的十幾張卡片一次撈出來，直接轉換成 Note 長文草稿，寫作效率能直接翻倍。

## 自架 Blinko 的硬體選型、備份與隱私安全建議

由於 Blinko 往往會存放個人最真實的想法、工作會議摘錄、財務規劃甚至生活日記，自架時的資料安全與備份習慣絕對不能馬虎。以下整理個人自架時最實用的維運檢查清單：

- **硬體與記憶體配置建議** ：如果只跑 Blinko 搭配雲端 API，一台 1 vCPU、2GB RAM 的輕量主機或家中 NAS 就綽綽有餘；若打算在同一台機器上連同本地 Ollama（`bge-m3`＋`qwen2.5:7b`）一起跑全離線 RAG，建議至少配備 16GB 統一記憶體的 Apple Silicon Mac，或是擁有 8GB 以上 VRAM 獨立顯卡的桌機與迷你主機，回答延遲才能壓在數秒內。
- **定期雙重備份不可少** ：所有文字與向量資料存在 `blinko_pgdata` 卷中，上傳的圖片與附件則放在 `blinko_files` 目錄。建議透過每日排程腳本執行 `pg_dump` 匯出 SQL 並連同附件目錄壓縮，異地同步至個人雲端硬碟或另一顆外接硬碟，防止硬碟損壞導致多年筆記歸零。
- **關閉公開註冊並啟用強制 HTTPS** ：首次建立完自己的帳號後，第一時間在後台關閉「允許新使用者註冊」，並搭配反向代理啟用 HTTPS 憑證或改走 Tailscale 內網連線，確保個人第二大腦既方便隨身存取又滴水不漏。

## 延伸閱讀

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/)

## 常見問題（FAQ）

### Q1：沒有獨立顯卡的主機或低階雲端 VPS 可以跑 Blinko 嗎？

完全可以。Blinko 本體加上 PostgreSQL（pgvector）非常輕量，在沒有 GPU 的 2GB RAM 雲端主機或 NAS 上就能流暢運行。如果主機本身沒有算力跑本地 Ollama，只需要在 Blinko 的 AI 設定中填入雲端 API Key（例如 OpenAI 或 Gemini），每天記錄數十則筆記的向量化與問答費用每個月通常不到一杯飲料的錢。

### Q2：如果我以後想換用其他 Embedding 模型，原本的筆記會壞掉嗎？

不會影響原始筆記文字。你的所有筆記原文都安全存放在 PostgreSQL 的一般資料表中；若日後更換了不同維度的 Embedding 模型（例如從 `nomic-embed-text` 換成 `bge-m3`），只需在 Blinko 後台的 AI 設定頁面重新執行一次「重建向量索引（Rebuild Index）」，系統就會自動用新模型重新計算所有卡片的向量。

### Q3：Blinko 支援從 Flomo 或現有的 Markdown 筆記匯入嗎？

支援。Blinko 內建匯入與匯出工具，支援匯入標準 Markdown 檔案以及常見卡片筆記的備份格式，同時也可以隨時將所有筆記一鍵匯出為標準 Markdown 壓縮包，確保個人數位資產擁有完整的遷移自由。

### Q4：Blinko 可以當作團隊共用的知識庫使用嗎？

Blinko 的核心定位偏向「個人第二大腦」與「小型工作室的靈感牆」，雖然支援建立多個帳號並將特定卡片設為公開連結分享，但它並沒有企業級的部門空間權限樹或多人即時游標協作功能。如果你的需求是 10 人以上的公司內部 SOP 與團隊 Wiki，建議改用前面介紹的 Outline 或 Docmost。

### Q5：手機在外面想存取家裡自架的 Blinko，最安全的連線方式是什麼？

如果只是個人使用，最推薦的方式是在家裡主機與手機上同時安裝 **Tailscale** 或 **ZeroTier** 虛擬私人網路，完全不需要把主機埠口暴露在公開網際網路上就能安全連線；如果你希望透過自訂網域公開連線並搭配手機 PWA，則建議使用 **Cloudflare Tunnel** 搭配強制 HTTPS，並在後台關閉公開註冊。