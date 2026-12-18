---
title: "Anthropic《Building Effective Agents》官方工程聖經解析：Workflow vs Agent 怎麼選？5 大高可靠度設計模式"
source: "https://www.aiposthub.com/anthropic-building-effective-agents-engineering-guide-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-11-30
description: "想打造 AI Agent 卻總是陷入成本失控與無限迴圈？本文深度解析 Anthropic 官方工程指南《Building Effective Agents》，釐清 Workflow 與 Agent 的本質差異、5 大高可靠度設計模式，以及決定成敗的 ACI 工具介面設計法則。"
tags:
  - "clippings"
status: processed
---
過去一年，「AI Agent（人工智慧代理）」成了所有技術簡報裡最燙手的關鍵字。許多團隊一接到自動化需求，第一反應就是直接套用厚重的開源多代理框架，一口氣設定好「研究員 Agent、工程師 Agent、審查員 Agent」三個角色讓它們自由對話。結果系統上線一跑，不是在無意義的互誇中燒光幾十美元 Token，就是因為某個步驟理解偏差，一路把錯的結果執行到底。

針對業界這種「過度設計（Over-engineering）」的通病，Anthropic 工程團隊在研究數十個真實企業生產環境案例後，發表了一篇被矽谷開發者奉為必讀聖經的技術長文：《Building Effective Agents》（打造高效率 AI 代理）。文章開門見山給出一個反直覺卻極為務實的結論： **最成功的團隊，往往不是用了最複雜框架的團隊，而是用最簡單、可組合（Composable）模式解決問題的團隊。**

![Anthropic《Building Effective Agents》官方工程聖經解析：Workflow vs Agent 怎麼選？5 大高可靠度設計模式](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/exec-a7e72536-59b4-4866-b7b0-86c314e53046.png)

Anthropic《Building Effective Agents》官方工程聖經解析：Workflow vs Agent 怎麼選？5 大高可靠度設計模式 官方封面與實作視覺參考

## 第一課：別再混為一談！Workflow 與 Agent 的本質差異

Anthropic 在指南中首先為業界釐清了兩個常被混用的名詞——工作流（Workflows）與代理（Agents）。兩者的核心差異不在於模型有多強，而在於 **「誰掌握控制權（Control Flow）」** ：

| 架構類型 | 核心定義 | 適用情境 | 優點與風險 |
| --- | --- | --- | --- |
| **Workflows（工作流）** | 透過預先寫死的程式碼路徑，依序協調 LLM 與外部工具執行任務 | 步驟明確、可預測性要求高（例如：客服分類→查訂單→套模板回覆） | 延遲低、成本可控、除錯容易；缺乏面對未知突發狀況的彈性 |
| **Agents（自主代理）** | 由 LLM 自己動態決定下一步要執行什麼動作、呼叫哪些工具，直到判斷任務完成 | 步驟數量無法事先寫死、需要根據環境回饋即時調整策略（例如：跨檔修 Bug） | 能處理開放式複雜問題；但成本與延遲較高，必須嚴格設計沙箱與終止條件 |

官方給出一條黃金選型鐵則： **如果一個單純的 LLM 呼叫加上 RAG 檢索就能解決問題，就不要做成 Workflow；如果一個可預測的 Workflow 就能穩定交付，就絕對不要硬做成自主 Agent。**

延伸閱讀： [告別盲目 Prompt！Claude 官方解析 4 種「迴圈設計」與 2026 Agentic AI 開發新趨勢](https://www.aiposthub.com/claude-code-loops-design-patterns-agentic-ai-2026/)

## 企業最常用的 5 大高可靠度 Workflow 設計模式

在介紹自主 Agent 之前，Anthropic《Building Effective Agents》整理了五種常見工作流模式。團隊可依任務需求選用、組合，並透過評測確認效果：

### 1\. Prompt Chaining（提示詞串接）

把一個大任務拆解成一連串固定順序的小步驟，前一步的輸出就是下一步的輸入，並在中間穿插程式檢查點（Gates）。 - **適用場景** ：先請模型生成行銷大綱 → 用程式檢查是否包含指定關鍵字 → 再把大綱交給下一個提示詞擴寫成完整長文。拆分任務可能改善表現，但會增加延遲，應以測試比較結果。

### 2\. Routing（智慧路由）

先用一個輕量級分類模型判斷使用者的問題類型，再把請求導向各自專屬的提示詞模板或不同等級的模型處理。 - **適用場景** ：簡單常見問題（如查詢退貨地址）直接交給便宜快速的輕量模型回覆；遇到複雜的帳務糾紛或技術故障，才路由給高階推理模型或轉接真人客服。

### 3\. Parallelization（平行化處理）

把任務拆成互不相依的子項目同時丟給模型執行，最後再彙整結果。官方指出這有兩種實用變體： - **Sectioning（分段平行）** ：例如一邊讓模型回答用戶問題，另一邊同時跑一個安全審查模型檢查內容是否違規，總延遲取決於最慢的那一條，大幅提升反應速度。 - **Voting（多數決投票）** ：針對程式碼漏洞審查或高風險判斷，同時讓模型跑 3 次獨立推理，全部一致或過半數同意才放行。

### 4\. Orchestrator-Workers（協調者與執行者）

由一個中央「協調者」模型動態分析當前複雜任務需要拆成哪幾個子任務（數量無法事先寫死），分派給多個「執行者」平行處理後，再由協調者統一整合。這與第 3 點的差別在於： **子任務不是事前固定寫死的，而是根據每次輸入即時拆解的** （非常適合跨多檔案的程式碼修改或深度市場調研）。

### 5\. Evaluator-Optimizer（評估與優化迴圈）

一個模型負責生成初稿（Generator），另一個模型負責依據明確標準挑毛病並給出修改建議（Evaluator），兩者來回迭代直到通過標準為止。只要你的任務「人類能明確寫出好壞標準」，這個雙模型迴圈通常能產出驚人品質的翻譯、文案或程式碼。

延伸閱讀： [Google Antigravity Orchestrator 協調器深度實戰：自訂 Planner／Executor 跨模型混搭（Gemini 4＋Claude 5.5）、三種黃金配置與 AI PM 工作流全解析](https://www.aiposthub.com/antigravity-orchestrator-custom-planner-executor-ai-pm-guide-2026/)

## 決定 Agent 成敗的隱藏關鍵：Agent-Computer Interface（ACI）

當你的問題真的複雜到需要啟用自主 **Agent** （讓模型進入「思考 → 呼叫工具 → 觀察環境回饋 → 修正行動」的動態迴圈）時，Anthropic 工程團隊分享了一個最常被忽略的實戰秘訣： **花在設計工具介面（ACI）的時間，應該要跟設計人類操作介面（UI）一樣多。**

許多工程師之所以覺得 Agent 很笨，往往是因為給模型的工具說明太敷衍： - **寫清楚文件與邊界** ：給工具的 `description` 與參數定義要像寫給新進實習生的操作手冊，明確舉例正確參數格式（例如路徑必須用絕對路徑還是相對路徑？日期是 `YYYY-MM-DD` 還是時間戳？）。 - **回傳對模型友善的錯誤訊息** ：當工具執行失敗時，不要只回傳冷冰冰的 `Error 500`，而是回傳「`找不到檔案 /src/app.py，請先呼叫 list_files 確認正確目錄`」，讓代理能立刻看懂並自我修正。 - **防呆設計（Poka-yoke）** ：在設計工具參數時，主動消除模型容易犯錯的空間。例如讓代理直接傳入完整的絕對路徑，就比讓它自己處理複雜的相對路徑跳轉穩定得多。

延伸閱讀： [Anthropic《Claude Code in Action》官方實戰課教學：終端機跨檔重構、自動化測試與 GitHub PR 協作流程](https://www.aiposthub.com/anthropic-claude-code-in-action-official-course-20261125/)

## 常見問題（FAQ）

### Q1：Anthropic 官方推薦使用哪一套開源 Agent 框架（例如 LangChain、AutoGen 或 CrewAI）？

Anthropic 在這篇指南中的立場非常明確： **建議優先直接呼叫原生 LLM API 實作上述模式** 。很多時候整個核心迴圈只需要幾十行乾淨的 Python 程式碼就能寫完。如果你選擇使用第三方框架，務必確保你完全看懂框架底層送給模型的真實 Prompt 與工具格式，不要讓過度封裝的黑盒子掩蓋了除錯線索。

### Q2：自主 Agent 進入無限迴圈一直燒錢怎麼辦？

在架構設計上必須加入強制煞車機制：包含設定 **最大執行步數上限（Max Iterations / Max Turns）** 、單次任務的 **Token 預算天花板** ，以及在關鍵高風險操作前加入人類確認（Human-in-the-loop）中斷點。

### Q3：如果我們團隊想把既有的單一問答機器人升級成 Workflow，第一步該做什麼？

先從 **Routing（路由）** 或 **Prompt Chaining（串接）** 開始。檢視你目前最長的 System Prompt，只要發現裡面塞滿了「如果使用者問 A 就做 X、問 B 就做 Y」的複雜條件，就代表該把它拆成一個分類器加兩三個獨立專精的小提示詞了。

### Q4：這份工程指南適合非工程師的產品經理（PM）閱讀嗎？

非常適合。雖然是工程部落格文章，但整篇幾乎沒有艱深的數學或框架代碼，而是用清晰的功能方塊圖講解「什麼樣的業務問題該用哪種結構」。PM 讀懂 Workflow 與 Agent 的邊界後，在規劃 AI 產品規格時就不會開出「又貴又不穩」的過度需求。

## 結語

打造可靠的 AI 應用，應先釐清需求，再選擇足以解決問題的簡單方法。Anthropic《Building Effective Agents》介紹五種可組合的工作流模式與 ACI 工具設計原則；需要自主探索時，再評估 Agent 的彈性、成本與風險，並以實際測試驗證成效。

## 資料來源

- Anthropic 官方工程部落格（Building Effective Agents）： [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents?ref=aiposthub.com)
- Anthropic 官方 Cookbook 實作範例倉庫： [https://github.com/anthropics/anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook?ref=aiposthub.com)