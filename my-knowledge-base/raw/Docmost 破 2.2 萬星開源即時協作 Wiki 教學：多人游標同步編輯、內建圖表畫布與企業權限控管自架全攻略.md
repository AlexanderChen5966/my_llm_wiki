---
title: "Docmost 破 2.2 萬星開源即時協作 Wiki 教學：多人游標同步編輯、內建圖表畫布與企業權限控管自架全攻略"
source: "https://www.aiposthub.com/docmost-22k-open-source-notion-confluence-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "Docmost 是 GitHub 破 2.2 萬星的開源即時協作 Wiki，定位自架版 Notion＋Confluence，內建多人游標編輯、Draw.io／Excalidraw／Mermaid 圖表畫布與部門權限，3 個 Docker 容器 5 分鐘即可上線。"
tags:
  - "clippings"
status: "inbox"
---
很多中小企業的 IT 人員或新創技術主管，都曾經動過「把 Notion 或 Confluence 換成開源自架 Wiki」的念頭，但實際翻開幾個老牌開源專案的安裝文件，還沒開始寫第一篇公司手冊就先被勸退——有的強制要求先自架 OIDC 單一登入伺服器，有的得額外配置物件儲存與十幾個環境變數，光除錯就耗掉整個週末。

這正是 **Docmost（`docmost/docmost`）** 能在短短時間內於 GitHub 飆破 2.2 萬顆星的關鍵原因。它把「自架版 Notion＋Confluence」這件事做到了極致平衡：部署只需要主程式、PostgreSQL 與 Redis 三個容器，開箱內建傳統 Email 密碼登入免折騰 OIDC，同時卻給足了現代團隊最重視的 **多人即時游標協作、內建 Draw.io／Excalidraw／Mermaid 視覺化圖表畫布、Spaces 部門權限控管與歷史版本回溯** 。

如果你的團隊正在尋找一套「今天下午部署完、明天全公司就能無痛開始寫文件與畫架構圖」的開源知識庫，這篇完整攻略將帶你一次搞懂 Docmost 的核心優勢、與 Outline／Notion／Confluence 的選型對比、5 分鐘 Docker Compose 部署教學，以及如何結合 AI 工具將圖文知識轉化為可檢索的團隊資產。

![Docmost 破 2.2 萬星開源即時協作 Wiki 教學：多人游標同步編輯、內建圖表畫布與企業權限控管自架全攻略](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-23.png)

Docmost 官方視覺與技術參考（來源：https://github.com/docmost/docmost）

![](https://www.youtube.com/watch?v=BmABkbH4osA)

官方影片與實作參考。

## Docmost 的五大核心優勢：為什麼被譽為最親民的開源 Notion＋Confluence？

Docmost 採用現代化的 TypeScript 全端架構（後端 NestJS、前端 React 與 Mantine UI，底層協作引擎基於成熟的 Yjs CRDT 技術），專注把「團隊寫作、繪圖、權限管理與搜尋」四件事做到直覺流暢，不堆砌花俏但拖慢速度的功能。

1. **零延遲多人即時協作編輯** ：如同 Google Docs 與 Notion，多位成員同時打開同一份會議紀錄或系統架構文件時，可以直接看到彼此的彩色游標與即時輸入內容，徹底告別傳統 Wiki「A 存檔覆蓋掉 B 修改內容」的悲劇。
2. **原生內建三大專業圖表引擎（Draw.io、Excalidraw、Mermaid）** ：這是最讓工程師與產品經理拍手叫好的殺手級功能。過去寫技術規格或營運流程圖，往往要在外部網站畫完再截圖貼上，每次改一個節點就得重新匯出；在 Docmost 裡，只要輸入斜線指令 `/drawio`、`/excalidraw` 或 `/mermaid`，就能直接在文件區塊內繪製系統架構圖、手繪風格線框圖或程式碼驅動的循序圖，修改後即時保存於文件中。
3. **Spaces 空間與 User Groups 群組權限控管** ：企業導入知識庫最怕權限一團亂。Docmost 提供類似 Confluence 的 **Spaces（空間）** 概念，你可以幫「研發部」、「業務行銷」、「人資行政」與「全公司公告」各自建立獨立空間，並將成員編入不同群組（User Groups），精準指派「完全管理、可編輯、僅唯讀」權限，確保機密文件不外流。
4. **極致精簡的單機自架架構** ：不需要強制綁定外部 OAuth 或 S3 服務，開箱即可用內建帳號系統搭配本地磁碟儲存附件，只需 3 個輕量容器、最低 1GB–2GB RAM 的雲端主機就能流暢運行，維護成本遠低於動輒十個微服務的大型套件。
5. **完整頁面歷史紀錄、評論審閱與 Markdown 匯入匯出** ：每份文件都自動保存詳細的版本歷史與修改者紀錄，支援針對特定段落加上行內留言（Inline Comments）討論規格細節，並能批次匯出標準 Markdown 或 HTML，保證你的公司資料永遠不會被單一平台綁架。

## Docmost vs Outline vs Notion vs Confluence：四強深度選型對照

很多讀者在決定自架開源 Wiki 時，最常在 **Docmost** 與 **Outline** 之間猶豫，或是拿它們與既有的 **Notion／Confluence** 比較。下面這張對照表直接把團隊最在意的部署門檻、繪圖能力與年費差異攤開來看：

| 比較項目 | Docmost（開源社群版） | Outline（開源社群版） | Notion（Plus／Business） | Confluence（Standard） |
| --- | --- | --- | --- | --- |
| **部署與維運難度** | **極低** （3 容器、開箱內建帳密登入） | 中等（強制需配置 OIDC／Google／Slack 登入） | 零部署（純雲端 SaaS） | 零部署（純雲端 SaaS） |
| **內建原生繪圖畫布** | **最強** （Draw.io＋Excalidraw＋Mermaid） | 僅支援 Mermaid 語法與外部連結嵌入 | 支援 Mermaid，流程圖需靠第三方外掛 | 需另付費購買 Draw.io／Gliffy 企業外掛 |
| **多人即時游標協作** | 完整支援（Yjs CRDT 引擎） | 完整支援 | 完整支援 | 完整支援 |
| **權限管理架構** | Spaces 空間＋User Groups 群組 | Collections 集合＋群組權限 | Teamspaces＋頁面權限 | Spaces＋極細粒度企業權限 |
| **30 人團隊年費估算** | 僅主機費，約新台幣 4,000–8,000 元／年 | 僅主機費，約新台幣 6,000–10,000 元／年 | 約新台幣 11.7 萬至 17.5 萬元／年 | 約新台幣 6 萬至 11.3 萬元／年 |
| **適用團隊定位** | 想快速自架、常畫流程圖與規格書的中小企業與研發團隊 | 已有企業 SSO、重度依賴 Slack 與自動化 API 同步 RAG 的團隊 | 需要複雜關聯式資料庫與專案看板的個人／跨部門團隊 | 大型合規企業且重度綁定 Jira 生態系 |

值得注意的是，Confluence 如果要加上好用的 Draw.io 圖表外掛，往往還得額外再付一筆按人頭計算的 Marketplace 擴充套件月費；而 Docmost 直接把 Draw.io 與 Excalidraw 免費做進開源核心裡，光是這一點就幫許多系統整合商與軟體團隊省下大筆隱形成本。

## 5 分鐘 Docker Compose 自架 Docmost 實戰教學

Docmost 的官方映像檔設計得非常乾淨，不論你使用的是 Ubuntu VPS、公司內部主機還是 Synology／QNAP NAS，只要系統有安裝 Docker 與 Docker Compose，照著以下步驟五分鐘內就能看到登入畫面。

### 步驟一：建立目錄並產生安全金鑰

先建立工作目錄，並使用 `openssl` 產生一把長度 32 bytes 以上的隨機加密金鑰（供 `APP_SECRET` 使用，負責加密 Session 與系統權杖）：

```bash
mkdir -p ~/docmost && cd ~/docmost
openssl rand -hex 32
```

### 步驟二：撰寫 docker-compose.yml

將以下內容存為 `docker-compose.yml`，記得將 `APP_URL`、`APP_SECRET` 與 `POSTGRES_PASSWORD` 替換成你的實際數值：

```yaml
services:
  docmost:
    image: docmost/docmost:latest
    depends_on:
      - db
      - redis
    environment:
      APP_URL: "https://docs.example.com"
      APP_SECRET: "replace_with_your_64_char_hex_from_openssl_rand"
      DATABASE_URL: "postgresql://docmost:StrongDbPassword123!@db:5432/docmost?schema=public"
      REDIS_URL: "redis://redis:6379"
      # 選填：設定 SMTP 寄信，方便發送成員邀請與留言通知
      MAIL_DRIVER: "smtp"
      SMTP_HOST: "smtp.gmail.com"
      SMTP_PORT: "587"
      SMTP_USERNAME: "wiki-notify@example.com"
      SMTP_PASSWORD: "your-app-password"
      MAIL_FROM_ADDRESS: "wiki-notify@example.com"
      MAIL_FROM_NAME: "公司知識庫 Docmost"
    ports:
      - "3000:3000"
    restart: unless-stopped
    volumes:
      - docmost_data:/app/data/storage

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: docmost
      POSTGRES_USER: docmost
      POSTGRES_PASSWORD: "StrongDbPassword123!"
    restart: unless-stopped
    volumes:
      - db_data:/var/lib/postgresql/data

  redis:
    image: redis:7.2-alpine
    restart: unless-stopped
    volumes:
      - redis_data:/data

volumes:
  docmost_data:
  db_data:
  redis_data:
```

### 步驟三：啟動容器與建立初始工作區

執行以下指令在背景啟動三個容器並確認健康狀態：

```bash
docker compose up -d
docker compose ps
```

等約 15–30 秒初始化完成後，打開瀏覽器連線至 `http://<你的伺服器IP>:3000`（正式環境建議在前端透過 Caddy、Nginx 或 Cloudflare Tunnel 掛上 HTTPS 並對應至 `https://docs.example.com`）。首次進入會直接引導你建立「工作區名稱」與「最高管理員帳號密碼」，整個過程完全不需要碰複雜的身份驗證設定。

若你打算將檔案儲存改放到 Cloudflare R2、AWS S3 或自架的 MinIO，也只需要在 `environment` 中補上 `STORAGE_DRIVER=s3` 與對應的金鑰與 Bucket 名稱即可無縫切換。

## Docmost 結合 AI 工作流實戰：Mermaid 圖表自動生成與知識庫匯出串接 RAG

雖然 Docmost 社群版主打極致純粹的文件協作、沒有強塞昂貴的內建 AI 訂閱方案，但它的開放格式反而讓它與現代 AI 工作流非常合拍，特別是以下兩種實戰玩法：

### 1\. 用 LLM 秒畫系統架構圖，直接貼入 Docmost Mermaid 區塊

過去工程師寫技術文件最痛恨的環節就是「畫架構圖與循序圖」。現在只要把程式碼或 API 流程貼給 Claude、Gemini 或本地 Ollama 模型，下達指令請它輸出標準 **Mermaid 語法** （例如 `sequenceDiagram`、`flowchart TD` 或 `erDiagram`），接著在 Docmost 頁面輸入 `/mermaid` 並貼上這段文字，系統就會立刻渲染出可縮放、可隨時修改文字更新的高解析度架構圖。這不僅讓文件產出速度提升三倍，圖表內容本身還是純文字，日後團隊成員與 AI 都能直接搜尋圖內的節點名稱。

### 2\. 定期匯出 Markdown 與資料庫同步至企業 AI 問答系統

如果你想讓團隊在 Open WebUI、Dify、FastGPT 或 MaxKB 裡直接針對 Docmost 內部的技術文件與 SOP 提問，可以透過以下兩種低成本方式串接：

- **Space 批次 Markdown 匯出** ：Docmost 支援針對單一 Space 一鍵匯出成結構完整的 Markdown（含圖片附件）壓縮包，直接上傳至 Dify 或 FastGPT 的知識庫即可完成切塊索引。
- **PostgreSQL 唯讀檢視表定期同步** ：對於追求全自動化的團隊，可以建立一個受限的唯讀資料庫帳號，撰寫排程腳本（Python／Node.js）每小時讀取 `pages` 資料表中特定公開 `space_id` 且近期更新的頁面內容，將內容轉為純文字後寫入向量資料庫。

以下提供一個實用的團隊導入與權限規劃範本，幫助你在上線第一天就把知識庫結構定型：

| Space 空間名稱 | 建議存取群組與權限 | 適合存放的文件類型 | 是否建議同步至全公司 AI RAG |
| --- | --- | --- | --- |
| **全公司公告與行政手冊** | 人資行政（可編輯）、全體員工（唯讀） | 請假制度、報帳流程、新人報到指南、福利說明 | 是，最適合做為內部自助問答核心 |
| **產品規格與設計（PRD）** | 產品與設計組（可編輯）、研發組（可留言） | 需求規格書、Excalidraw 線框圖、版本發佈紀錄 | 視專案保密等級決定 |
| **工程架構與維運手冊** | 研發與維運組（完全管理）、其他部門（無權限） | Draw.io 系統架構圖、API 文件、故障排查 SOP | 建議同步至研發部專屬私有 AI 知識庫 |
| **客戶成功與常見問答** | 客服與業務組（可編輯）、產品組（唯讀） | 產品操作教學、客戶常見問題回覆範本 | 是，可作為客服輔助草擬回覆的依據 |

## 上線前必看的維運、備份與升級注意事項

要讓 Docmost 穩定承載公司數年的知識資產，有四個維運細節一定要先設定好，這些步驟花不到二十分鐘，卻能在未來升級或硬體故障時救你一命：

1. **反向代理務必開啟 WebSocket 支援** ：Docmost 的多人即時協作仰賴 WebSocket 連線。如果你使用 Nginx，記得在 `location /` 區塊加上 `proxy_set_header Upgrade $http_upgrade;` 與 `proxy_set_header Connection "upgrade";`；若使用 Caddy 則預設自動支援，最省心。如果忽略這個設定，團隊成員打開同一篇文件時只會看到靜態文字，無法即時同步游標與內容。
2. **同時備份資料庫與上傳附件目錄** ：千萬不要只備份 PostgreSQL！所有貼在文件裡的高解析度截圖、PDF 附件與 Draw.io 圖檔都存在 `docmost_data` 這個 Volume 裡。建議每天凌晨透過 Cron 腳本同時執行 `pg_dump` 與 `tar` 打包 `/app/data/storage`，並用 `rclone` 加密同步至異地雲端空間或第二台 NAS，定期演練還原流程以確保備份檔完整可用。
3. **版本升級前先做快照** ：Docmost 目前仍處於高速迭代期，升級前建議先查閱 GitHub Releases 確認有無 Breaking Changes，並將 `image` 固定在特定版本號（例如 `docmost/docmost:0.x.x`），確認備份無誤後再執行 `docker compose pull && docker compose up -d`。
4. **規劃清楚的新人引導與文件模板** ：工具上線後最怕變成空城，建議由主管先在每個 Space 置頂三份範本文件——「會議紀錄範本」、「專案規格書（含 Mermaid 流程圖範例）」與「故障檢討報告（Postmortem）」，讓同仁每次新增頁面時直接複製套用，既能統一團隊文件品質，也能讓全公司在兩週內養成把知識留在 Docmost 的習慣。

## 延伸閱讀

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [OpenHands 是什麼？GitHub 破 4 萬星開源自主 AI 軟體工程師懶人包與教學](https://postx.ghost.io/openhands-opendevin-autonomous-ai-software-engineer-guide/?ref=aiposthub.com)

## 常見問題（FAQ）

### Q1：Docmost 開源版有哪些功能是免費的，哪些需要付費企業版？

Docmost 的開源社群版（AGPL-3.0）已經完整包含所有核心團隊功能：不限人數與頁面數量、多人即時協作編輯、Draw.io／Excalidraw／Mermaid 圖表區塊、Spaces 空間與群組權限、頁面歷史紀錄、行內留言、Markdown／Confluence 匯入與全文搜尋。付費的 Enterprise 版本則主要針對大型企業所需的 SAML 2.0／OIDC／LDAP 企業級 SSO、稽核日誌（Audit Logs）與專屬技術支援。

### Q2：Docmost 可以在 Synology 或 QNAP NAS 上面用 Docker 自架嗎？

完全可以。只要你的 NAS 支援 Container Manager（Docker）且擁有至少 2GB 可用記憶體，直接將文中的 `docker-compose.yml` 貼入專案部署即可在公司區域網路內運作，搭配反向代理或 Tailscale VPN 就能讓外出辦公的同事安全存取。

### Q3：Docmost 對繁體中文的介面與搜尋支援度如何？

Docmost 介面已支援繁體中文等多國語系切換，編輯器對中文輸入法與長篇排版非常順手。在搜尋方面，底層採用 PostgreSQL 全文檢索，日常搜尋中文標題與關鍵字都能正確命中；同時也支援把頁面的 Markdown 匯出或同步至外部向量檢索工具，進一步強化中文語意搜尋能力。

### Q4：從 Notion 或 Confluence 搬家到 Docmost 會不會很麻煩？

Docmost 內建了直接匯入功能，支援匯入標準 Markdown 檔案（`.md` 或 `.zip` 壓縮包）以及 Confluence 的匯出檔。建議先將 Notion 或 Confluence 中最常使用的活躍 Space 分批匯出成 Markdown，匯入 Docmost 後再順手整理一次 Spaces 權限結構，通常半天到一天內就能完成中小團隊的無痛遷移。

### Q5：如果多人同時在 Docmost 編輯同一份 Draw.io 流程圖，會互相覆蓋嗎？

文字內容本身是透過 Yjs 實現毫秒級多人同步，不會互相覆蓋；至於嵌入式 Draw.io 或 Excalidraw 圖表區塊，開啟圖表編輯器並儲存時會更新該區塊狀態，實務上建議同一張架構圖由一位負責人編輯儲存後，再由其他人檢視或留言討論，避免同時修改同一張畫布造成版本衝突。