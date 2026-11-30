---
title: "Google Agent Development Kit（ADK）官方開源框架教學：用 Python 打造工具呼叫與多代理協作系統實戰"
source: "https://www.aiposthub.com/google-agent-development-kit-adk-official-guide-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-11-26
description: "想用 Python 寫出穩定可控的多代理 AI 系統？完整解析 Google 官方開源框架 Agent Development Kit（ADK），從 pip 安裝、工具呼叫、Sequential/Parallel 協作到 adk web 視覺化除錯一次上手。"
tags:
  - "clippings"
status: "inbox"
---
過去一年，許多開發者用「單一大型提示詞＋幾個外掛工具」寫 AI Agent 時，很快就會撞上一堵牆：當任務步驟超過五步、需要呼叫十幾個 API 時，單一模型開始頻繁失憶、胡亂呼叫工具，或是卡在無窮迴圈裡燒光 Token。更頭痛的是，出了錯根本不知道是哪一步推理壞掉，只能對著終端機裡的長串 log 乾瞪眼。

為了解決這類工程痛點，Google 正式開源了內部用於建構生產級代理系統的開發框架——**Agent Development Kit（ADK）** 。它與許多主打低程式碼拖拉的玩具框架不同，ADK 是一個 **Code-first（程式碼優先）** 的 Python 框架（`google-adk`），強調像寫傳統軟體一樣，用模組化、可測試、可版控的方式來編排 AI 代理。

雖然 ADK 對 Gemini 模型與 Google Cloud Vertex AI 做了深度最佳化，但框架本身保持模型中立與部署中立，並原生支援 **Model Context Protocol（MCP）** 、自訂 Python 函式與多種確定性工作流引擎（Sequential、Loop、Parallel）。更貼心的是，它內建了 `adk web` 視覺化除錯介面，讓你能在瀏覽器清楚看見每個代理的思考軌跡與狀態傳遞。

如果你正在尋找一套能從本機原型一路無痛部署到正式環境的 Python 多代理框架，這篇實戰指南將帶你從零搭起第一個具備分工能力的多代理團隊。

![Google Agent Development Kit（ADK）官方開源框架教學：用 Python 打造工具呼叫與多代理協作系統實戰](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/official-tutorials-40-20261125-cover-23.png)

Google ADK 教學 官方教學與資源參考（來源：https://google.github.io/adk-docs/）

## 為什麼選擇 Google ADK？與傳統 Agent 框架的核心差異

市面上已有 LangGraph、CrewAI、AutoGen 等多代理工具，Google ADK 的切入點在於「 **把確定性控制權還給工程師，同時保留 LLM 的靈活推理** 」。

傳統單純依賴提示詞讓模型自己決定下一步的作法，在商業流程中往往過於不可控。ADK 將代理架構拆分為兩大類：負責語意理解與決策的 `LlmAgent`（或簡稱 `Agent`），以及負責固定流程編排的 `Workflow Agents`。工程師可以明確規定「步驟 A 和 B 平行執行，完成後再交給步驟 C 審查，不通過就打回重寫」，而不必賭模型會不會忘記規則。

| 核心特性 | Google ADK 設計方式 | 解決的開發痛點 |
| --- | --- | --- |
| **階層式多代理（Hierarchical）** | 支援 Root Agent 管理多個 Sub-agents | 避免單一 Prompt 塞滿十幾個工具導致混淆 |
| **混合工作流引擎** | 內建 `SequentialAgent`、`ParallelAgent`、`LoopAgent` | 兼顧固定 SOP 順序與動態 LLM 決策 |
| **共享會話狀態（Session State）** | 透過 `{key?}` 模板語法在代理間傳遞資料 | 省去手動拼接冗長上下文的麻煩 |
| **工具與 MCP 原生整合** | 支援 Python 函式、Google Search、OpenAPI 與 MCP Server | 輕鬆接通外部資料庫、GitHub 或企業內部系統 |
| **開箱即用除錯 UI** | 一行 `adk web` 啟動本地追蹤面板 | 即時檢視每個代理的輸入、輸出與工具呼叫耗時 |

## 環境準備與專案結構：5 分鐘安裝 google-adk

Google ADK 需要 **Python 3.11 或以上版本** 。建議先建立獨立的虛擬環境，再透過 `pip` 安裝官方套件：

```bash
# 1. 建立並啟動虛擬環境
python3 -m venv .venv
source .venv/bin/activate  # Windows 請改用 .venv\Scripts\activate

# 2. 安裝 Google ADK
pip install google-adk
```

ADK 採用約定優於配置（Convention over Configuration）的資料夾結構，讓 CLI 工具能自動掃描並載入你的代理。請建立如下的專案目錄：

```
my_adk_project/
└── support_team/
    ├── __init__.py
    ├── .env
    └── agent.py
```

在 `support_team/.env` 中填入你的 Gemini API Key（可透過 Google AI Studio 免費申請）：

```
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY="你的_GEMINI_API_KEY"
```

同時在 `support_team/__init__.py` 中加入 `from . import agent`，確保套件能被正確匯入。

## 實戰一：用 Python 函式打造具備工具呼叫能力的 Agent

在 ADK 中，把任何一個 Python 函式變成 AI 可呼叫的工具（Tool），不需要寫繁瑣的 JSON Schema——框架會自動讀取你的 **Type Hints（型別註解）** 與 **Docstring（文件字串）** 來告訴模型這個工具的用途與參數格式。

以下我們在 `support_team/agent.py` 建立一個能查詢模擬訂單狀態的客服代理：

```python
from google.adk.agents import Agent

def check_order_status(order_id: str) -> dict:
    """查詢客戶訂單的目前配送狀態與預計送達時間。

    Args:
        order_id: 訂單編號，例如 ORD-2026-001。
    """
    mock_db = {
        "ORD-2026-001": {"status": "已出貨", "carrier": "黑貓宅急便", "eta": "明天中午前"},
        "ORD-2026-002": {"status": "撿貨中", "carrier": "尚未指派", "eta": "2 個工作天內"},
    }
    result = mock_db.get(order_id.upper())
    if not result:
        return {"error": f"查無訂單編號 {order_id}，請確認格式是否正確。"}
    return result

root_agent = Agent(
    name="customer_service_agent",
    model="gemini-2.5-flash",
    description="處理客戶訂單進度查詢的專屬客服代理。",
    instruction=(
        "你是親切且精準的台灣電商客服專員。當使用者詢問訂單進度時，"
        "務必先呼叫 check_order_status 工具查詢真實狀態，再以繁體中文清楚回覆。"
        "若使用者未提供訂單編號，請禮貌引導對方提供。"
    ),
    tools=[check_order_status],
)
```

寫完後不需要額外寫 Flask 或 FastAPI 伺服器，只要在 `my_adk_project/` 根目錄執行：

```bash
adk web
```

終端機就會啟動一個本地 Web 伺服器（預設通常在 `http://localhost:8000`）。打開瀏覽器選擇 `support_team`，輸入「幫我查一下 ORD-2026-001 寄到哪了」，你不僅能看到 AI 的回覆，還能點開左側的 Event 追蹤紀錄，清楚看見模型何時觸發了 `check_order_status`、傳入什麼參數以及工具回傳了什麼 JSON。

## 實戰二：多代理協作模式（Sequential、Parallel 與 Loop）

當業務邏輯變複雜時，ADK 提供了三種強大的內建工作流編排器，讓不同專長的子代理（Sub-agents）像流水線一樣合作，並透過 `output_key` 將結果存入共享狀態供下一棒讀取：

1. **SequentialAgent（循序管線）** ：嚴格按照陣列順序執行。例如「研究員代理」先查資料並把結果存為 `research_notes`，接著「寫作代理」在指令中使用 `{research_notes}` 讀取內容並寫成報告。
2. **ParallelAgent（平行處理）** ：同時派發多個互不依賴的任務。例如同時啟動「財報分析代理」、「新聞輿情代理」與「競品比較代理」，將總等待時間壓縮到最慢那一個代理的耗時。
3. **LoopAgent（迴圈審查）** ：打造經典的「生成者—審查者（Writer-Critic）」自我修正迴圈，設定 `max_iterations` 上限，直到審查代理確認品質過關或呼叫結束工具為止。

以下示範如何用 `SequentialAgent` 串聯兩個專職代理：

```python
from google.adk.agents import Agent, SequentialAgent

planner_agent = Agent(
    name="topic_planner",
    model="gemini-2.5-flash",
    instruction="根據使用者主題，列出 3 個技術部落格大綱重點，精簡條列即可。",
    output_key="article_outline",  # 將輸出自動寫入共享狀態
)

writer_agent = Agent(
    name="tech_writer",
    model="gemini-2.5-pro",
    instruction=(
        "請嚴格依據以下大綱：\n{article_outline}\n"
        "撰寫一段約 200 字、具備工程師實務視角的繁體中文導言。"
    ),
)

# 循序執行：先規劃大綱，再由寫手接手
root_agent = SequentialAgent(
    name="blog_pipeline",
    sub_agents=[planner_agent, writer_agent],
)
```

除了在開發階段用 `adk web` 或終端機 `adk run support_team` 測試外，ADK 也內建評估（Evaluation）指令與容器化打包指引，方便團隊直接部署至 Google Cloud Run 或 Vertex AI Agent Engine。

延伸閱讀： [Google Antigravity Python SDK 實戰開發指南：用程式碼打造自訂多代理、結構化輸出與混合本機模型管線](https://www.aiposthub.com/google-antigravity-python-sdk-custom-agents-tutorial-2026/)

延伸閱讀： [yocontra/pulsar 多代理 MCP 匯流排教學：讓不同 AI 程式代理在同一台電腦互相發現並協作](https://www.aiposthub.com/yocontra-pulsar-multi-agent-mcp-bus-tutorial/)

## 常見問題（FAQ）

### Q1：Google ADK 是免費開源的嗎？支援非 Gemini 的模型嗎？

是的，Google ADK（`google/adk-python`）採用開源授權（Apache 2.0），框架本身完全免費。雖然它對 Gemini 與 Vertex AI 提供最完整的開箱支援，但設計上保持模型中立，開發者也能透過 LiteLLM 等整合介面串接 OpenAI、Anthropic Claude 或本機運行的 Ollama 模型。

### Q2：ADK 跟 Google 另一個工具「Vertex AI Agent Builder」有什麼差別？

兩者面向的使用者不同。Vertex AI Agent Builder 主打雲端控制台上的低程式碼／無程式碼視覺化設定，適合快速串接企業知識庫做 RAG 客服；而 **ADK** 則是純程式碼優先（Code-first）的 Python 開發框架，適合需要高度客製化邏輯、複雜多代理協作、Git 版控與 CI/CD 測試的軟體工程團隊。

### Q3：我的工具想要串接既有的 MCP Server，ADK 支援嗎？

支援。Google ADK 原生提供 MCP（Model Context Protocol）整合工具組，你可以直接指向本地端 stdio 或遠端 SSE 的 MCP Server，ADK 會自動探索該伺服器暴露的工具清單並掛載給指定的 `Agent` 使用，不必重複手寫 API 介接程式碼。

### Q4：開發時一定要連上 Google Cloud 付費帳號才能跑 ADK 嗎？

不需要。只要在 `.env` 設定 `GOOGLE_GENAI_USE_VERTEXAI=FALSE` 並填入從 Google AI Studio 免費取得的 `GOOGLE_API_KEY`，就能在本機完整執行多代理系統與 `adk web` 除錯面板，直到準備大規模上線時再考慮切換至 Vertex AI。

## 結語

Google Agent Development Kit（ADK）補齊了 Python AI 工程化開發最缺的一塊拼圖：它不再強迫工程師用脆弱的自然語言去控制複雜流程，而是用 `SequentialAgent`、`ParallelAgent` 與明確的共享狀態管理，讓多代理系統真正具備軟體工程的可預測性與可維護性。搭配一行啟動的 `adk web` 視覺化追蹤工具，無論你是要打造自動化研究助理還是企業內部流程機器人，ADK 都非常值得作為下一個 Python 代理專案的起點。