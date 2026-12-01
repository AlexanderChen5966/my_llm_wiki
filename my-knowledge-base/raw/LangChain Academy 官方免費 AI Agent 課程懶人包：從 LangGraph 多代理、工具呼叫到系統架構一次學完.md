---
title: "LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完"
source: "https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "想打造真正能上線的 AI Agent？完整整理 LangChain Academy 官方免費課程地圖，從 LangGraph 狀態圖多代理、人機協作、長期記憶到 LangSmith 評估除錯，附 2 週自學課表與台灣工程師求職攻略。"
tags:
  - "clippings"
status: "inbox"
---
寫一個呼叫 OpenAI 或 Gemini API 的聊天機器人只要十分鐘，但只要工程師真正試圖把 AI Agent 放進公司產品線，惡夢馬上就來了：模型呼叫工具時參數格式錯亂、遇到例外狀況陷入無窮迴圈、無法在寄出客戶信件前暫停請人類審核，更糟的是，系統出錯時根本不知道是哪一步的 Prompt 出了問題。

網路上關於 AI Agent 的教學雖然鋪天蓋地，但多數停留在幾十行玩具程式碼，或者已經因為套件版本大幅改版而無法執行。正因如此，打造出目前業界最主流 Agent 編排框架的 LangChain 官方團隊，直接推出了完全免費的官方學習平台 **LangChain Academy（academy.langchain.com）** ，由核心架構師親自錄製影片並搭配可執行的 GitHub Notebook，手把手教你建置企業級 AI Agent 系統。

這套免費官方課程到底包含哪些核心模組？跟單純學 LangChain 舊版語法有什麼不同？又該怎麼在 2 週內把 **LangGraph 多代理狀態圖** 與 **LangSmith 評估除錯** 學完並寫進台灣軟體工程師的求職作品集？這篇懶人包幫你一次整理到位。

![LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b2-cover-14.png)

LangChain Academy 官方視覺與技術參考（來源：https://github.com/langchain-ai/langgraph）

![](https://www.youtube.com/watch?v=5h-JBkySK34)

官方影片與實作參考。

## 為什麼學 AI Agent 不能只看零碎教學？LangChain Academy 官方定位解析

過去兩年，AI 應用開發經歷了一場關鍵轉向：從早期的「線性鏈（Chain）」——也就是固定的 A → B → C 提示詞串接，全面演進到「循環狀態圖（Cyclic Graph）」——讓 AI 能夠根據執行結果自主決定要不要重試、要不要呼叫下一個工具，甚至把任務派發給不同專長的子代理（Sub-agents）。

**LangGraph** 就是為了解決這種複雜狀態控制而生的底層編排引擎。然而許多開發者在自學時，常把舊版 LangChain 的 `AgentExecutor` 跟新版 LangGraph 混在一起，結果寫出難以維護、無法追蹤狀態的義大利麵程式碼。

前往 [LangChain Academy 官方網站](https://academy.langchain.com/?ref=aiposthub.com) 免費註冊帳號後，你會發現官方課程最大的價值在於「架構思維的完整對齊」：

- **全系列由官方核心團隊主講** ：直接由 LangChain 與 LangGraph 開發者親自拆解設計哲學，避免網路二手教學常見的過時寫法與觀念誤區。
- **程式碼與影片高度同步** ：每個章節都對應官方 GitHub 專案中的 Jupyter Notebook，同時支援 Python 與 TypeScript/JavaScript（視課程而定），本機 clone 下來就能直接跑。
- **打通「編排＋觀測＋評估」鐵三角** ：不只教你怎麼讓 Agent 動起來，更完整整合 **LangSmith** 追蹤每一步 Token 消耗、延遲與推理軌跡，這是真正能上線（Production-ready）的關鍵差異。

## LangChain Academy 免費核心課程地圖與模組深度拆解

LangChain Academy 平台上線至今已陸續累積多門高品質免費課程，涵蓋從基礎概念到高階多代理架構的完整路徑。以下幫你整理出最值得優先修習的核心免費課程與學習重點：

| 官方課程名稱 | 難度與建議時數 | 核心技術與學習重點 | 實作產出與適合對象 |
| --- | --- | --- | --- |
| **Introduction to LangGraph** （鎮站王牌課） | 中階｜約 6–8 小時 | StateGraph 狀態機、Nodes 與 Edges 設計、工具呼叫（Tool Calling）、對話記憶、Human-in-the-loop 中斷點、多代理協作與 Map-Reduce 研究員架構 | 親手打造一個可暫停審核、可並行搜尋網路與維基百科的 AI 研究助理； **所有想寫 Agent 的工程師必上** |
| **Foundation: Introduction to LangChain** | 入門｜約 3–4 小時 | Chat Models 標準介面、結構化輸出（Structured Output）、Prompt Templates、基礎 RAG 與現代化 LangChain 寫法 | 建立乾淨的 LLM 應用骨架；適合剛接觸 LLM API、想打好底層基礎的後端／全端工程師 |
| **Ambient Agents with LangGraph** | 進階｜約 4–6 小時 | 事件驅動型背景代理（Ambient Agents）、長期記憶管理、自動化信件分類與回覆草稿、結合人機協作收件匣 | 打造能在背景自主運作並適時呼叫人類決策的企業級助理；適合 AI 系統架構師與產品開發者 |
| **Introduction to LangSmith** | 入門至中階｜約 3–4 小時 | Tracing 執行軌跡追蹤、資料集（Datasets）建立、自動化評估指標（LLM-as-a-Judge）、Prompt 版本管理與回歸測試 | 為 Agent 建立自動化品管與除錯儀表板；適合需要把 AI 系統穩定交付給客戶的團隊 |
| **Deep Agents / 專題工作坊** | 進階｜約 2–4 小時 | 規劃型代理（Planning）、檔案系統與子代理委派、複雜長任務拆解與上下文壓縮技巧 | 理解類似開源 Coding Agent 背後的系統設計原理；適合進階 AI 工程師 |

如果時間有限，強烈建議把 **《Introduction to LangGraph》** 排在第一順位。這門課共分為 6 個模組，從最簡單的圖形節點概念一路帶到能同時協調多個子代理的研究系統，含金量極高，幾乎是目前網路上最紮實的免費 Agent 實戰課程。

## 實戰核心一次看懂：狀態圖、工具呼叫、Human-in-the-loop 與長期記憶

為什麼業界這麼推崇 LangGraph 的架構？因為它把 AI Agent 最容易失控的四個痛點，全部轉化為工程師熟悉且可控的軟體工程模式。在 LangChain Academy 的實作中，你會紮實掌握以下四大關鍵能力：

### 1\. 狀態圖（StateGraph）與條件分支（Conditional Edges）

傳統的線性腳本無法處理「如果搜尋結果不夠完整，就換關鍵字再查一次」的動態邏輯。LangGraph 將整個 Agent 的運作定義為一張有向圖：每個動作是一個節點（Node），共享一份強型別的狀態字典（State），並透過條件邊（Conditional Edge）決定下一步要呼叫工具、交給另一個代理，還是直接回覆使用者。這讓整個推理流程變得完全透明且可預測。

### 2\. 工具呼叫（Tool Calling）與 ReAct 迴圈

課程會示範如何將一般 Python 函式（例如查詢資料庫、呼叫外部 API、執行計算）綁定給大型語言模型，讓模型自主判斷何時需要呼叫外部工具、解析回傳結果後再整合出最終答案。這正是現代 MCP（Model Context Protocol）與自主代理運作的核心機制。

### 3\. 人機協作（Human-in-the-loop）與時間旅行（Time Travel）

企業最不敢讓 AI Agent 全自動執行的原因，就是怕它「擅自幫客戶退款」或「寄錯對外郵件」。LangGraph 內建的 **Checkpointer（檢查點持久化機制）** 允許你在特定危險工具執行前設定中斷點（Breakpoint）：Agent 會自動凍結當下狀態、等待人類在介面上按下核准或手動修改狀態參數後，再無縫接續執行；甚至可以透過 Time Travel 功能回到過去某一個步驟重新分岔測試，這對除錯極為好用。

### 4\. 短期與長期記憶＋LangSmith 評估防幻覺

除了單次對話的短期記憶外，課程還會教你如何將使用者的偏好、歷史摘要存入跨對話的長期記憶（Store），並搭配 **LangSmith** 記錄每一次推論的輸入、輸出與延遲。當你調整系統提示詞或更換模型時，可以直接拿歷史資料集跑自動化回歸測試，用量化數據證明改版確實提升了準確率，而不是憑感覺「盲調 Prompt」。

## 2 週實戰自學課表＋免費完課證書與官方認證對照

這套課程適合具備基礎 Python（或 TypeScript）語法概念的開發者。為了避免「只看影片不動手」導致學完就忘，建議安排 2 週（14 天）的節奏，每天投入 1 至 1.5 小時完成影片與 Notebook 實作：

| 自學階段 | 時間安排 | 每日實作任務 | API 省錢與環境實戰技巧 |
| --- | --- | --- | --- |
| **第 1 階段：核心骨架** | Day 1–3 | 完成《Introduction to LangGraph》Module 0–2：建置環境、理解 State / Nodes / Edges、實作第一個具備工具呼叫與對話記憶的 Router Agent | 課程預設使用 OpenAI API，但你只需更換 LangChain 整合套件，就能改用免費額度高的 Gemini API 或本機 **Ollama** 模型跑實驗，幾乎零花費 |
| **第 2 階段：控制與協作** | Day 4–7 | 完成 Module 3–4：實作 Streaming 串流輸出、Human-in-the-loop 審核中斷點、Time Travel 狀態回溯，以及多代理並行（Parallelization）與 Map-Reduce 研究架構 | 同步開啟免費版 **LangSmith** 帳號（每月提供充裕的免費 Trace 額度），養成每次跑 Notebook 都點進後台看執行樹的習慣 |
| **第 3 階段：記憶與觀測** | Day 8–10 | 完成 Module 5–6 與《Introduction to LangSmith》核心單元：實作跨對話長期記憶 Store，並為自己的 Agent 建立一組 10 題自動化評測資料集 | 把自己常用的工作情境（例如財報摘要、技術文件問答）寫成測試題，體驗 LLM-as-a-Judge 自動打分 |
| **第 4 階段：整合作品集** | Day 11–14 | 脫離範例 Notebook，獨立改寫一個自己的專屬多代理專案，並部署至 GitHub 與整理架構圖 | 錄製一段 90 秒的操作 Demo 影片加上 LangSmith 追蹤截圖，寫進 GitHub README |

關於證書與認證機制，許多讀者常問「上完有沒有免費證書？」目前 LangChain Academy 的免費課程在完成所有章節與測驗後，多數會頒發 **官方免費完課證書（Certificate of Completion）** ，可直接下載 PDF 或分享至 LinkedIn 個人檔案。至於企業端更看重的進階技能證明，則可關注 LangChain 官方社群與合作活動不定期推出的進階認證或實戰黑客松，搭配你在 GitHub 上公開的真實 LangGraph 專案，說服力遠勝單純的紙本證書。

## 台灣工程師求職與專案落地攻略：怎麼把 LangGraph 寫進作品集？

2026 年的台灣軟體求職市場，只會寫「串接 ChatGPT API 做簡易聊天室」的履歷已經滿街都是，很難在面試中脫穎而出。面試官與技術主管真正想看到的是： **你懂不懂得控制 LLM 的不確定性，並把 Agent 變成穩定可維護的後端系統？**

修完 LangChain Academy 後，建議台灣後端、全端或 AI 工程師在作品集與面試中主打以下三個高含金量亮點：

1. **展示「人機協作＋權限護欄」的真實場景** ：例如打造一個「企業客服退款與工單分派多代理系統」，一般查詢由 RAG 代理自動回覆，但只要金額超過新台幣 3,000 元，系統就會觸發 LangGraph 中斷點、發送通知給主管審核，通過後才呼叫退款工具。這種貼近商業風控的設計，台灣企業主管一看就懂。
2. **用 LangSmith 評估數據取代口頭保證** ：在履歷專案描述中，明確寫出「透過 LangSmith 建立 50 組邊界測試集，將工具呼叫格式錯誤率由 18% 降至 2%，並將平均推論延遲壓低 35%」。懂得做 Evaluation（評估）的 AI 工程師，目前在台灣市場極度搶手。
3. **結合 MCP 與開源本地模型展現成本意識** ：台灣中小企業非常在意 API 費用與資料隱私。你可以在作品集中示範如何讓 LangGraph 依據任務難度做「模型路由（Model Routing）」——簡單意圖分類交給輕量或本機模型，複雜推理才呼叫頂級雲端模型，直接展現你的架構成本優化能力。

與其在碎片化的社群貼文裡焦慮追新名詞，不如花兩週時間，把 LangChain Academy 官方免費課表紮實跑完一遍。當你能親手畫出狀態圖、設定中斷點並用追蹤數據除錯時，你就真正跨過了「AI 使用者」與「AI 系統工程師」之間的分水嶺。

## 延伸閱讀

- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [OpenHands 是什麼？GitHub 破 4 萬星開源自主 AI 軟體工程師懶人包與教學](https://postx.ghost.io/openhands-opendevin-autonomous-ai-software-engineer-guide/?ref=aiposthub.com)
- [AWS Skill Builder 免費 AI 課程＋AIF-C01 官方認證懶人包：零基礎 4 週備考路線與獎學金攻略](https://www.aiposthub.com/aws-skill-builder-aif-c01-free-ai-guide-20261125/)

## 常見問題（FAQ）

### Q1：LangChain Academy 的課程真的完全免費嗎？需要綁定信用卡嗎？

課程本身完全免費，前往 academy.langchain.com 註冊帳號即可無限觀看所有教學影片並下載官方 GitHub Notebook，不需要輸入信用卡。唯一可能產生的費用是執行範例程式時呼叫大型語言模型 API 的少量 Token 費用，但你可以替換成免費額度模型或本機 Ollama 來將成本壓到接近零。

### Q2：不會寫程式的人適合上 LangChain Academy 嗎？

這套課程主要面向具備基礎程式設計能力的開發者（建議至少熟悉 Python 基礎語法、字典、函式與環境變數設定，或熟悉 TypeScript）。如果你完全沒有寫程式經驗，建議先從免寫程式的 Cisco Networking Academy AI 課程或微軟 AI-900 觀念課入門，再搭配基礎 Python 課程銜接上來。

### Q3：LangChain 跟 LangGraph 到底有什麼差別？現在學應該先學哪一個？

LangChain 提供與各種大型語言模型、向量資料庫與工具對接的標準化元件與整合介面；LangGraph 則是建立在其上的低階編排引擎，專門負責處理需要循環、分支、長期記憶與人機協作的複雜 AI Agent 工作流。建議先花半天熟悉 LangChain 的 Chat Model 與工具綁定語法，接著直接把主力放在《Introduction to LangGraph》。

### Q4：課程影片是全英文的嗎？英文不好怎麼順利學完？

是的，官方教學影片由 LangChain 團隊以英文授課，但語速清晰且結構極具條理，並附帶英文字幕與完整的程式碼範例。台灣讀者可以搭配瀏覽器雙語字幕外掛，同時一邊打開官方 GitHub Notebook 逐格執行程式碼，透過實際跑出的結果對照觀念，通常很快就能適應。

### Q5：學完 LangChain Academy 拿到的證書，對台灣求職有幫助嗎？

官方完課證書可以作為你主動學習現代 Agent 框架的佐證，直接掛在 LinkedIn 上增加能見度。但對台灣軟體業面試官而言，證書只是敲門磚，真正決定錄取與薪資的，是你能否把課堂學到的狀態圖、Human-in-the-loop 與 LangSmith 評估機制，改寫成一個放在 GitHub 上可實際展示的完整專案。