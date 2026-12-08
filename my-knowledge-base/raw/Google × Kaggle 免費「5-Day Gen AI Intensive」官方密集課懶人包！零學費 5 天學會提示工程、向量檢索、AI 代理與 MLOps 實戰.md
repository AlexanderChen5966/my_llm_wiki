---
title: "Google × Kaggle 免費「5-Day Gen AI Intensive」官方密集課懶人包！零學費 5 天學會提示工程、向量檢索、AI 代理與 MLOps 實戰"
source: "https://www.aiposthub.com/google-kaggle-5-day-gen-ai-intensive-free-course-guide-20261202/"
author:
  - "[[Philo]]"
published: 2026-12-02
created: 2026-12-03
description: "完整解析 Google 與 Kaggle 聯手打造的免費「5-Day Gen AI Intensive」官方密集課！5 天帶你實戰提示工程、向量嵌入與 RAG、AI 代理工具呼叫、領域微調與 MLOps 部署，附白皮書與免費雲端實作指南。"
tags:
  - "clippings"
status: "inbox"
---
想從傳統軟體開發、資料分析或產品經理跨入生成式 AI 開發領域，許多台灣職場人最常卡在兩種極端資源之間：一邊是名校動輒十幾週、滿篇矩陣微積分的硬核理論課，聽完還是不知道怎麼把公司幾千份 PDF 變成能精準回答問題的檢索系統；另一邊則是社群上零散的「10 分鐘做出 AI 聊天機器人」快餐教學，複製貼上跑通 Demo 很容易，但只要一被主管問到「幻覺怎麼量化評估？」「工具呼叫失敗怎麼退避？」「模型上線後怎麼做自動化 CI/CD 與漂移監控？」立刻答不出來。

為了解決「理論太遠、快餐太淺」的學習斷層，Google 官方 AI 工程團隊聯手旗下全球最大資料科學社群平台 **Kaggle** ，推出了完全免費的官方實戰課程 **「5-Day Gen AI Intensive」** ，並同步搭配開源的 **Google Gemini Cookbook** （`github.com/google-gemini/cookbook`）與多本結構嚴謹的技術白皮書（Whitepapers）。這套課程原本以線上 5 天訓練營形式推出，因為評價極高，如今全套教材、白皮書、Podcast 導讀音檔與互動式 Kaggle Notebook 皆已永久開放給全球開發者免費自學。

來到 2026 年底，企業招募與內部轉調看重的早已不是「會不會在網頁版跟 AI 聊天」，而是「能不能親手打通 Prompt 工程 → 向量檢索（RAG）→ 工具呼叫代理（Agents）→ 領域微調 → MLOps 評估部署」這條完整的工程閉環。對台灣開發者與轉職者而言，Google × Kaggle 這套課程最大的魅力在於它把企業級 AI 系統拆解成 5 個極具系統性的主題日，每天配齊「權威白皮書＋可直接執行的免費雲端程式碼」，免自備高階顯卡、免裝本機複雜環境，打開瀏覽器就能直接寫出貼近生產環境標準的 AI 系統。

本文將為軟體工程師、資料分析師、AI 產品經理與自學者，完整拆解 5 天課程的核心知識架構、必讀白皮書精華、Google Gemini Cookbook 實作搭配方式、零成本環境設定步驟，以及不同背景台灣讀者的最佳吸收路線。

![Google × Kaggle 免費「5-Day Gen AI Intensive」官方密集課懶人包！零學費 5 天學會提示工程、向量檢索、AI 代理與 MLOps 實戰](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-x-30-20261202-b2-cover-19.jpg)

Google Gen AI & Kaggle 官方視覺與技術參考（來源：https://github.com/google-gemini/cookbook）

![](https://www.youtube.com/watch?v=zTxvGzpfF-g)

官方影片參考：Whitepaper Companion Podcast - Introduction to Agents

## 為什麼這套 Google × Kaggle 5 天課值得排在自學清單第一位？

**本節核心結論：它跳脫了單純教 API 語法的產品推銷格局，以「資深系統架構師撰寫的技術白皮書＋Kaggle 零設定雲端 Notebook」雙軌並進，用 5 天時間精準覆蓋企業落地生成式 AI 的五大工程核心。**

市面上科技巨頭推出的免費 AI 課程多如牛毛，但不少課程打開一看，往往只是把官方說明文件唸一遍，或是過度綁定自家昂貴的雲端企業服務，學完離開該平台就派不上用場。Google × Kaggle 的「5-Day Gen AI Intensive」之所以在開發者社群口碑爆棚，關鍵在於它的三大設計堅持：

1. **極具深度的原創技術白皮書（Whitepapers）** ：這套課程並非只丟幾支短影片敷衍了事，而是針對每一天的主題，由 Google 資深工程師與研究員撰寫了長達數十頁的架構白皮書——包含《Foundational Large Language Models & Text Generation》、《Prompt Engineering》、《Embeddings and Vector Stores/Databases》、《Generative AI Agents》與《MLOps for Generative AI》。這些白皮書直接把底層原理、架構選型權衡與避坑經驗寫透，就算你未來在公司用的是 OpenAI、Anthropic 或本地開源模型，九成以上的架構原則依然完全通用。
2. **全程免費雲端算力與開箱即用 Notebook** ：課程所有實作都託管在 Kaggle Notebooks 上，搭配 Google AI Studio 提供的免費 Gemini API 額度（Free Tier）。台灣讀者完全不需要為了跑向量資料庫、函式呼叫或評估腳本去買昂貴顯卡，也不用在本機電腦折騰 Python 版本衝突，點開「Copy & Edit」就能直接在瀏覽器裡一格一格執行程式碼、修改參數觀察輸出差異。
3. **無縫銜接 Google Gemini Cookbook 開源實戰庫** ：當你跑完 5 天課程的基礎 Notebook 後，若想把功能擴充成真實專案（例如加上多模態影片解析、長上下文快取 Context Caching、結構化 JSON Schema 輸出或搜尋接地 Grounding），可以直接無縫接軌 GitHub 上的官方 `google-gemini/cookbook`，裡面收錄了數百個持續更新的工程範例。

以下將 Google × Kaggle 5-Day Gen AI Intensive 與另外兩套台灣讀者常比較的免費 AI 學習資源進行定位對照：

| 比較維度 | Google × Kaggle 5-Day Gen AI Intensive | 史丹佛 CS221 / CS324 公開課 | 一般 YouTube / 部落格零散教學 |
| --- | --- | --- | --- |
| **核心學習目標** | 5 天建立完整的企業級生成式 AI 應用與 MLOps 實戰閉環 | 深入演算法底層數學、經典 AI 理論與學術前沿 | 快速跑通單一特定工具或特定功能 Demo |
| **教材呈現形式** | 深度技術白皮書＋Podcast 導讀＋Kaggle 雲端實作 Notebook | 90 分鐘大學課堂錄影＋投影片＋學術作業 | 短影片操作示範為主，缺乏架構權衡說明 |
| **程式實作門檻** | 基礎 Python 即可上手，免裝環境、內建免費雲端執行環境 | 中高（CS221 需手寫演算法與數學推導） | 參差不齊，常因套件改版導致程式碼報錯 |
| **對企業上線的幫助** | **極高** ：直接涵蓋評估（Evaluation）、RAG、Agent 與 MLOps | 建立長期技術護城河與架構底層思維 | 適合解決單點問題，難以拼出完整系統架構 |
| **建議完課時間** | 密集 5 天（每天 2–3 小時）或上班族 2 個週末 | 10–12 週長線投入 | 零碎時間觀看 |

## 5 天完整課綱與白皮書精華拆解：每天到底學什麼、做出什麼？

**本節核心結論：5 天課綱刻意按照「單點提示 → 外部知識檢索 → 自主工具行動 → 領域專精化 → 規模化維運」的企業真實演進順序編排，每天都有明確的白皮書觀念與可執行程式碼產出。**

這套課程最精彩的地方，在於它把零散的生成式 AI 關鍵字串成一條有因果邏輯的工程路線圖。以下逐日拆解每天的核心學習重點與實作成果：

### Day 1：基礎大模型與系統化提示工程（Foundational Models & Prompt Engineering）

第一天先幫讀者打通底層認知：Transformer 架構如何從預測下一個 Token 演變成具備指令遵循能力的基礎模型，以及 `Temperature`、`Top-K`、`Top-P` 採樣參數如何實際影響生成結果的穩定度與創意度。

在提示工程實戰部分，課程跳脫「把模型當人聊天」的初階思維，系統化演練零樣本（Zero-shot）、少樣本（Few-shot）、系統提示詞約束、思維鏈（Chain of Thought）、ReAct 推理框架，以及 **如何強制模型輸出嚴格符合 JSON Schema 的結構化資料** 。當天實作結束時，你會寫出能穩定解析非結構化文本並輸出乾淨程式物件的標準提示管線，並且學會用系統化的評估指標（Evaluation）來比較兩版提示詞誰比較好，而不是憑感覺盲猜。

### Day 2：向量嵌入與檢索增強生成（Embeddings & Vector Stores / RAG）

企業導入 AI 最大的痛點就是「模型不懂公司內部最新文件，還愛一本正經胡說八道」。第二天聚焦在生成式 AI 落地最核心的技術——**向量嵌入（Embeddings）與 RAG（Retrieval-Augmented Generation）** 。

白皮書深入解析文字如何透過 Embedding 模型轉換為高維空間向量、餘弦相似度（Cosine Similarity）與近似最近鄰搜尋（ANN，如 HNSW 演算法）的運作原理，以及實務上極容易踩坑的「文件切塊策略（Chunking）」。在 Kaggle Notebook 裡，你會親手使用開源向量資料庫（如 ChromaDB），從頭打造一套完整的 RAG 問答系統：將企業文件切塊向量化存入資料庫、針對用戶提問檢索最相關段落、把檢索結果注入提示詞生成有憑有據的回答；同時也會實作「用嵌入向量做文件自動分類與語意異常偵測」，展現 Embedding 在純問答之外的強大商業價值。

### Day 3：生成式 AI 代理與工具呼叫（Generative AI Agents & Function Calling）

當模型不只會「查資料回答」，還需要「主動查資料庫、呼叫外部 API、執行程式碼並根據結果調整下一步」時，就進入了第三天的重頭戲——**AI 代理（Agents）** 。

Google 撰寫的《Generative AI Agents》白皮書是這套課程被業界引用次數最高的經典文件之一。它清晰拆解了 AI 代理的三大核心組件： **模型（大腦）、工具（雙手：Extensions、Functions、Data Stores）與編排層（Orchestration Layer：規劃、記憶與推理迴圈）** 。在實作環節中，你將動手打造一個能與真實 SQLite 資料庫互動的 AI 代理：當用戶用自然語言問「上個月哪個品項營收成長最多？」，代理會先自行探索資料表結構（`list_tables`、`describe_table`），自動撰寫 SQL 查詢語句並透過函式呼叫執行，讀取查詢結果後再整理成精準商業摘要回報給人類。除此之外，課程也會帶你結合 **LangGraph** 實作具備狀態管理與人機協作（Human-in-the-loop）的多輪對話點餐或客服代理。

### Day 4：領域專屬模型客製化與微調（Domain-Specific LLMs & Fine-Tuning）

不是所有問題靠提示詞或 RAG 就能解決——當企業需要模型內化極度專業的語氣風格、特定醫療／金融／資安術語（例如 Google 分享的 SecLM 資安模型與 Med-PaLM 醫療模型經驗），或是想用更小、更便宜的模型達到原本超大模型的特定任務準確率時，就需要導入「領域微調」。

第四天帶你釐清「什麼時候該用 Prompt、什麼時候該用 RAG、什麼時候才真的需要 Fine-tuning」的黃金決策樹，避免團隊花大錢做白工。在實作 Notebook 中，你會實際準備結構化的訓練資料集，體驗如何對基礎模型進行輕量級參數微調（如 LoRA／雲端調校管線），並針對微調前後的驗證集進行客觀盲測，量化確認模型在專屬領域任務上的準確率躍升。

### Day 5：生成式 AI 的 MLOps 評估與規模化部署（MLOps for Generative AI）

多數線上教學到第四天就結束了，但真正決定專案能不能活過上線第一個月的，其實是第五天的 **GenAI MLOps（又稱 LLMOps / FMOps）** 。傳統軟體工程的單元測試是「輸入 A 必然等於輸出 B」，但生成式 AI 的輸出具有機率隨機性，傳統測試框架幾乎完全失效。

第五天完整介紹如何建立生產級的 GenAI 開發維運生命週期：包括 **提示詞版本控制、自動化模型評估（LLM-as-a-Judge 與人工黃金測試集）、安全護欄（Guardrails 與防提示詞注入）、延遲與 Token 成本監控、以及線上漂移偵測與灰度發布** 。這一天能幫你把前四天寫出來的實驗性 Notebook，思維升級成企業級可維護、可稽核的正式軟體系統。

以下一表總覽 5 天課程的核心主題、關鍵技術與實戰產出：

| 課程天數 | 核心主題 | 關鍵技術與架構概念 | Kaggle Notebook 實戰產出 |
| --- | --- | --- | --- |
| **Day 1** | 基礎模型與提示工程 | 採樣參數、Few-shot、CoT、JSON Schema 結構化輸出、系統評估 | 穩定結構化萃取管線與自動化 Prompt 評測腳本 |
| **Day 2** | 向量嵌入與 RAG | Embedding 原理、切塊策略、ANN 向量檢索、語意分類與聚類 | 基於 ChromaDB 的企業文件 RAG 問答系統與文件分類器 |
| **Day 3** | AI 代理與工具呼叫 | Agent 三大元件、ReAct 推理迴圈、Function Calling、LangGraph 狀態機 | 能自主查詢 SQLite 資料庫的資料分析代理＋多輪狀態代理 |
| **Day 4** | 領域專精模型與微調 | Prompt vs. RAG vs. 微調決策框架、資料準備、領域適應調校 | 領域專屬微調模型實作與微調前後準確率對照評估 |
| **Day 5** | 生成式 AI MLOps | LLMOps 生命週期、LLM-as-a-Judge、安全護欄、成本與延遲可觀測性 | 完整生成式 AI 上線評估、監控與部署架構設計藍圖 |

## 零成本開跑教學：3 步驟設定 Kaggle 免費算力與 Gemini API

**本節核心結論：台灣讀者完全不用綁定信用卡，只需註冊 Kaggle 帳號與 Google AI Studio 免費金鑰，善用 Kaggle 內建的 Secrets 密鑰管理功能，10 分鐘內即可安全跑通所有實作 Notebook。**

許多新手看到要串接 API 就先被帳單嚇跑，深怕不小心寫個無窮迴圈就把信用卡刷爆。Google × Kaggle 這套課程對自學者極度友善，只要照著以下三個步驟設定，就能在完全零花費的沙盒環境中安心實作：

### 步驟一：取得 Google AI Studio 免費 API Key

使用一般的個人 Google 帳號登入 **Google AI Studio** （`aistudio.google.com`），點選左側「Get API key」即可一鍵產生免費開發者金鑰。Google AI Studio 的免費方案（Free Tier）對 Gemini Flash 等主力模型提供相當充裕的每分鐘與每日免費請求額度，應付 5 天課程所有 Notebook 練習與個人 Side Project 綽綽有餘，且完全不需綁定信用卡（但須留意免費方案下輸入資料可能用於改善產品，切勿貼入公司機密資料或客戶個資）。

### 步驟二：在 Kaggle 設定 Secrets，絕不把金鑰寫死在程式碼裡

登入 Kaggle 網站（`kaggle.com`），找到官方釋出的「5-Day Gen AI Intensive」課程頁面或對應的公開 Notebook，點選右上角「Copy & Edit」複製一份到自己的帳號空間。接著在編輯器上方選單點選 **`Add-ons` → `Secrets`** ，新增一組名為 `GOOGLE_API_KEY` 的密鑰並貼上剛才取得的金鑰，勾選啟用。這樣程式碼就能透過 `UserSecretsClient().get_secret("GOOGLE_API_KEY")` 安全讀取，就算未來不小心把 Notebook 設為公開，金鑰也不會外洩。

### 步驟三：善用 Gemini Cookbook 延伸實戰專案

跑完 Kaggle 課程 Notebook 後，強烈建議把 GitHub 上的 **`google-gemini/cookbook`** 儲存庫（`github.com/google-gemini/cookbook`）加進書籤。這座官方寶庫裡有專為進階工程師準備的 `quickstarts/` 與 `examples/` 資料夾，包含如何搭配 **MCP（Model Context Protocol）** 連接外部工具、如何利用 **Context Caching** 大幅壓低重複讀取大型 PDF／程式碼庫的 Token 費用，以及如何直接把影片、音檔送進多模態模型做自動化分析。

## 不同背景台灣讀者的最佳學習攻略與職場變現指南

**本節核心結論：不需要每個人都用同一種方式啃完 5 天課程；非工程師與 PM 應把 70% 時間放在白皮書與 Day 1／Day 5 架構思維，而軟體與資料工程師則應重點攻克 Day 2–Day 4 的程式碼改寫與個人作品集延伸。**

台灣讀者點進這套免費課程時，背景差異非常大。為了讓你在有限的下班時間內獲得最高投資報酬率，以下針對四種常見職場角色提供專屬的「重點配比與變現策略」：

| 台灣讀者角色 | 建議優先精讀天數 | 時間分配建議（理論白皮書 vs. 程式實作） | 學完後最快的職場變現與履歷切角 |
| --- | --- | --- | --- |
| **產品經理（PM）／專案經理** | Day 1、Day 3、Day 5 | 白皮書 70%＋瀏覽 Notebook 邏輯 30% | 寫得出專業的 AI 產品需求規格書（含 RAG 檢索驗收標準、Agent 工具邊界與上線護欄指標） |
| **資料分析師／BI 工程師** | Day 2、Day 3 | 白皮書 40%＋程式實作 60% | 把 Day 3 的 SQLite 代理改造成公司內部的「自然語言查報表助理（Text-to-SQL Agent）」 |
| **全端／後端軟體工程師** | Day 1–Day 5 全程 | 白皮書 35%＋深度改寫程式碼 65% | 完整打通 RAG＋工具呼叫＋自動化評測，具備從零建置企業級 AI 微服務的即戰力 |
| **非本科轉職者／大學生** | Day 1、Day 2、Day 3 | 白皮書 50%＋照做實作並改主題 50% | 用台灣在地公開資料（如台股財報、交通法規、旅遊攻略）做出一個具評估報告的 RAG／Agent 作品集 |

### 讓學習真正變現的關鍵一步：做一個「台灣在地化 Capstone 專案」

Google × Kaggle 原生課程最後通常會鼓勵學員完成一個結業小專案（Capstone Project）。千萬不要只把官方範例裡的英文餐廳菜單或英文問答資料跑完就關掉網頁！對台灣求職者與內部爭取升遷的工程師而言，把 Day 2 的 RAG 或 Day 3 的 SQL 代理，換成 **繁體中文真實場景** （例如「台灣勞動基準法條文檢索與加班費試算代理」、「中小企業 ERP 庫存自然語言查詢助理」或「科技新聞自動分類與向量去重引擎」），並且附上你用 Day 1 與 Day 5 學到的 **自動化評估分數表（例如檢索命中率、回答忠實度、平均延遲與單次推論成本）** ，放上 GitHub 與履歷，這份作品集的說服力會直接甩開 90% 只會展示聊天介面的競爭者。

## 自學避坑提醒：別把這套課當成「只看一次的影音課」

**本節核心結論：API 語法每隔半年就會微調更新，但這套課程真正值錢的資產是「白皮書裡的系統架構決策框架」；自學時應以最新版的 Google Gen AI SDK（`google-genai`）對照練習，並把重點放在可遷移的工程原則。**

實際開跑前，有三個實務小提醒能幫你省下不少冤枉路： 1. **留意 SDK 版本更新** ：Google 近年已將 Python 生態統一整併至新一代官方 SDK（`google-genai`），淘汰早期的 `google-generativeai` 舊版套件。若你翻閱到早期釋出的部分舊版範例筆記本，遇到套件匯入警告時，直接對照 GitHub 上最新的 `google-gemini/cookbook` 寫法微調幾行初始化程式碼即可無痛跑通。 2. **善用 NotebookLM 輔助消化英文白皮書** ：這套課程的白皮書篇幅扎實、專業術語豐富。既然是學 Google 生態的課程，最聰明的做法就是直接把白皮書 PDF 丟進 Google 自家的 **NotebookLM** ，請它生成繁體中文架構摘要、重點對照表，甚至產出雙人對談語音讓你在台北捷運通勤時用聽的複習，晚上回家再打開 Kaggle 動手寫程式，吸收效率能翻倍。 3. **別忽略評估（Evaluation）章節** ：許多工程師會因為 Day 1 後半段與 Day 5 的評估章節看起來比較枯燥而直接跳過。但在真實職場上， **「能不能證明你改完的 Prompt 或 RAG 真的比前一版更準、更不會亂掰」** ，才是決定主管敢不敢讓你把 AI 系統推給外部客戶使用的唯一關鍵。

## 延伸閱讀

- [DeepLearning.AI 官方免費 MCP 與 AI 代理短課程合集懶人包！吳恩達攜手 Anthropic 與 OpenAI 工程師親授 1 小時實戰地圖](https://www.aiposthub.com/deeplearning-ai-free-mcp-ai-agents-short-courses-guide-20261202/)
- [Pydantic Logfire 是什麼？開源 OpenTelemetry 原生 AI 代理可觀測性平台：即時追蹤 LLM Token 耗用、工具延遲與錯誤除錯教學](https://www.aiposthub.com/pydantic-logfire-opentelemetry-ai-agent-observability-20261202/)
- [史丹佛大學 CS324《大型語言模型》免費名校公開課懶人包！從縮放定律、對齊安全到系統架構，非本科也能看懂的理論地圖](https://www.aiposthub.com/stanford-cs324-large-language-models-free-course-guide-20261201/)

## 常見問題（FAQ）

### Q1：錯過了當時的 5 天直播訓練營，現在還能免費看完整課程和寫作業嗎？

完全可以。Google 與 Kaggle 已將「5-Day Gen AI Intensive」的全套白皮書、技術導讀音檔以及所有實作 Kaggle Notebooks 設為永久公開自學資源，隨時都可以免學費存取並照自己的節奏完成練習，搭配 GitHub 上的 `google-gemini/cookbook` 還能同步學到最新特性。

### Q2：這套課程裡用的都是 Google Gemini，如果我們公司用 OpenAI 或 Claude 還值得學嗎？

非常值得。課程中五本核心白皮書所探討的提示詞結構化、向量切塊與檢索（RAG）、AI 代理工具呼叫編排、微調決策條件以及 MLOps 評估護欄，全都是跨模型通用的系統架構心法。實務上只需要把呼叫 API 的那幾行 SDK 換掉，整套架構設計與評估流程都能直接搬到 OpenAI、Anthropic 或地端 vLLM 開源模型上使用。

### Q3：上這門課需要很強的 Python 寫程式能力或深厚數學底子嗎？

不需要深厚數學底子，這是一門高度實務導向的應用工程課。只要具備基礎 Python 語法能力（看得懂函式定義、字典、迴圈與套件匯入）就能順利跑完並修改所有 Kaggle Notebook；如果是非工程師或產品經理，也可以直接跳過程式細部語法，專攻五份白皮書與架構流程圖，同樣收穫極大。

### Q4：使用 Kaggle Notebook 和 Google AI Studio API 練習，真的完全不會被扣款嗎？

是的，在未主動於 Google Cloud 綁定帳單信用卡的情況下，使用 Google AI Studio 免費層（Free Tier）金鑰搭配 Kaggle 每週提供的免費雲端算力額度，不會產生任何費用。若短時間內呼叫太快觸發速率限制（Rate Limit），系統只會回傳 429 錯誤提示稍後再試，不會偷偷扣款。

### Q5：學完這 5 天課程後，下一步建議接著學什麼進階主題？

完成這 5 天課程代表你已具備生成式 AI 應用的完整骨架。接下來可依職涯方向分支：想深耕 AI 代理與跨系統串接，建議銜接 MCP（Model Context Protocol）與多代理協作實戰；想往可觀測性與大型企業上線維運走，建議導入 OpenTelemetry（如 Pydantic Logfire）強化追蹤；想補齊底層演算法深度，則可回頭進修史丹佛 CS221 或 CS324。