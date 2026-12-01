---
title: "Obsidian 搭配 Ollama＋Copilot 免費外掛完整教學：零月費把個人筆記庫升級成 100% 不上雲的 AI 第二大腦"
source: "https://www.aiposthub.com/obsidian-ollama-copilot-local-second-brain-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "完整教學教你用 Obsidian 搭配 Ollama 與免費開源外掛 Obsidian Copilot，自建零月費、100% 離線的本地 AI 第二大腦，涵蓋 Embedding 選型、VRAM 容量對照、Vault QA 實戰與繁體中文避坑清單。"
tags:
  - "clippings"
status: "inbox"
---
你電腦裡那個累積了三年的 Obsidian 筆記庫（Vault），裡面裝滿會議紀要、報價草稿、專案踩坑紀錄與讀書摘要，但每次真正要找一段半年前寫過的技術決策，還是得靠關鍵字慢慢翻資料夾嗎？很多人想到解法是訂閱 Notion AI 或把檔案丟進雲端聊天機器人，然而一個月台幣 300 到 650 元的月費事小，真正讓人猶豫的是隱私——客戶名單、薪資談判筆記、公司內部架構圖，根本不可能放心地上傳到第三方雲端伺服器。

這篇文章帶你用零月費、100% 不上雲的方式解決這個痛點：透過 **Obsidian** 搭配開源外掛 **Obsidian Copilot** （`logancyang/obsidian-copilot`）與本地推理引擎 **Ollama** ，在本機就能完成全庫語意檢索（Vault QA）、雙向連結溯源與長文草稿改寫。不論你用的是台灣常見的 16GB 記憶體 MacBook，或是裝了 12GB／16GB 顯卡的 Windows 桌機，都能照著底下的指令與參數表，在 20 分鐘內把靜態 Markdown 筆記庫升級成真正會思考的 AI 第二大腦。

![Obsidian 搭配 Ollama＋Copilot 免費外掛完整教學：零月費把個人筆記庫升級成 100% 不上雲的 AI 第二大腦](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-cover-26.jpg)

Obsidian Copilot 官方視覺與技術參考（來源：https://github.com/logancyang/obsidian-copilot）

![](https://www.youtube.com/watch?v=tC9wegnRyZk)

官方影片與實作參考。

## 為什麼選 Obsidian＋Ollama＋Copilot？跟 Notion AI、雲端知識庫差在哪？

在動手裝軟體之前，先釐清這套組合的核心定位。市面上能做個人知識庫問答的方案不少，包含 Notion AI、NotebookLM 以及各種付費桌面套殼軟體，但只要牽涉到「長期累積」與「敏感資料」，架構差異就會立刻浮現。Obsidian 的本質是本機純文字 `.md` 檔案，搭配 Ollama 在本機 `localhost:11434` 啟動大型語言模型與向量嵌入（Embedding）模型，再由 Obsidian Copilot 負責切片（Chunking）、建索引與檢索生成（RAG），整個資料流從頭到尾不會離開你的硬碟與記憶體。

以下直接從台灣使用者的實際花費、隱私控制與離線能力，比較四種常見個人知識庫 AI 方案：

| 比較項目 | Obsidian＋Ollama＋Copilot | Notion AI（商務／加購版） | Google NotebookLM | 自架網頁版知識庫（如 Open WebUI） |
| --- | --- | --- | --- | --- |
| 每月固定訂閱費（台幣） | 0 元（僅計本機電費） | 約 320–650 元／月 | 免費（進階版隨 Google One 約 650 元／月） | 0 元（若租 VPS 約 180–500 元／月） |
| 資料存放位置 | 100% 本機 Markdown 檔案 | Notion 雲端伺服器 | Google 雲端空間 | 本機 Docker 或自租主機 |
| 斷網離線可用性 | 完全可用（含搜尋與問答） | 無法使用 AI 功能 | 完全不可用 | 本機架設可用 |
| 雙向連結與原文跳轉 | 回答附帶 `[[筆記名稱]]` 直接點開 | 支援頁面引用 | 支援來源段落標註，但無法直接改寫原筆記 | 需另外手動同步檔案 |
| 上手與維護門檻 | 中等（需安裝 Ollama 與設定外掛） | 極低（開箱即用） | 極低（上傳檔案即可） | 中高（需管理 Docker 容器與資料庫） |
| 最適合對象 | 重視隱私的工程師、研究員、自由工作者 | 跨部門即時協作團隊 | 短期論文整理、單次專案簡報研究 | 需要多人共用內網知識庫的小型團隊 |

從實務角度來看，這套本地方案的成本優勢非常明確。以台灣住宅電價平均每度約台幣 3.5 到 4.5 元計算，就算你用的是裝有 RTX 4060 Ti 16GB 顯卡的桌機，在推論問答時整機功耗約 220W，每天高強度問答加重建索引合計運作 1 小時，一個月額外電費不到台幣 30 元；若使用 Apple Silicon MacBook Air／Pro（推論功耗約 20W–35W），一個月電費甚至不到台幣 5 元。省下一年台幣 4,000 到 7,800 元的雲端訂閱費，還換來完全受控的本地資料主權。

## 硬體門檻與模型選型：7B／14B／27B／32B 顯存與記憶體對照表

很多人卡在第一步不是不會安裝，而是「不知道自己的電腦該載哪個模型」，結果一載就爆記憶體、打字像幻燈片一樣慢。在 Obsidian Copilot 的 Vault QA 流程中，電腦會同時用到兩種模型：

1. **聊天推論模型（Chat Model）** ：負責讀懂檢索出來的筆記片段，並用流暢的繁體中文回答問題。
2. **向量嵌入模型（Embedding Model）** ：負責把你的上千篇 Markdown 筆記切成段落並轉成數學向量，讓 AI 知道「這句話跟哪篇筆記語意最接近」。

Embedding 模型非常省資源，通常只佔 0.3GB 到 1.2GB 記憶體；真正吃資源的是聊天模型與上下文快取（KV Cache）。底下整理台灣玩家最常見的 4 個參數量級（Q4\_K\_M 4-bit 量化）在 8K 上下文長度下的實際記憶體需求與建議硬體：

| 模型規模（Q4\_K\_M 量化） | 代表推薦模型（繁中表現佳） | 模型檔案大小 | 8K 上下文建議 VRAM／統一記憶體 | 適合的台灣常見硬體配置 | Vault QA 實戰體感 |
| --- | --- | --- | --- | --- | --- |
| 7B–8B 級距 | `qwen2.5:7b`、`llama3.1:8b` | 約 4.7–5.0 GB | 至少 8 GB（建議 12 GB） | RTX 3060 12GB、RTX 4060 8GB、16GB 統一記憶體 Mac | 速度極快（35–70 tokens/s），適合日常摘要與快速查找，偶爾有繁簡混雜需靠系統提示詞修正 |
| 14B 級距 | `qwen2.5:14b`、`gemma2:9b`（進階） | 約 9.0 GB | 至少 12 GB（建議 16 GB） | RTX 4060 Ti 16GB、Arc B580 12GB、24GB 統一記憶體 Mac | 繁體中文理解與跨筆記歸納能力大幅躍升，是個人知識庫甜蜜點 |
| 27B 級距 | `gemma2:27b`、`gemma3:27b` | 約 16.0–17.5 GB | 至少 24 GB（建議 32 GB） | RTX 3090 24GB、RTX 4090 24GB、32GB／36GB Mac | 長文改寫文筆自然、邏輯嚴謹，適合法律、研究報告與深度寫作 |
| 32B 級距 | `qwen2.5:32b`、`qwq:32b` | 約 19.5–20.5 GB | 至少 24 GB（建議 36 GB 以上） | RTX 3090／4090 24GB（壓縮上下文）、48GB／64GB Mac Studio | 接近雲端主力模型水準，處理複雜專案架構與跨數十篇筆記推理極穩 |

至於 **Embedding 模型** ，繁體中文筆記庫千萬不要隨便沿用純英文預設模型，否則搜尋「報稅憑證」會漏掉寫著「發票歸檔」的筆記。實測下來最推薦兩個開源選項：

- **`bge-m3`** （約 1.2GB）：支援超過 100 種語言，繁體中文與中英夾雜（例如「台積電 CoWoS 產能預估」）的語意命中率極高，強烈建議作為台灣使用者的首選。
- **`nomic-embed-text`** （約 274MB）：體積超小、索引速度極快，適合筆記以英文技術文件為主，或舊筆電硬體空間吃緊的情況。

## 步驟一：安裝 Ollama 並解決 CORS 跨域連線限制

先到 Ollama 官網下載對應系統的安裝檔（Windows、macOS 或 Linux 皆可）。安裝完成後，開啟終端機（Windows 可用 PowerShell，macOS 用「終端機」）下載你選定的聊天模型與 Embedding 模型。以下以 16GB 顯卡／24GB Mac 最穩定的甜蜜點組合為例：

```bash
# 下載繁體中文表現優異的 14B 聊天模型（若顯存僅 8GB 請改用 qwen2.5:7b）
ollama pull qwen2.5:14b

# 下載多語系（繁中極強）向量嵌入模型
ollama pull bge-m3

# 檢查本機已下載的模型清單
ollama list
```

這一步非常容易踩到第一個大坑： **Obsidian 本質上是一個 Electron 桌面應用程式，它的外掛透過瀏覽器環境發送請求給 `http://127.0.0.1:11434`，如果沒有開啟 Ollama 的 CORS（跨來源資源共享）允許清單，Obsidian Copilot 會直接報錯 `Failed to fetch` 或 `CORS error`。**

請依你的作業系統設定環境變數 `OLLAMA_ORIGINS`：

### macOS 設定方式

在終端機執行以下指令，允許 Obsidian（`app://obsidian.md`）與本機端存取 Ollama，接著 **完全結束並重啟 Ollama 選單列程式** ：

```bash
launchctl setenv OLLAMA_ORIGINS "app://obsidian.md*,http://localhost*,http://127.0.0.1*"
```

如果你想確認每次重開機後環境變數依然生效，可以在執行完上述指令並重啟 Ollama 後，透過 `curl` 測試回傳標頭是否正確回應：

```bash
curl -i -X OPTIONS http://127.0.0.1:11434/api/tags \
  -H "Origin: app://obsidian.md" \
  -H "Access-Control-Request-Method: GET"
```

只要回傳內容中出現 `Access-Control-Allow-Origin: app://obsidian.md` 與 `HTTP/1.1 204 No Content`，就代表連線通道已經完全打通。

### Windows 設定方式

在 Windows 搜尋欄輸入「編輯系統環境變數」，點擊「環境變數」，在使用者變數區新增一筆：

- 變數名稱：`OLLAMA_ORIGINS`
- 變數值：`app://obsidian.md*,http://localhost*,http://127.0.0.1*`

按下確定後，到右下角系統匣右鍵點擊 Ollama 羊駝圖示選擇「Quit Ollama」，再重新從開始選單啟動 Ollama 即可生效。若想同時限制 Ollama 不要在記憶體裡同時塞太多模型導致 OOM（記憶體不足），也可以順手加設 `OLLAMA_MAX_LOADED_MODELS=2`（一個給 Chat、一個給 Embedding）。

## 步驟二：安裝 Obsidian Copilot 並完成本地模型與 Embedding 綁定

打開 Obsidian，點左下角齒輪進入「設定（Settings）」→「第三方外掛（Community plugins）」→ 關閉安全模式 → 點「瀏覽（Browse）」，搜尋 **Copilot** （作者為 Logan Yang，下載數破百萬的那一款），點擊安裝並啟用。

啟用後，右側邊欄會出現一個對話氣泡圖示，但先別急著聊天，請回到設定頁的「Copilot」分頁，依序完成三個關鍵配置：

1. **新增本地聊天模型（Chat Models）** ： 進入 Model Settings → 點擊 Add Custom Model。 - **Model Name** ：填入與 `ollama list` 完全一致的名稱，例如 `qwen2.5:14b`。 - **Provider** ：選擇 `ollama`。 - **Base URL** ：保留預設 `http://127.0.0.1:11434`（若你將 Ollama 架在區網內另一台裝了大顯卡的桌機，則改成該台內網 IP，如 `http://192.168.1.50:11434`，記得主機端也要設 `OLLAMA_HOST=0.0.0.0`）。 - **CORS 選項** ：勾選 Enable CORS（視版本名稱可能顯示為 Enable CORS / Use Obsidian RequestUrl）。
2. **新增本地向量模型（Embedding Models）** ： 切換到 Embedding Models 區塊，新增一筆自訂模型： - **Model Name** ：`bge-m3` - **Provider** ：`ollama` - **Base URL** ：`http://127.0.0.1:11434` 存檔後，將它設為預設的 Embedding Model。
3. **鎖定繁體中文台灣用語系統提示詞（System Prompt）** ： 開源模型（尤其是 Qwen 系列）在沒有約束的情況下，偶爾會在回答中混雜簡體字或中國大陸用語（例如把「記憶體」寫成「內存」、把「專案」寫成「項目」）。在 Copilot 的 Basic Settings 中找到 System Prompt，貼上以下指令：
```
你是一位嚴謹的個人知識庫助理。請一律使用台灣慣用的繁體中文回答，禁止夾雜簡體字。回答問題時必須優先依據我提供的筆記片段內容，並在句尾標註對應的筆記標題；如果筆記中找不到確切證據，請明確說明「現有筆記未記載」，切勿自行編造數據或日期。
```

## 步驟三：建立 Vault 向量索引與實戰 Vault QA 雙向連結工作流

設定完模型後，最關鍵的一步是讓 Copilot 讀過你的整個筆記庫並建立本地向量索引。按下 `Cmd + P`（Windows 為 `Ctrl + P`）呼叫 Obsidian 命令面板，輸入並執行：

`Copilot: Refresh Vault QA Index`（或 `Force Refresh Vault QA Index`）

第一次建立索引的時間取決於你的筆記總字數與硬體速度。以一個包含 1,500 篇 Markdown 筆記（約 250 萬字）的中大型 Vault 為例，使用 RTX 4060 Ti 16GB 跑 `bge-m3` 約需 2 到 4 分鐘；使用 M2／M3 MacBook 則約需 4 到 7 分鐘。建完之後，索引檔會以本地資料庫形式存在你的 Vault 隱藏資料夾中，日後每次新增或修改筆記只會做增量更新，幾秒鐘就能完成。

建好索引後，把右側 Copilot 聊天視窗上方的模式從預設的 `Chat` 切換成 **`Vault QA`** ，你就能體驗四種極度實用的日常工作流：

- **跨年份會議決策溯源** ：直接問「去年第四季我們討論雲端費用超支時，最後決定把哪兩個服務移回地端？」，Copilot 會自動撈出散落在三個不同資料夾的會議紀錄，整理出結論並在下方列出可點擊跳轉的 `[[2025-11-12 基礎設施檢討]]` 連結。
- **單篇長文或 PDF 筆記精準提問** ：在對話框輸入 `[[某篇長筆記]]` 指定範圍，請 AI 幫你把 5,000 字的逐字稿整理成三段式主管簡報大綱，避免全庫雜訊干擾。
- **把 AI 回答一鍵存成新筆記** ：Copilot 對話框右上角提供「Save as Note」功能，當你跟 AI 腦力激盪出完整的專案架構後，一鍵就能存回 Vault 並自動帶入剛才引用的參考筆記連結，形成正循環。
- **選取段落即時潤稿與翻譯** ：在編輯器內反白任何一段文字，按右鍵選擇 Copilot 的自訂指令（Custom Prompts），例如把口語化的訪談重點直接轉成正式商業書信，全程離線完成。

## 繁體中文筆記庫 5 大常見避坑清單（血淚實測整理）

照著步驟裝完後，多數人會在「用了一週後」遇到檢索不準、速度變慢或檔案太大等狀況。以下五個坑強烈建議一開始就設定好，能幫你省下大量除錯時間：

1. **切片長度（Chunk Size）設太大或太小，導致檢索失準** ： 中文一個字攜帶的資訊量比英文單字高很多。如果把 Chunk Size 設到預設的 2,000 字元，每段涵蓋太多無關主題，向量相似度會被稀釋；設太小（如 200 字元）又會斷章取義。實測繁體中文筆記的最佳區間是 **Chunk Size 設為 600–800 字元、Chunk Overlap 設為 100–150 字元** ，同時把檢索回傳片段數（Top-K）設在 5 到 8 段，準確率與推論速度最平衡。
2. **忘記排除附件資料夾與每日流水帳雜訊** ： 如果你在 Vault 裡放了大量剪藏網頁、空白日記模板或匯出的大份量 Log 檔，建索引時會把向量庫撐爆，問問題時還一直撈到垃圾段落。務必在 Copilot 的 QA Settings → **Exclude Folders** 裡，把 `Templates/`、`Archive/`、`Clippings/` 或不需要檢索的目錄排除掉。
3. **每次切換 Embedding 模型卻忘記強制重建索引** ： 不同 Embedding 模型產出的向量維度不同（例如 `nomic-embed-text` 是 768 維，`bge-m3` 是 1,024 維）。只要你換了 Embedding 模型，舊索引就會直接報錯或查不到東西，必須手動執行 `Copilot: Force Refresh Vault QA Index` 全部重算一次。
4. **Ollama 上下文長度預設只有 2,048 或 4,096，塞不下 8 段筆記** ： 這是本地 RAG 最隱蔽的雷！Ollama 許多模型預設 `num_ctx` 只有 4,096，當 Copilot 一次塞進 8 段繁中筆記加上系統提示詞，總 token 數很容易超過 4,500，結果模型會默默把前面幾段筆記截斷，看起來就像 AI 沒讀你的資料。解決方式是到 Copilot 的模型進階設定調高 Context Length 至 `8192` 或 `16384`，或用 Modelfile 自訂一個固定 16K 上下文的專屬模型別名：
```bash
# 建立自訂 Modelfile，固定 16K 上下文給 Obsidian 專用
cat << 'EOF' > Modelfile.obsidian
FROM qwen2.5:14b
PARAMETER num_ctx 16384
PARAMETER temperature 0.2
EOF

ollama create qwen2.5-14b-obsidian -f Modelfile.obsidian
```

把溫度（`temperature`）壓低到 `0.2` 也能大幅減少知識庫問答時的「自由發揮幻覺」。 5. **用 iCloud 或 Dropbox 同步 Vault 時，把向量索引資料庫也一起同步** ： Copilot 產生的本地向量檔動輒數十到數百 MB，且每次編輯都會頻繁讀寫，若直接放進 iCloud Drive 或 OneDrive 同步，非常容易產生檔案衝突鎖死（Conflict Copy）導致索引損毀。建議將外掛索引設定或同步工具的忽略規則排除快取檔，讓每台電腦各自在本機維護索引即可。

## 延伸閱讀

- [LLaMA-Factory 微調教學與顯卡門檻懶人包：GitHub 破 4 萬星零程式碼訓練專屬大模型全攻略](https://postx.ghost.io/llamafactory-no-code-webui-fine-tuning-lora-qlora-guide/?ref=aiposthub.com)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [OpenHands 是什麼？GitHub 破 4 萬星開源自主 AI 軟體工程師懶人包與教學](https://postx.ghost.io/openhands-opendevin-autonomous-ai-software-engineer-guide/?ref=aiposthub.com)

## 常見問題（FAQ）

### Q1：我的電腦沒有獨立顯卡，只有 16GB 記憶體的輕薄筆電跑得動嗎？

可以跑，但要選對模型並做好心理預期。如果是 Apple Silicon（M1／M2／M3／M4）的 16GB 統一記憶體 Mac，跑 `qwen2.5:7b` 加上 `bge-m3` 非常流暢，每秒可輸出約 20–30 個字元，完全夠應付日常知識庫問答；如果是純 Intel／AMD 內顯的 Windows 16GB 筆電，Ollama 會退回純 CPU 運算，建議改用 `qwen2.5:3b` 或 `llama3.2:3b` 等輕量模型，速度約每秒 8–15 字元，雖然慢一點但依然可離線運作。

### Q2：Obsidian Copilot 會不會把我的筆記內容偷偷傳回開發者伺服器？

不會。Obsidian Copilot 本身是開源專案，且當你在設定中把 Chat Model 與 Embedding Model 都指定為本機 `http://127.0.0.1:11434` 的 Ollama 服務、不填入任何 OpenAI 或 Anthropic API Key 時，所有文本切片、向量計算與對話生成都在你自己的電腦上完成。不放心的話，直接拔掉網路線或關閉 Wi-Fi 測試一次 Vault QA，你會發現它依然能正常回答。

### Q3：我有超過 3,000 篇筆記，建一次向量索引會不會把硬碟塞爆？

不會。純文字 Markdown 加上向量索引佔用的空間遠比你想像中小。以 3,000 篇筆記（總計約 500 萬字、切成 10,000 個片段）來估算，使用 1,024 維度的 `bge-m3` 向量，索引檔大小大約落在 80MB 到 150MB 之間，對現代 512GB 或 1TB SSD 來說幾乎可以忽略不計。真正佔硬碟空間的是 Ollama 的模型權重檔（例如一個 14B 模型約 9GB）。

### Q4：除了 Markdown 筆記，Obsidian Copilot 也能讀懂我放進 Vault 裡的 PDF 或 Word 檔嗎？

預設的免費版 Vault QA 主要針對 `.md` 純文字筆記進行索引。如果你的知識庫裡有大量 PDF 報告或論文，最省事的做法是先搭配 Obsidian 的免費外掛（如 PDF++ 或 Markdown 轉換工具），或是用本地 OCR 工具把 PDF 內容轉成 `.md` 文字檔放進 Vault，這樣不只 Copilot 能精準檢索，你日後做雙向連結與全文關鍵字搜尋也會方便很多。

### Q5：已經用 Copilot 問答了，為什麼有時候它還是找不到我明明寫過的筆記？

最常見有三個原因：第一是該篇筆記所在資料夾被放進排除清單，或剛寫完還沒觸發增量索引；第二是你的提問太短、跟筆記用詞差異太大（例如筆記全寫英文縮寫 `K8s`，但你問中文「容器編排」），建議把 Embedding 模型換成 `bge-m3` 並重新索引；第三是 Ollama 預設 `num_ctx` 太小把檢索結果截斷了，照本文避坑清單建立 `num_ctx 16384` 的自訂模型通常就能立刻改善。