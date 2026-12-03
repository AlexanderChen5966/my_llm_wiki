---
title: "MaxKB 破 1.8 萬星開箱即用開源 AI 知識庫教學：5 分鐘 Docker 上線、支援 Ollama 離線模型與一鍵嵌入企業官網"
source: "https://www.aiposthub.com/maxkb-18k-open-source-ready-rag-knowledge-base-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "MaxKB 是 GitHub 破 1.8 萬星的開箱即用開源 AI 知識庫，單條 Docker 指令 5 分鐘上線，支援自動爬取官網、Ollama 離線模型與一行 script 嵌入企業網站。"
tags:
  - "clippings"
status: "inbox"
---
想幫公司官網或內部 IT 部門上線一個 24 小時全天候運作的 AI 知識庫客服，一定要養一組專職 AI 工程師、維護十幾個微服務容器，再花三週寫 LangChain 程式碼嗎？對多數人手吃緊的台灣中小企業、系統整合商或內部 MIS 團隊來說，真正的痛點從來不是「缺少進階花俏功能」，而是 **「今天下午就得生出一個穩定、離線安全、老闆看得到的可用系統」** 。

由知名開源伺服器面板 1Panel 背後團隊（飛致雲）打造的 **MaxKB** （`1Panel-dev/MaxKB`，Max Knowledge Base），憑藉「極致開箱即用、零技術門檻」的產品哲學，在 GitHub 上迅速累積突破 1.8 萬顆星。它把資料庫、向量檢索引擎（PostgreSQL＋pgvector）、內建本地 Embedding 模型與網頁後台全部封裝進 **單一個 Docker 容器** ，只要複製貼上一條指令，5 分鐘內就能完成部署，自動爬取公司官網內容、接上地端 Ollama 模型，再用一行 `<script>` 程式碼把 AI 客服小視窗掛上企業官網。

這篇文章將帶你快速掌握 MaxKB 的極簡部署步驟、地端離線硬體門檻評估、官網一鍵嵌入實戰，以及它與 FastGPT、Dify 之間的清晰定位差異，幫你判斷哪一套最省你的維運時間。

![MaxKB 破 1.8 萬星開箱即用開源 AI 知識庫教學：5 分鐘 Docker 上線、支援 Ollama 離線模型與一鍵嵌入企業官網](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-20.png)

MaxKB 官方視覺與技術參考（來源：https://github.com/1Panel-dev/MaxKB）

![](https://www.youtube.com/watch?v=LmXaPUky_u4)

官方影片與實作參考。

## MaxKB 為什麼能靠「開箱即用」在開源 RAG 戰場殺出重圍？

許多開源 AI 平台功能強大，但光看 `docker-compose.yml` 裡滿滿的 Redis、MongoDB、Weaviate、Nginx、Worker 與環境變數設定，就足以勸退一大半非專職 AI 開發者的企業 IT。MaxKB 反其道而行，把所有工程複雜度藏在幕後，主打四項讓維運人員拍案叫絕的體驗：

1. **單條指令、單一容器完整啟動** ：MaxKB 預設把 Web 介面、後端引擎、PostgreSQL 搭配 pgvector 向量資料庫打包成標準 All-in-One 映像檔。不需要手動設定跨容器網路、不用額外裝獨立向量資料庫，資料集中掛載在單一主機目錄，備份與搬遷就像複製一個資料夾一樣簡單。
2. **內建本地向量模型，剛裝好就能建知識庫** ：新手架設其他 RAG 平台時，常卡在「上傳檔案前還得先去申請 OpenAI Embedding API Key 或另外架設向量模型服務」。MaxKB 映像檔裡直接內建開源中文友善的本地 Embedding 模型，連上後台就能立刻上傳 PDF、Word（`.docx`）、Markdown、TXT 甚至純文字 ZIP 壓縮包，零 API 費用立刻建立向量索引。
3. **內建網頁爬蟲，自動同步公司官網與說明文件** ：只要輸入公司的官網首頁、產品說明中心（Help Center）或線上文件網址，MaxKB 會自動爬取網頁階層、清洗掉頁首頁尾雜訊並自動分段入庫，非常適合軟體 SaaS、電商與製造業把既有官網直接轉化成 AI 客服大腦。
4. **一行程式碼嵌入任何網站（零侵入整合）** ：設定好知識庫與對話介面後，MaxKB 會自動生成一段標準的 `<script>` 嵌入式程式碼。不論你的企業官網是用 WordPress、Shopify、Wix、Webflow 還是自研的 React／Vue 系統，只要把這行程式碼貼進網頁 `</body>` 前，右下角立刻出現可自訂品牌 Logo 與配色、免登入即可提問的懸浮 AI 客服視窗。

## 5 分鐘實戰：單條 Docker 指令上線 MaxKB 知識庫

部署 MaxKB 幾乎沒有前置門檻，只要準備一台安裝好 Docker 的 Linux 伺服器、Mac（Apple Silicon）或 Windows 電腦（建議至少 2 Core CPU、4GB 以上記憶體；若要同機跑 Ollama 本地模型則依下節硬體表配置）。

開啟終端機，直接執行以下單條 Docker 指令：

```bash
docker run -d \
  --name=maxkb \
  --restart=always \
  -p 8080:8080 \
  -v ~/.maxkb:/var/lib/postgresql/data \
  -v ~/.python-packages:/opt/maxkb/app/sandbox/python-packages \
  cr2.fit2cloud.com/1panel/maxkb:latest
```

指令各參數說明如下： - `-p 8080:8080`：將容器內的 Web 管理與客服介面對應到主機的 `8080` 連接埠（若 8080 已被佔用，可改為 `-p 8888:8080`）。 - `-v ~/.maxkb:/var/lib/postgresql/data`：將知識庫文件、向量索引與對話紀錄持久化保存在本機資料夾，未來升級映像檔資料絕不遺失。

等待約 30 到 60 秒讓內建資料庫初始化完成後，打開瀏覽器輸入 `http://<你的伺服器IP>:8080`，即可看到登入畫面： - **預設帳號** ：`admin` - **預設密碼** ：`MaxKB@123..`

首次登入系統會強制要求修改管理員密碼，保護內網與公網安全。

## 零 API 帳單、資料不落地：串接本地 Ollama 與硬體門檻配置表

台灣許多傳產製造業、法律事務所、醫院與金融機構最在意「內部規章與客戶資料絕對不能傳送到外部雲端」。MaxKB 原生將 **Ollama** 列為一等公民模型供應商，串接步驟只要兩分鐘：

1. 在同台主機或內網的 GPU 工作站啟動 Ollama（確保監聽 `0.0.0.0:11434` 以允許容器存取）： `bash    OLLAMA_HOST=0.0.0.0 ollama serve    ollama pull qwen2.5:7b    # 8GB VRAM 顯卡或 16GB RAM Mac 即可流暢推論`
2. 進入 MaxKB 後台的「系統設定 → 模型設定 → 新增模型」，供應商選擇 **Ollama** 。
3. API 域名填入 `http://host.docker.internal:11434`（Linux 環境填寫主機內網 IP，如 `http://192.168.1.50:11434`），API Key 隨意填寫（例如 `ollama`），模型名稱選擇剛下載的 `qwen2.5:7b`，點擊儲存即完成綁定。

為了避免企業採購硬體時買太小跑不動、或買太大浪費預算，以下整理 **MaxKB＋Ollama 離線部署硬體建議表** ：

| 企業使用規模 | 建議部署硬體規格 | 推薦本地 Ollama 模型 | 同時在線人數與實測體驗 |
| --- | --- | --- | --- |
| **個人測試／小型團隊（10 人內）** | 既有辦公電腦（16GB RAM）或 Apple Silicon Mac（16GB 統一記憶體） | `qwen2.5:7b` 或 `llama3.1:8b`（Q4 量化） | 1–3 人同時提問流暢，首字延遲約 1–2 秒，適合內部 SOP 查詢 |
| **中小企業部門／官網客服（50 人內）** | 單張消費級顯卡 RTX 4060 Ti 16GB／RTX 4090 24GB，搭配 32GB 系統記憶體 | `qwen2.5:14b` 或 `gemma2:27b`（24GB VRAM） | 5–10 人併發順暢，繁體中文理解與邏輯整理大幅提升 |
| **中大型企業全公司私有雲（100+ 人）** | 伺服器級 GPU（如 L40S 48GB 或雙卡環境）搭配 vLLM 推論引擎 | `qwen2.5:32b` 或 `72b`（AWQ／FP8 量化） | 支援高併發 Continuous Batching，可穩定承載全公司知識庫與多部門客服 |

如果公司暫時沒有獨立 GPU，MaxKB 也同樣支援無縫串接 OpenAI、Anthropic Claude、Google Gemini、Azure OpenAI 與 DeepSeek 等雲端 API，先用極低成本驗證業務成效，待使用量成長後再無痛切換至地端 GPU 伺服器。

## 實戰教學：自動爬取官網、微調檢索命中並一行程式碼嵌入網站

架設完成並綁定模型後，照著以下三個動作，就能在 10 分鐘內完成一個可上線的企業官網 AI 客服：

### 步驟一：建立知識庫（混合「檔案上傳」與「官網爬取」）

進入「知識庫 → 建立知識庫」，選擇「Web 站點」類型，填入公司官網的文件中心或常見問題（FAQ）網址（例如 `https://docs.yourcompany.com.tw`），並透過 CSS 選擇器（如 `main` 或 `article`）指定只抓取正文區塊，避開導覽列與頁尾版權文字。系統會自動完成抓頁、分段與向量化；你也可以隨時在同一座知識庫裡補傳最新版的內部 PDF 價目表或 Word 產品手冊。

### 步驟二：建立應用並設定「檢索命中測試」與防幻覺護欄

進入「應用 → 建立應用」（可選擇「簡易配置」快速上線，或選擇「進階編排」使用視覺化工作流），關聯剛剛建好的知識庫，並進行兩項關鍵防護設定： - **檢索模式改為「混合檢索」** ：同時結合向量語意與全文關鍵字，確保客戶輸入精確產品型號（如 `TX-900Pro`）時不會漏抓。 - **開啟「無引用知識庫時指定回覆」** ：當檢索相似度低於設定門檻（例如 `0.60`）時，強制直接回覆「抱歉，目前的產品知識庫查無相關資訊，請撥打客服專線 02-xxxx-xxxx 或留下您的聯絡方式由專人為您服務」，從根本杜絕 AI 亂報價或編造條款。

### 步驟三：一行 \<script> 程式碼嵌入公司官網

確認測試對話滿意後，點擊該應用的「概覽 → 嵌入第三方」，複製系統自動產生的懸浮視窗程式碼：

```html
<script
  async
  defer
  src="https://ai.yourcompany.com.tw/api/application/embed?protocol=https&host=ai.yourcompany.com.tw&token=你的專屬應用Token">
</script>
```

將這段標籤貼進公司官網模板中，訪客一進入網站就能看到右下角的 AI 客服按鈕。對內網應用而言，你也可以直接分享 MaxKB 產生的獨立公開對話連結，貼在公司內部入口網站或 Slack／Teams 頻道置頂，員工免註冊帳號就能立即查詢請假規範、報帳流程與 IT 故障排除指南。

## 企業正式上線必做：HTTPS 反向代理、備份排程與版本升級維運

用單條 Docker 指令把 MaxKB 跑起來只需要五分鐘，但如果要正式對外開放給公司官網訪客使用、或成為全公司員工每天依賴的內部知識庫，IT 維運人員建議在上線前補齊三項基本功：

1. **加上 Nginx／Caddy 反向代理與 HTTPS 憑證** ：瀏覽器安全政策規定，若公司官網已經啟用 `https://`，透過 `<script>` 嵌入的 MaxKB 客服端點也必須走 `https://`，否則會被瀏覽器直接阻擋（Mixed Content Error）。建議在 MaxKB 容器前方架設 Caddy 或 Nginx 反向代理，申請免費 Let's Encrypt 憑證，並特別開啟 `proxy_buffering off` 與 SSE 串流支援，確保 AI 打字機逐字輸出的流暢體驗不會卡頓。
2. **建立每日資料目錄快照備份** ：因為 MaxKB 把所有設定、文件分段與 PostgreSQL 向量資料全部掛載在宿主機的 `~/.maxkb` 目錄，最穩妥的做法是透過系統 `crontab` 每天凌晨執行 `pg_dump` 匯出邏輯備份，並同步異地備份至公司 NAS 或物件儲存（S3／R2），避免硬碟異常導致辛苦整理的企業知識庫心血付諸東流。
3. **無痛滾動升級新版本** ：當官方發佈新功能或安全修補時，升級流程同樣只需三行指令：先拉取最新映像檔 `docker pull cr2.fit2cloud.com/1panel/maxkb:latest`，停止並移除舊容器 `docker rm -f maxkb`，再用原本掛載相同 `-v ~/.maxkb:/var/lib/postgresql/data` 參數的 `docker run` 指令重新啟動，系統會自動完成資料庫結構遷移，所有既有知識庫與官網嵌入 Token 皆無須重新設定。

## MaxKB vs FastGPT vs Dify：三套主流開源知識庫怎麼選不踩雷？

雖然這三套開源專案都能打造企業 AI 知識庫，但設計出發點與團隊門檻截然不同。透過下表可以一眼看出 MaxKB 的最佳切入點：

| 評估指標 | MaxKB | FastGPT | Dify |
| --- | --- | --- | --- |
| **上手與部署速度** | **最快（單條 Docker 指令 5 分鐘上線）** | 中等（需多容器搭配 MongoDB＋PG） | 較慢（多微服務容器，初期設定項目多） |
| **內建開箱即用程度** | **極高** （內建本地 Embedding、網頁爬蟲、一鍵官網嵌入碼） | 高（內建 QA 拆分與人工標註閉環） | 中高（需自行串接模型與組裝工作流節點） |
| **硬體記憶體吃重程度** | **最省資源** （4GB RAM 即可穩定啟動） | 中等（建議 8GB RAM 以上） | 較高（建議 8–16GB RAM 以上） |
| **複雜多代理／插件生態** | 基礎夠用（主打知識庫問答與輕量編排） | 強（專精中文 RAG 與多路重排調優） | **最強** （適合複雜 Agent 與跨系統自動化） |
| **一句話推薦對象** | **追求快速上線、人力精簡的企業 IT、官網客服與離線內網知識庫** | 重視長期人工修正問答與複雜中文文件精準度的客服團隊 | 擁有專職研發團隊、想建置多樣化 AI 應用的組織 |

如果你只需要一個 **穩定、好維運、能快速掛上官網或放進公司內網的離線 AI 知識庫** ，與其花兩天時間除錯複雜的微服務架構，直接用 MaxKB 往往能在半小時內交付讓主管滿意的成果。

## 延伸閱讀

想進一步掌握自架伺服器管理與企業 AI 基礎設施建置，推薦搭配閱讀以下指南：

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [蹭黃仁勳熱潮先充實自己！2026 輝達官方免費 AI 課程、DLI 實作實驗室與認證考試完整懶人包](https://postx.ghost.io/nvidia-free-ai-courses-dli-certifications-2026/?ref=aiposthub.com)

## 常見問題（FAQ）

### Q1：MaxKB 的預設介面與 AI 回覆支援繁體中文嗎？

支援。MaxKB 後台介面支援切換繁體中文，且在建立應用時只要於系統提示詞（System Prompt）明確指示「請一律使用台灣繁體中文與台灣在地用語回答」，搭配繁體中文表現良好的模型（如本地 `qwen2.5` 系列或雲端 Gemini、Claude、GPT 系列），無論對內或對台灣客戶都能產出自然流暢的繁體中文回覆。

### Q2：把 MaxKB 嵌入公司公開官網時，要怎麼避免被惡意爬蟲刷爆 API 額度？

MaxKB 在「嵌入第三方」與存取限制設定中，提供「白名單網域限制（限制只有公司官網網域可以載入嵌入碼）」以及「單一訪客每日提問次數上限」兩道防護。如果公司使用雲端付費 API，務必開啟這兩項限制，並在前端搭配 Cloudflare 或 Nginx 的連線頻率限制（Rate Limiting），就能有效防範惡意盜刷。

### Q3：公司官網內容有更新時，MaxKB 爬取進來的知識庫會跟著更新嗎？

會的。在 MaxKB 的 Web 站點知識庫裡，管理員可以手動點擊「同步」一鍵重新抓取更新後的網頁內容，並自動替換有異動的段落向量，不需要把整座知識庫刪掉重做，維護官網改版與最新促銷活動非常省事。

### Q4：單容器架構適合多大容量的企業文件？檔案多了會變慢嗎？

底層採用 PostgreSQL 搭配 pgvector 向量索引，對於幾千份到數萬份企業文件（數十萬至百萬級分段）都能維持毫秒到亞秒級的檢索速度，完全足以應付絕大多數中小企業與部門級應用。若未來擴張至全集團超大規模文件庫或高可用叢集需求，MaxKB 也支援將外部獨立的 PostgreSQL 資料庫分離出來做讀寫擴充。

### Q5：MaxKB 社群開源版與專業商業版的主要差別在哪裡？

社群開源版採用 GPL v3 授權，已包含完整知識庫建立、網頁爬蟲、Ollama 與主流雲端模型串接、視覺化進階編排、API 與一行程式碼嵌入官網等所有核心功能，且無知識庫數量或對話次數限制。專業版主要增加企業級多租戶管理、細粒度權限控管、自訂後台去品牌化（White-label）、以及 SSO／LDAP／OAuth2 企業單一登入整合。