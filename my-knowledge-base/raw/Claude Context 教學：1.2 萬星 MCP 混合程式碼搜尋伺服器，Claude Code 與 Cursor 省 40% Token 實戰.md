---
title: "Claude Context 教學：1.2 萬星 MCP 混合程式碼搜尋伺服器，Claude Code 與 Cursor 省 40% Token 實戰"
source: "https://www.aiposthub.com/zilliztech-claude-context-mcp-code-search-12k/"
author:
  - "[[Philo]]"
published: 2026-11-23
created: 2026-11-24
description: "Zilliz 開源的 Claude Context 在 GitHub 突破 1.2 萬星，透過 BM25 與向量混合檢索加上 AST 語法樹切片，讓 Claude Code 與 Cursor 精準搜尋百萬行程式碼並減少約 40% Token 消耗。"
tags:
  - "clippings"
status: processed
---
打開 Claude Code 或 Cursor 準備重構大型專案，最怕看到 AI 一邊 `grep` 一邊把整包資料夾塞進對話視窗。

不到五分鐘，上下文視窗就快見底，帳單上的 Token 消耗卻像計程表一樣狂跳，回答品質還因為雜訊過多而開始走樣。

由向量資料庫廠商 Zilliz 開源的 **Claude Context** （`zilliztech/claude-context`），目前在 GitHub 已累積 **12,721 顆星** 並採用 MIT 授權。

它把整座程式碼庫預先切塊並存進向量資料庫，讓 AI 寫程式代理透過 MCP 協定直接抓取最相關的函式片段，實測在同等檢索品質下可減少約 **40% 的 Token 用量** 。

![zilliztech/claude-context GitHub 專案封面圖：支援 Claude Code 與 Cursor 的混合程式碼搜尋 MCP 伺服器](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/zilliztech-claude-context-mcp-code-search-12k-official.png)

Zilliz 開源的 Claude Context 支援 BM25 與向量混合檢索，幫助 AI 寫程式代理省下約 40% Token。 圖片來源： [GitHub / zilliztech/claude-context](https://github.com/zilliztech/claude-context?ref=aiposthub.com) 。

## 為什麼 AI 寫程式總在無止境掃描資料夾？

多數終端機寫程式代理在接手陌生專案時，習慣用多輪指令翻找檔案，先列出目錄結構，再逐一讀取疑似相關的原始碼。

這種做法在幾千行的小專案還算夠用，一旦遇到跨數十個微服務或百萬行等級的程式碼庫，代理就會反覆讀取大量無關檔案。

不僅回覆速度變慢，對話脈絡也很容易被冗長原始碼擠爆，導致模型在後續修改時開始遺忘早期需求或改壞相依介面。

Claude Context 的解法不是硬塞全文，而是把語意搜尋與關鍵字搜尋做成標準化的 **Model Context Protocol（MCP）** 工具。

當你用自然語言問「找出處理使用者驗證的函式」，代理只需呼叫一次 `search_code` 就能拿到精準行號與程式碼片段，省去多輪摸索。

根據官方在受控環境下的評測結果，在維持相同檢索品質的前提下，掛載 Claude Context MCP 約可省下 **40% 的 Token 消耗** 。

這在上下文長度有限的大型專案裡特別關鍵，因為模型能把寶貴的記憶空間留給真正需要修改的函式與架構推論。

## 核心架構拆解：AST 切片、Merkle Tree 與混合檢索

Claude Context 整個專案以 TypeScript 開發，是一個包含核心引擎、MCP 伺服器與 VS Code 擴充套件的 Monorepo。

其中 `@zilliz/claude-context-core` 負責底層索引與檢索邏輯，`@zilliz/claude-context-mcp` 則對外暴露給各家 AI 用戶端連線。

它在底層結合了四個關鍵設計，確保搜尋既準確，又不會每次改幾行碼就重新索引整座專案：

| 核心模組 | 採用技術 | 解決的開發痛點 |
| --- | --- | --- |
| **智慧切片** | AST 抽象語法樹（含 LangChain 字元切片備援） | 避免把完整函式或類別從中間腰斬，保留完整語意邊界 |
| **混合檢索** | BM25 關鍵字 + Dense 稠密向量 | 同時兼顧精確變數名稱比對與自然語言語意理解 |
| **增量索引** | Merkle Tree 雜湊樹比對 | 只針對異動過的檔案重新計算嵌入向量，節省時間與費用 |
| **儲存後端** | Milvus / Zilliz Cloud | 支援百萬行等級大型專案的低延遲向量檢索與擴展 |

在嵌入模型（Embedding Provider）選擇上，官方文件明確支援 **OpenAI** 、 **VoyageAI** 、 **Ollama** 與 **Gemini** 四種路線。

例如使用 OpenAI 的 `text-embedding-3-small` 或 `text-embedding-3-large`，或是針對程式碼最佳化的 VoyageAI `voyage-code-3` 模型。

如果公司規定程式碼不能傳上外部雲端，只要在內網搭配本地端的 **Ollama** 與自架開源 **Milvus** ，就能把整套檢索流程留在本地跑完。

目前語法解析與索引支援的語言相當廣泛，涵蓋 TypeScript、JavaScript、Python、Java、C++、C#、Go、Rust、PHP、Ruby、Swift、Kotlin、Scala 與 Markdown。

延伸閱讀： [Bumblebee 是什麼？Perplexity AI 最新開源唯讀 MCP 與供應鏈安全掃描器實戰：一行 Go 指令防堵 API Key 外洩與惡意套件](https://www.aiposthub.com/perplexity-bumblebee-mcp-supply-chain-security-scanner/)

## 十分鐘安裝實戰：串接 Claude Code 與 Cursor

在系統需求方面，本機只要先備妥 **Node.js 20.0.0 以上版本** （開發環境建議 Node.js 20.x、22.x 或 24.x 與 `pnpm`），再準備好向量資料庫位址與嵌入模型金鑰即可。

以 **Claude Code** 為例，終端機只需執行一行 `claude mcp add` 指令就能直接掛載 `@zilliz/claude-context-mcp@latest`：

```bash
claude mcp add claude-context \
  -e OPENAI_API_KEY=sk-your-openai-api-key \
  -e MILVUS_ADDRESS=your-zilliz-cloud-public-endpoint \
  -e MILVUS_TOKEN=your-zilliz-cloud-api-key \
  -- npx @zilliz/claude-context-mcp@latest
```

如果你平常主力是 **Cursor** ，則打開全域 `~/.cursor/mcp.json`（或單一專案資料夾底下的 `.cursor/mcp.json`）加入以下設定：

```json
{
  "mcpServers": {
    "claude-context": {
      "command": "npx",
      "args": ["-y", "@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "your-openai-api-key",
        "MILVUS_ADDRESS": "your-zilliz-cloud-public-endpoint",
        "MILVUS_TOKEN": "your-zilliz-cloud-api-key"
      }
    }
  }
}
```

設定完成後，官方 README 也為 **OpenAI Codex CLI** （`~/.codex/config.toml`）、 **Gemini CLI** （`~/.gemini/settings.json`）、 **Qwen Code** （`~/.qwen/settings.json`）、 **Windsurf** 、 **Void** 與 **Claude Desktop** 提供了對應設定檔寫法。

進到專案目錄啟動 Claude Code 後，整個日常操作流程只有四個步驟：

1. **建立索引** ：直接輸入自然語言指令「`Index this codebase`」，代理會呼叫 `index_codebase` 工具在背景切片並寫入向量庫。
2. **查詢進度** ：輸入「`Check the indexing status`」，代理透過 `get_indexing_status` 回報目前索引百分比或完成狀態。
3. **語意搜尋** ：索引完成後，直接下達「`Find functions that handle user authentication`」，即可透過 `search_code` 取得相關檔案路徑、行號與分數。
4. **清除重建** ：若需要徹底重置某個專案的索引資料，可讓代理呼叫 `clear_index` 工具清空對應集合。

若你不想透過 MCP，也能在 VS Code 擴充商店搜尋「 **Semantic Code Search** 」（`zilliz.semanticcodesearch`）直接在編輯器側欄進行語意搜尋與跳轉。

此外，開發團隊若想將這套檢索能力整合進自家 AI 應用，也可以直接安裝 `@zilliz/claude-context-core`，在 TypeScript 中初始化 `OpenAIEmbedding`、`MilvusVectorDatabase` 與 `Context` 物件來呼叫 `indexCodebase` 與 `semanticSearch`。

### 四大內建 MCP 工具的實際分工

掛載 `@zilliz/claude-context-mcp` 後，AI 代理總共會取得四個核心工具，分別對應程式碼庫生命週期的不同階段：

- **`index_codebase`** ：掃描指定專案目錄，透過 AST 語法樹切分函式與類別後，同步建立 BM25 關鍵字索引與稠密向量索引。
- **`search_code`** ：接收自然語言查詢，在向量資料庫執行混合檢索並依相關性排序，只把最關鍵的檔案路徑、行號範圍與程式碼片段回傳給模型。
- **`get_indexing_status`** ：大型 Monorepo 建立索引可能需要數分鐘，代理可透過這個工具查詢目前處理百分比與完成狀態，避免重複觸發索引。
- **`clear_index`** ：當專案大幅更換分支或切換嵌入模型時，用來徹底清除特定目錄的舊索引資料，確保檢索結果不會殘留過時程式碼。

透過這四個工具的分工，工程師在日常開發時幾乎不需要手動打開任何資料庫管理介面，全程用自然語言就能完成索引維護與跨檔案查詢。

延伸閱讀： [Google 開源 stitch-skills 與 modern-web-guidance：用 SKILL.md 終結 AI 寫出過時前端碼的痛點](https://www.aiposthub.com/stitch-skills-modern-web-guidance-agent-skill-md/)

## 雲端託管 vs. 全本地離線：兩種部署組合怎麼選？

對於台灣不同規模的軟體團隊來說，選擇雲端方案還是全地端架構，主要取決於程式碼機敏程度與維運人力。

| 評估維度 | 雲端快速起步（Zilliz Cloud + OpenAI / VoyageAI） | 全地端隱私方案（自架 Milvus + Ollama） |
| --- | --- | --- |
| **建置時間** | 約 5 分鐘，申請 API Key 即可連線 | 需自架 Milvus 容器並拉取本地嵌入模型 |
| **資料隱私性** | 程式碼片段與向量會傳送至外部雲端服務 | 原始碼與向量全程留在企業內網或本機 |
| **檢索與切片品質** | 雲端專用嵌入模型（如 `voyage-code-3`）語意精準度高 | 視本地硬體能跑的嵌入模型規格而定 |
| **長期成本結構** | 依 Embedding 用量與雲端資料庫規格計費 | 僅消耗本地硬體算力與電費，無外部 API 帳單 |

如果是一般開源專案或個人接案作品，先用 Zilliz Cloud 免費額度搭配 OpenAI API 最省事。

但若是金融業、醫療系統或半導體廠內網專案，全地端 Milvus 加上 Ollama 才是符合資安稽核的安全解法。

## 台灣工程師導入前該注意的四個實務細節

第一， **忽略規則（Ignore Rules）一定要先檢查** ：大型專案常有 `node_modules`、編譯產物 `dist/`、測試假資料或龐大日誌檔。

如果沒在設定中排除這些目錄，第一次跑 `index_codebase` 不僅會拖慢速度，還會白白消耗大量嵌入模型額度。

第二， **Embedding API 與主模型費用要分開看** ：Claude Context 幫你省下的是主模型（如 Claude）約 40% 的對話視窗 Token，但建立索引時仍會呼叫嵌入模型 API。

好在受惠於 Merkle Tree 增量更新機制，後續每次寫完程式只會針對改動過的檔案重新嵌入，長期增量成本相當低。

第三， **注意 CLI 啟動逾時設定** ：部分工具（如 Codex CLI）預設 MCP 啟動逾時為 10 秒，官方建議在 `config.toml` 將 `startup_timeout_ms` 調高至 `20000`，避免 `npx` 初次下載套件時連線中斷。

第四， **混合檢索是輔助定位，不是取代架構理解** ：它能精準幫 AI 找到散落各處的函式定義與呼叫點，但涉及跨模組重構時，仍建議要求代理先列出修改計畫再動手寫碼。

### 什麼情境最適合立刻導入 Claude Context？

如果你的團隊正處於接手遺留大型專案（Legacy Codebase）、或是新進工程師需要快速熟悉數十萬行微服務架構的階段，Claude Context 的效益最明顯。

只要建立好一次索引，新成員就能直接在 Cursor 或 Claude Code 用中文或英文提問「訂單結帳失敗時的退款補償邏輯寫在哪裡」，幾秒內直接跳到核心檔案，大幅縮短閱讀與交接成本。

延伸閱讀： [RAGFlow 教學與深度文件理解懶人包：GitHub 破 4 萬星開源 RAG 引擎解決 PDF 表格切碎痛點](https://www.aiposthub.com/ragflow-deep-document-understanding-open-source-rag/)

## 常見問題（FAQ）

### Q1: Claude Context 支援哪些 AI 寫程式工具？

根據官方 README，除了 Claude Code 與 Claude Desktop，還提供 Cursor、VS Code、Windsurf、Void、OpenAI Codex CLI、Gemini CLI 與 Qwen Code 的完整 MCP 設定範例。

### Q2: 一定要付費購買 Zilliz Cloud 或 OpenAI API 嗎？

不一定。Zilliz Cloud 提供免費入門額度；若希望完全免費或離線運作，向量資料庫可換成自架開源 Milvus，嵌入模型也能改接本地端的 Ollama。

### Q3: 每次修改程式碼都要全部重新索引嗎？

不用。Claude Context 採用 Merkle Tree 追蹤檔案雜湊差異，後續更新只會針對有變動的檔案重新切片與建立向量，大幅縮短等待時間。

### Q4: 混合檢索（BM25 + 向量）比純向量搜尋好在哪裡？

寫程式常需要精確對上函式名稱、錯誤代碼或設定鍵值，純向量容易漏掉字面完全相符的符號；結合 BM25 關鍵字後，既能聽懂自然語言提問，也能抓準特定識別字。