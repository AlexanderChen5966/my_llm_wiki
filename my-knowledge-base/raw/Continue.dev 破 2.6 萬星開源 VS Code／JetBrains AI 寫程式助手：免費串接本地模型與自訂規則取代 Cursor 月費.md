---
title: "Continue.dev 破 2.6 萬星開源 VS Code／JetBrains AI 寫程式助手：免費串接本地模型與自訂規則取代 Cursor 月費"
source: "https://www.aiposthub.com/continue-dev-open-source-vscode-ai-copilot-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "Continue.dev GitHub 破 2.6 萬星，最強開源 VS Code 與 JetBrains AI 寫程式外掛。支援 Tab 自動補全、@codebase 語意檢索、MCP 串接與 Ollama 本地離線推論，不換編輯器也能取代 Cursor 月費並守住企業原始碼資安。"
tags:
  - "clippings"
status: "inbox"
---
「公司資安長一句『核心原始碼不准上傳第三方雲端』，整個工程團隊看著 Cursor 跟 GitHub Copilot 的示範影片，也只能乾瞪眼。」這是許多台灣金融業、半導體廠、電信商與接案軟體團隊過去一年最真實的寫照。除此之外，還有大批重度依賴 IntelliJ IDEA、PyCharm、WebStorm 或 Android Studio 的 JetBrains 老用戶，根本不想為了用 AI 寫程式而被迫改用 VS Code 分支編輯器。

如果你正卡在「想省下每月 20 美元訂閱費」、「不想放棄熟悉的 IDE 環境」或「程式碼必須 100% 留在內網與本機」這三個痛點之間，GitHub 星數已突破 2.6 萬顆、採 Apache 2.0 開源授權的 **Continue.dev** ，正是目前開源界最成熟的 IDE AI 開發助手。

它不是一個要你重新適應快捷鍵的新編輯器，而是直接裝進 VS Code 與 JetBrains 全家桶的原生外掛。從即時的 Tab 灰字自動補全（FIM）、選取程式碼重構、全專案 `@codebase` 語意檢索，到串接 MCP 工具與團隊專屬編碼規則，你都可以自由指定要連上本機 Ollama 離線模型，或是自備雲端 API Key 按量付費，把控制權與資安主導權完全握在自己手裡。

![Continue.dev 破 2.6 萬星開源 VS Code／JetBrains AI 寫程式助手：免費串接本地模型與自訂規則取代 Cursor 月費](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-08.png)

Continue.dev 官方視覺與技術參考（來源：https://github.com/continuedev/continue）

![](https://www.youtube.com/watch?v=24wvWJdGXuk)

官方影片與實作參考。

## Continue.dev 核心架構解析：如何用單一外掛補齊四大 AI 開發體驗？

許多開發者以為開源寫程式外掛只是在側邊欄塞一個聊天視窗，但 Continue.dev 的架構設計非常貼近真實工程師的鍵盤節奏，將功能拆解成四個彼此獨立、可分別指定不同模型的模組：

1. **Chat 與 Agent 模式（對話與多檔修改）** ：位於側邊欄，支援自然語言提問、跨檔案閱讀，以及在授權下自動建立或修改多個檔案、執行終端機測試指令。你可以把這個角色交給推理能力最強的雲端旗艦模型，或高參數本機模型。
2. **Autocomplete（Tab 即時補全）** ：打字時以灰字預測接下來數行程式碼。Continue.dev 原生支援 **Fill-in-the-Middle（FIM）** 補全協定，這意味著它同時參考游標前後的上下文，而不是只看游標上方。最棒的是，這個模組可以單獨綁定極低延遲的輕量本機模型（例如 1.5B 到 7B 的專用補全模型），達到幾乎零延遲且零 API 費用的打字體驗。
3. **Edit（行內選取重構）** ：選取一段函式後按下 `Cmd+I`（Windows 為 `Ctrl+I`），直接輸入「把這段改成 async/await 並加上錯誤重試」，介面會以紅綠 Diff 差異標示修改內容，確認後一鍵套用。
4. **Context Providers 與 MCP 整合** ：在對話框輸入 `@` 就能精準餵給模型各種上下文，包括 `@codebase`（全專案向量檢索）、`@docs`（直接爬取並索引官方技術文件網站）、`@diff`（目前 Git 變更內容）、`@terminal`（終端機最新報錯訊息），更能透過 MCP（Model Context Protocol）直接連上公司內部的 PostgreSQL 資料庫、Jira 工單或 GitHub Issues。

## Continue.dev vs Cursor vs GitHub Copilot：開發者選型關鍵對比

在決定是否將主力工作流切換到 Continue.dev 之前，先從隱私、IDE 相容性、成本與上手難度四個維度進行客觀比較。

| 比較維度 | Continue.dev（開源外掛） | Cursor（商業 AI IDE） | GitHub Copilot（商業外掛） |
| --- | --- | --- | --- |
| 支援編輯器 | VS Code 與 JetBrains 全家桶原生支援 | 僅限獨立安裝的 Cursor（VS Code 分支） | VS Code、JetBrains、Visual Studio、Neovim |
| 費用模式 | 本體免費開源；本地推論 0 元，雲端按 API 實付 | 月費 20 美元起（Pro），進階用量另計 | 月費 10 美元起（個人），企業版 19–39 美元 |
| 模型自由度 | 極高：支援 Ollama、vLLM、LM Studio 與各大雲端 API | 中等：可選內建主流旗艦模型，對本地支援有限 | 中等：可切換官方白名單內的多家雲端模型 |
| 企業內網與純離線 | 完整支援 100% 離線部署，零資料外流 | 需連網驗證與雲端索引，不適合完全斷網環境 | 需連網透過微軟／GitHub 雲端服務處理 |
| 自訂規則與 MCP | 支援 `.continue/rules` 團隊規則與完整 MCP | 支援 `.cursor/rules` 與 MCP，生態最成熟 | 支援自訂指示檔與漸進式 MCP 支援 |
| 開箱即用程度 | 需花 5–10 分鐘設定模型與 `config.yaml` | 極佳：開箱預設體驗與 Tab 預測最絲滑 | 極佳：登入 GitHub 帳號即可立即使用 |

總結來說，Cursor 依然擁有目前最流暢的開箱 Tab 預測體驗；但只要你有 **JetBrains 剛需** 、 **企業程式碼嚴禁上雲的合規紅線** ，或者 **已經有現成 API 額度與本機顯卡不想多繳一份月費** ，Continue.dev 就是無可取代的首選。

## 10 分鐘實戰安裝：用 Ollama 打造 100% 離線 AI 寫程式環境

要讓 Continue.dev 在本機發揮最大威力，最經典的黃金組合是「 **雙模型分工** 」：一個小而快的模型負責毫秒級 Tab 自動補全，另一個較大的模型負責側邊欄對話與重構，再加上一個極輕量的 Embedding 模型負責 `@codebase` 全專案搜尋。

### 第一步：安裝編輯器外掛與本機 Ollama 模型

在 VS Code 擴充功能市集或 JetBrains Plugins 市集搜尋並安裝 **Continue** 。接著在終端機確認已安裝 Ollama，並拉取對應的三組模型（以下以 16GB 記憶體或 12GB–16GB VRAM 電腦為例）：

```bash
# 1. 拉取極速 Tab 自動補全模型（僅約 1GB，延遲極低）
ollama pull qwen2.5-coder:1.5b-base

# 2. 拉取主力對話與程式碼重構模型（若顯卡 8GB 可改用 7b）
ollama pull qwen2.5-coder:14b

# 3. 拉取本地語意向量模型（用於 @codebase 全專案檢索）
ollama pull nomic-embed-text
```

### 第二步：撰寫 config.yaml 設定檔完成分工

安裝好外掛後，點擊 Continue 側邊欄右上角的齒輪圖示開啟設定檔（新版 Continue 已全面推薦使用結構更乾淨的 `~/.continue/config.yaml`）。你可以直接貼入以下經過實戰驗證的配置範本，同時支援純本機離線與自選雲端 API 切換：

```yaml
name: Local-First Dev Config
version: 1.0.0
schema: v1

models:
  # 主力對話與重構：本地 14B 程式碼模型
  - name: Qwen2.5 Coder 14B (Local)
    provider: ollama
    model: qwen2.5-coder:14b
    roles:
      - chat
      - edit
      - apply

  # Tab 自動補全專用：極速 1.5B Base 模型
  - name: Qwen2.5 Coder 1.5B (Autocomplete)
    provider: ollama
    model: qwen2.5-coder:1.5b-base
    roles:
      - autocomplete

  # 全專案語意索引專用：本地 Embedding 模型
  - name: Nomic Embed Text
    provider: ollama
    model: nomic-embed-text
    roles:
      - embed

  # 選配：遇到超複雜架構除錯時，手動切換至雲端 API
  - name: Claude API (On-Demand)
    provider: anthropic
    model: claude-sonnet-4-5-20250929
    apiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    roles:
      - chat
      - edit

context:
  - provider: code
  - provider: docs
  - provider: diff
  - provider: terminal
  - provider: codebase
```

存檔後不需要重開編輯器，設定會立即生效。現在你在程式碼裡打字，就會看到由本機 1.5B 模型即時生成的灰字建議；在側邊欄輸入 `@codebase 這套專案的身份驗證中介層寫在哪裡？`，系統會在本地計算向量並精準找出對應檔案與行數，全程不發送任何一行公司程式碼到外部網際網路。

## 硬體與 VRAM 選配指南：你的筆電或桌機適合跑哪一組模型？

本地寫程式最怕兩件事：Tab 補全卡頓兩秒才出來（完全打斷思路），或是顯卡爆記憶體導致整台電腦變慢。以下整理台灣開發者常見硬體規格的實測推薦組合：

| 電腦硬體配置 | Tab 補全模型（Roles: autocomplete） | 對話與重構模型（Roles: chat/edit） | 實測流暢度與建議策略 |
| --- | --- | --- | --- |
| 16GB RAM 輕薄筆電（無獨顯／M1–M3 16GB） | `qwen2.5-coder:1.5b-base` | `qwen2.5-coder:7b` 或搭雲端 API | Tab 補全流暢；複雜多檔重構建議切換雲端 API 省電省時 |
| 8GB VRAM 顯卡（RTX 3060 Ti／4060） | `qwen2.5-coder:1.5b-base` | `qwen2.5-coder:7b-instruct-q4_K_M` | 兩者可輪流常駐顯卡，適合日常中小專案開發 |
| 12GB–16GB VRAM 顯卡（RTX 4070／5070 Ti） | `qwen2.5-coder:3b-base` | `qwen2.5-coder:14b-instruct-q4_K_M` | 最佳性價比組合，本機重構與單元測試撰寫準確率高 |
| 24GB VRAM 或 36GB+ Mac（RTX 4090／M4 Pro） | `qwen2.5-coder:7b-base` | `qwen2.5-coder:32b`（Q4 量化） | 幾乎可完全脫離雲端訂閱，獨立處理大型程式碼庫除錯 |

如果你手邊的電腦顯卡記憶體只有 8GB，但同時掛載了 7B 對話模型與 1.5B 補全模型，Ollama 在你交替使用聊天與打字時可能會頻繁卸載重載模型。解決方式很簡單：在 Ollama 設定 `OLLAMA_MAX_LOADED_MODELS=2` 並選擇 Q4 量化版本，讓 1.5B 補全模型（佔用不到 1.5GB）與 7B 對話模型（佔用約 4.8GB）同時常駐 VRAM，就能徹底消除切換時的等待停頓。

## 團隊進階治理：用 .continue/rules 與 MCP 打造專屬開發標準

個人開發者用 Continue.dev 主要是為了省錢與隱私，但對 5 到 50 人的軟體工程團隊來說，它真正強大的地方在於 **把團隊的程式碼規範版本化** 。

只要在專案根目錄建立 `.continue/rules/` 資料夾，並在裡面放上 Markdown 規則檔（例如 `typescript-standards.md` 或 `security-review.md`），寫清楚團隊的錯誤處理慣例、禁用的過時函式庫、API 回傳格式與註解語言（例如強制使用繁體中文撰寫文件註解），每位拉下 Git 專案的工程師，其 Continue.dev 外掛就會自動載入這些規則。新人第一天報到，AI 產出的程式碼風格就能直接貼合資深工程師的 Code Review 標準。

更進一步，你可以在設定檔的 `mcpServers` 區塊掛載團隊自建或開源的 MCP 伺服器。舉例來說，掛載本地 SQLite 或唯讀 PostgreSQL MCP 後，當你在編輯器裡請 AI 幫忙寫一段查詢報表 SQL，它不再需要你手動複製資料表 Schema 貼到對話框，而是能直接查閱真實資料庫欄位名稱與索引結構，大幅降低寫出欄位拼錯或全表掃描慢查詢的機率。

## 實戰除錯與效能優化：讓本機 AI 助手真正貼合日常開發節奏

裝好外掛與模型只是第一步，真正決定你會不會每天順手使用 Continue.dev，取決於上下文索引品質與推論延遲的細節調校。根據多數台灣工程師在大型單體儲存庫（Monorepo）中的實戰回饋，以下三個優化動作最能立竿見影地改善體感。

第一是 **善用 `.continueignore` 排除垃圾檔案與編譯產物** 。當你第一次在專案中啟用 `@codebase` 語意檢索時，Continue.dev 會掃描資料夾並建立本地向量索引。如果專案裡藏了未納入 `.gitignore` 的龐大測試資料夾、壓縮後的靜態資源檔、資料庫傾印檔或自動生成的 API 型別檔，不僅會讓索引時間拉長數倍，檢索結果還容易被無意義的雜訊干擾。在專案根目錄新增一個 `.continueignore` 檔案，明確排除 `dist/`、`coverage/`、`*.min.js`、`*.sql` 與大型日誌檔，索引速度與回答精準度都會明顯提升。

第二是 **用 `@docs` 把冷門內部框架與最新官方文件餵給本地模型** 。許多人覺得本機 7B 或 14B 模型不如最新雲端模型，往往不是邏輯推導太差，而是本地模型的訓練知識截止日期較早，面對今年剛發佈的新版框架語法容易憑舊記憶瞎編。只要在 Continue.dev 的文件索引管理介面，貼上框架的官方文件網址（例如 Next.js、Tailwind v4 或公司內部的 Swagger 文件網址），外掛就會在本地自動抓取並向量化該網站。往後提問時只要加上 `@docs`，本地模型就能對照最新文件寫出零過時語法的程式碼。

第三是 **為企業團隊建立共用推論伺服器，徹底解放工程師筆電風扇** 。如果公司有十幾位工程師都配發輕薄商務筆電，讓每個人都在本機硬跑 14B 模型只會導致筆電發燙、電池耗電飛快。更理想的企業架構，是在公司機房或私有雲端架設一台配備 24GB 至 48GB VRAM 的共用 GPU 伺服器，以 `vLLM` 或 `Ollama` 統一託管 32B 程式碼模型與 3B 補全模型，所有工程師的 Continue.dev 只要把 `apiBase` 指向該台內網伺服器位址即可。這樣一來，輕薄筆電也能享有極速、安靜、高準確率且百分之百合規的團隊專屬 AI 寫程式體驗。

## 延伸閱讀

- [OpenHands 是什麼？GitHub 破 4 萬星開源自主 AI 軟體工程師懶人包與教學](https://postx.ghost.io/openhands-opendevin-autonomous-ai-software-engineer-guide/?ref=aiposthub.com)
- [LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)

## 常見問題（FAQ）

### Q1：Continue.dev 真的可以完全免費使用嗎？有沒有隱藏收費？

外掛本體採用 Apache 2.0 授權完全免費開源，沒有任何功能鎖定或強制訂閱。若你全部串接本機的 Ollama、LM Studio 或公司內網架設的 vLLM 伺服器，整體花費就是零元；若你選擇串接 Anthropic、OpenAI 或 Google Gemini，則是直接向原廠支付 API 用量費用，Continue.dev 官方不抽成。

### Q2：Continue.dev 支援 JetBrains 系列的 IntelliJ IDEA 與 PyCharm 嗎？功能會比 VS Code 少嗎？

原生支援包含 IntelliJ IDEA、PyCharm、WebStorm、GoLand、Rider 與 Android Studio 在內的 JetBrains 全家桶。核心的側邊欄對話、Tab 自動補全、`@codebase` 語意檢索、自訂規則與行內修改功能皆已齊備，且能直接共用同一份 `~/.continue/config.yaml` 設定檔，跨編輯器切換完全無痛。

### Q3：企業內網如果完全斷網（Air-gapped），能順利安裝並運作 Continue.dev 嗎？

可以。資訊部門只需從外網下載外掛離線安裝檔（`.vsix` 或 JetBrains `.zip`），並在內網 GPU 伺服器部署 vLLM、TGI 或 Ollama 服務，接著將團隊的 `config.yaml` 指向內網伺服器 IP，同時關閉外掛的匿名遙測（`allowAnonymousTelemetry: false`），即可在完全無對外網際網路的環境中穩定運行。

### Q4：為什麼我的 Tab 自動補全反應很慢，或者常常吐出重複亂碼？

這通常是因為你誤把「對話微調版（Instruct）」模型拿來當 Tab 補全，或是選了參數量太大的模型（例如 32B）。Tab 補全務必選用專門針對 FIM 訓練的輕量級 `-base` 模型（如 `qwen2.5-coder:1.5b-base` 或 `3b-base`），延遲就能壓在 200 到 400 毫秒以內，且不會出現多餘的聊天廢話。

### Q5：已經裝了 Cursor 或 GitHub Copilot，還有必要裝 Continue.dev 嗎？

許多資深開發者會採取「雙軌並行」策略：處理公開開源專案或個人副業時使用商業工具；一旦切換到簽有嚴格保密協議（NDA）的客戶專案或公司機密模組時，就停用雲端外掛，改由 Continue.dev 搭配本機 Ollama 接手。這樣既兼顧效率，又能百分之百守住合約與資安底線。