---
title: "DeepEval 是什麼？開源 LLM 單元測試框架教學：把 RAG 忠實度、幻覺率與 Agent 任務成功率寫進 CI/CD 自動把關"
source: "https://www.aiposthub.com/deepeval-open-source-llm-unit-testing-guide-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "DeepEval 被譽為 LLM 界的 Pytest，開源內建 14+ 種量化評測指標。本文教你用 Python 撰寫 RAG 忠實度與 Agent 單元測試，並串接 Ollama 與 GitHub Actions CI/CD 自動把關。"
tags:
  - "clippings"
status: "inbox"
---
在成熟的軟體工程流程裡，任何一筆沒通過單元測試（Unit Test）的程式碼修改，都不可能被合併進主分支；但輪到開發 AI 應用時，許多團隊卻退回最原始的「玄學驗收」——工程師改完系統提示詞（System Prompt）或換了新的模型版本後，自己在聊天視窗手動丟五個問題，看畫面輸出好像順眼就按下部署。這種憑感覺上線的作法，往往在隔天就被客訴打臉：修好了一個退貨規則的問答，卻害另一個結帳流程的 AI 代理開始亂呼叫工具。

為了解決 AI 應用「改一行 Prompt 就怕整站壞掉」的痛點，開源專案 **DeepEval** （`confident-ai/deepeval`）提出了一個讓所有工程師瞬間有感的定位： **「LLM 界的 Pytest」** 。它將原本抽象模糊的語言模型品質評估，轉化成可寫進程式碼、可設定及格門檻（Threshold）、可執行 `assert_test` 斷言的自動化單元測試。

這篇文章將帶你徹底搞懂 DeepEval 的核心設計、內建 14 種以上指標的實戰選用策略、如何零 API 費用串接本地 Ollama 當評測裁判，以及最關鍵的 GitHub Actions CI/CD 自動化把關設定，讓你的 RAG 知識庫與 AI Agent 真正具備工業級的品質防線。

![DeepEval 是什麼？開源 LLM 單元測試框架教學：把 RAG 忠實度、幻覺率與 Agent 任務成功率寫進 CI/CD 自動把關](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-17.png)

DeepEval 官方視覺與技術參考（來源：https://github.com/confident-ai/deepeval）

![](https://www.youtube.com/watch?v=CgAcMP7LbbM)

官方影片與實作參考。

## 為什麼傳統軟體測試測不出 LLM 的致命缺陷？

傳統的單元測試依賴「確定性比對」，例如呼叫 `calculate_tax(1000)`，只要斷言回傳值 `== 50` 就算通過。然而大型語言模型的輸出天生具備多樣性與非確定性：針對同一個問題「請問台灣地區滿多少免運？」，模型回答「單筆訂單滿新台幣 1,000 元即可免運費」與「只要消費達 1,000 元以上就免收運費」在語意上完全正確，但字面完全不同，傳統的字串比對（Exact Match）或正則表達式在這裡幾乎派不上用場。

更棘手的是，企業級 AI 應用的錯誤往往藏在「看起來很流暢、但內容完全不忠於事實」的回答裡。舉例來說，RAG 客服系統撈到了公司的保固條款，模型卻順手把訓練資料裡看過的他牌條款混在一起回答，語氣專業得連人工抽查都容易漏看。

DeepEval 解決這件事的核心機制是 **G-Eval 與模組化 LLM-as-a-Judge 評分管線** ：它不會只叫裁判模型隨便打一個 1 到 10 分，而是先把待測回答拆解成獨立的事實陳述（Claims）或檢索語句，再逐條比對參考文本（Retrieval Context）與預期標準答案（Expected Output），最後透過數學公式算出介於 `0.0` 到 `1.0` 之間的精確量化分數，並附帶詳細的扣分理由（Reason）。只要分數低於你設定的門檻（例如 `threshold=0.8`），測試就會像傳統 Pytest 一樣直接亮紅燈失敗，阻擋有問題的改動上線。

## DeepEval 核心評測指標全解析：RAG、幻覺與 Agent 該怎麼配對？

DeepEval 內建超過 14 種經過研究驗證的開源評測指標，涵蓋 RAG 檢索生成、對話安全、摘要品質與 AI Agent 工具呼叫四大領域。新手最常犯的錯是一口氣把所有指標全開，導致測試跑太慢又花太多評測費用。實務上應該依照你的應用架構「精準挑 2 到 4 個核心指標」：

| 應用場景 | 推薦 DeepEval 指標 | 量化計算邏輯（白話說明） | 建議及格門檻 |
| --- | --- | --- | --- |
| **RAG 生成品質** | `FaithfulnessMetric`（忠實度） | 檢驗 AI 回答中的每一個事實陳述，有多少比例能從檢索到的文件裡找到依據，專抓「腦補」 | `>= 0.85` |
| **RAG 生成品質** | `AnswerRelevancyMetric`（答案相關性） | 檢驗 AI 回答是否正面回應使用者的提問，有沒有答非所問或塞入大量廢話 | `>= 0.80` |
| **RAG 檢索品質** | `ContextualRecallMetric`（檢索召回率） | 比對標準答案與檢索上下文，確認向量資料庫有沒有把「關鍵那一段」撈回來 | `>= 0.80` |
| **RAG 檢索品質** | `ContextualPrecisionMetric`（檢索精準度） | 檢查最相關的文件片段有沒有被排在 Top-K 的最前面，驗證 Reranker 效果 | `>= 0.75` |
| **通用防呆** | `HallucinationMetric`（幻覺率） | 直接比對輸出與基準事實（Context）的矛盾比例，分數越低越好（可設嚴格上限） | `<= 0.20` |
| **AI Agent 代理** | `ToolCorrectnessMetric`（工具呼叫正確性） | 檢查 Agent 是否選對工具名稱、傳入正確參數，且符合預期執行順序 | `>= 0.90` |
| **AI Agent 代理** | `TaskCompletionMetric`（任務完成度） | 綜合評估多步驟 Agent 最終是否完整達成使用者的原始目標 | `>= 0.85` |
| **自訂商業規範** | `GEval`（自訂標準評測） | 用自然語言撰寫企業專屬規範（如「必須使用台灣繁體中文與敬語、不得提及競品」） | 依場景自訂 |

這張表最關鍵的實務洞察在於 **把 RAG 拆成「檢索（Retrieval）」與「生成（Generation）」分開測** 。如果 `ContextualRecallMetric` 分數低，問題出在切分文件（Chunking）或向量搜尋，這時你怎麼改 Prompt 都沒用；反之，如果檢索分數高達 0.95、但 `FaithfulnessMetric` 只有 0.5，就代表文件撈對了但模型沒照著讀，應該調整系統提示詞或更換更守規矩的模型。

## 5 分鐘上手：像寫 Pytest 一樣撰寫你的第一個 LLM 單元測試

DeepEval 的安裝與語法完全貼合 Python 開發者的肌肉記憶。首先在專案虛擬環境安裝套件：

```bash
pip install -U deepeval
```

接著在專案目錄建立一個標準測試檔 `test_rag_support.py`。在這個範例裡，我們同時測試一個台灣電商客服 RAG 問答的「忠實度」、「答案相關性」，以及用 `GEval` 檢查語氣是否符合繁體中文客服規範：

```python
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval.metrics import (
    FaithfulnessMetric,
    AnswerRelevancyMetric,
    ContextualRecallMetric,
    GEval,
)

# 模擬線上 RAG 系統的輸出結果（實務上會直接匯入並呼叫你的 RAG 函式）
def run_rag_pipeline(user_query: str):
    retrieved_chunks = [
        "【退換貨政策】台灣本島消費者享有商品到貨後七天鑑賞期（非試用期），退貨運費由本公司全額負擔。",
        "【退款時程】倉庫驗收退貨商品無誤後，將於 5 至 7 個工作天內退回原刷卡帳戶。"
    ]
    actual_answer = "您好，台灣本島訂單享有到貨後七天鑑賞期，退貨運費由我們全額負擔；待倉庫確認商品無誤後，款項會在 5 到 7 個工作天內退回您原本刷卡的帳戶。"
    return actual_answer, retrieved_chunks

def test_ecommerce_refund_policy():
    query = "我住在台北，買錯尺寸想退貨，運費誰出？多久會退款？"
    actual_output, retrieval_context = run_rag_pipeline(query)

    test_case = LLMTestCase(
        input=query,
        actual_output=actual_output,
        expected_output="台灣本島享七天鑑賞期且公司負擔退貨運費，驗收後 5 至 7 個工作天退款至原刷卡帳戶。",
        retrieval_context=retrieval_context,
    )

    # 1. 檢查是否忠於檢索文件、不亂掰條款
    faithfulness = FaithfulnessMetric(threshold=0.85, model="gpt-4o-mini", include_reason=True)
    # 2. 檢查是否完整回答客戶的兩個子問題
    relevancy = AnswerRelevancyMetric(threshold=0.80, model="gpt-4o-mini", include_reason=True)
    # 3. 檢查檢索器是否撈到涵蓋標準答案的段落
    recall = ContextualRecallMetric(threshold=0.80, model="gpt-4o-mini", include_reason=True)
    # 4. 自訂台灣繁體中文與客服語氣規範
    tw_tone_metric = GEval(
        name="TaiwanToneCompliance",
        criteria="確認回答使用自然台灣繁體中文用語（不得出現中國大陸慣用語如『親』、『快遞小哥』、『默認』），且語氣禮貌專業。",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85,
        model="gpt-4o-mini",
    )

    assert_test(test_case, [faithfulness, relevancy, recall, tw_tone_metric])
```

執行測試只需要下一個熟悉的指令（需先設定 `OPENAI_API_KEY` 環境變數）：

```bash
deepeval test run test_rag_support.py
```

終端機就會像執行 Pytest 一樣列出每個測試案例的通過狀態、各指標精確得分，以及裁判模型產出的白話解釋。如果某次工程師不小心把 Prompt 改壞、導致客服回答寫成「14 天鑑賞期」，`FaithfulnessMetric` 就會直接抓出該句與檢索上下文衝突，立刻讓測試失敗並指出錯誤原因。

## 零 API 費用與企業資料不落地：改用本地 Ollama 模型當評測裁判

很多台灣企業與獨立開發者看到 LLM-as-a-Judge 的第一個顧慮就是：「每次跑 CI 測試都要呼叫 OpenAI API，測試集有 200 題豈不是燒錢又怕機密題庫外流？」

DeepEval 原生支援透過 CLI 一行切換成地端 **Ollama** （或 vLLM、LiteLLM、Azure OpenAI）作為裁判模型。只要你的公司內部伺服器或開發機有跑 Ollama，並拉取推理與結構化 JSON 輸出穩定的開源模型（例如 `qwen2.5:14b`、`llama3.1:8b` 或更高參數版本），就能完全免費且 100% 離線執行所有評測：

```bash
# 步驟 1：確認本機或內網 Ollama 已下載模型
ollama pull qwen2.5:14b

# 步驟 2：透過 DeepEval CLI 設定預設本地裁判模型
deepeval set-ollama qwen2.5:14b --base-url="http://localhost:11434"
```

設定完成後，在程式碼裡建立指標時就不需要再指定 `model="gpt-4o-mini"`，DeepEval 會自動把所有評測請求導向你的本地 Ollama 伺服器。若想恢復使用雲端模型，執行 `deepeval unset-ollama` 即可。實務上，建議團隊在日常本機開發時用本地 Ollama 跑快速回歸，在重要版本發佈前再用高階模型跑一次全量黃金測試集，兼顧預算與評測準確度。

## 把 LLM 品質把關寫進 GitHub Actions CI/CD 流程

讓 DeepEval 真正發揮威力的關鍵，是把它綁進團隊的 **CI/CD 自動化管線** ，確保每一次改動 Prompt、調整切分字數或升級底層模型，都必須先過自動化評測這一關。

以下是一個可直接放進專案 `.github/workflows/llm-eval.yml` 的標準設定範例。當有人發起 Pull Request 修改 `prompts/` 或 `rag/` 目錄下的檔案時，就會自動觸發評測，並利用 `-n` 參數開啟多執行緒平行測試大幅縮短等待時間：

```yaml
name: LLM Quality Gate (DeepEval)

on:
  pull_request:
    branches: [ "main" ]
    paths:
      - "prompts/**"
      - "rag/**"
      - "tests/llm/**"

jobs:
  run-deepeval:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt
          pip install deepeval

      - name: Run DeepEval Unit Tests in Parallel
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          # -n 4 開啟 4 個 worker 平行評測，避免 CI 等待過久
          # -i 遇到單題失敗時仍繼續跑完其餘測試，方便一次看清所有問題
          deepeval test run tests/llm/ -n 4 -i
```

搭配這套自動化閘道，團隊再也不用靠肉眼抽查或祈禱上線不出包。只要某次 Prompt 微調讓幻覺率超標、或讓 Agent 工具呼叫準確率掉到 0.90 以下，GitHub PR 介面就會直接亮紅燈禁止合併。

## 主流開源 LLM 評測框架選型對照：DeepEval vs RAGAS vs Promptfoo

除了 DeepEval 之外，開源社群還有 **RAGAS** 與 **Promptfoo** 兩套常見工具。它們各自切入的開發環節不同，以下整理一張實戰選型表幫助團隊快速定位：

| 比較面向 | DeepEval | RAGAS | Promptfoo |
| --- | --- | --- | --- |
| **核心定位** | Python LLM 單元測試框架（Pytest 原生整合） | 專攻 RAG 指標研究的評測函式庫 | 跨語言 Prompt 矩陣對比與紅隊資安測試 CLI |
| **主要開發語言** | Python | Python | Node.js／TypeScript（YAML 設定驅動） |
| **AI Agent 測試支援** | 極強（內建 Tool Correctness、Task Completion、多輪對話） | 較弱（核心仍聚焦在單輪 RAG 評測） | 良好（支援自訂腳本與多模型並排比對） |
| **CI/CD 整合體驗** | 極佳（原生支援 `pytest` 斷言與平行執行） | 中等（多用於離線 Notebook 批次算分） | 極佳（內建 HTML 報告與 GitHub Action） |
| **合成測試資料集** | 內建 Synthesizer，可直接從企業文件自動生成測試題庫 | 內建 TestsetGenerator | 支援紅隊攻擊語料自動生成 |
| **最適合的使用情境** | 以 Python 為主力、想把 RAG＋Agent 品質寫進單元測試的工程團隊 | 資料科學家研究不同檢索與分塊演算法的離線實驗 | 產品經理或全端團隊快速對比多個模型／Prompt 並做安全紅隊演練 |

如果你的團隊已經使用 Python 開發後端與 AI 代理，想用最貼近日常工程習慣的方式建立「黃金測試集＋自動化 CI 把關」，DeepEval 幾乎是無痛上手的最佳解；若未來還想做線上流量的即時追蹤，則可以與前一篇介紹的 Arize Phoenix 搭配，形成「上線前用 DeepEval 擋關、上線後用 Phoenix 監控」的完整架構。

## 延伸閱讀

想進一步掌握 AI Agent 測試、系統架構與自動化部署流程，建議搭配閱讀：

- [LangChain Academy 官方免費 AI Agent 課程懶人包：從 LangGraph 多代理、工具呼叫到系統架構一次學完](https://www.aiposthub.com/langchain-academy-free-langgraph-agents-20261125/)
- [OpenHands 是什麼？GitHub 破 4 萬星開源自主 AI 軟體工程師懶人包與教學](https://postx.ghost.io/openhands-opendevin-autonomous-ai-software-engineer-guide/?ref=aiposthub.com)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)

## 常見問題（FAQ）

### Q1：使用 LLM 當裁判（LLM-as-a-Judge）評分，每次跑出來的分數會不會飄忽不定？

確實可能存在些微波動，但 DeepEval 透過兩個機制大幅壓低變異：一是將評估拆解為細粒度的布林判斷（例如先抽取出每條陳述，再逐條判「符合／不符合」後算比例），而不是讓模型憑空猜一個分數；二是實務上建議把裁判模型的 `temperature` 設為 `0`，並將門檻（Threshold）設定在合理的容許區間（例如 `0.8` 而非 `1.0`），CI 結果就會非常穩定。

### Q2：如果團隊手邊還沒有整理好的「黃金測試集」，DeepEval 可以幫忙生成嗎？

可以。DeepEval 內建 `Synthesizer` 模組，你只要把公司的 PDF、Markdown 或知識庫文件餵給它，它就能自動抽取關鍵段落並合成多樣化的模擬客戶提問（包含口語化提問、多條件複合問題與邊界測試題）以及對應的預期答案，大幅縮短人工出題的時間，團隊只需花時間審核微調即可上線使用。

### Q3：DeepEval 測試時一定得註冊 Confident AI 雲端帳號嗎？

完全不需要。DeepEval 是獨立的開源 Python 框架，所有測試、評分計算與終端機報告都能在你的本機或公司自架的 CI 伺服器上 100% 離線執行，不需要登入任何帳號也不會上傳資料。只有當團隊想要在雲端儀表板長期追蹤歷史版本分數趨勢時，才需要選擇性串接 Confident AI 服務。

### Q4：測試一個包含 50 題的 RAG 測試集，在 CI 上大概要花多少時間與費用？

若採用 `gpt-4o-mini` 等輕量高性價比模型當裁判，並開啟 `-n 4` 或 `-n 8` 平行執行，50 題搭配 2 到 3 個核心指標通常能在 1 到 2 分鐘內跑完，單次全量測試的 API 成本往往不到新台幣 10 到 20 元。如果改用內網自架的 Ollama 模型，API 費用更可直接歸零。

### Q5：DeepEval 適合測試繁體中文與台灣在地語境的 AI 應用嗎？

非常適合。只要選用的裁判模型本身具備良好的中文理解能力（如 GPT-4o 系列、Claude、Gemini 或地端 Qwen 2.5／3 系列），DeepEval 的所有內建指標都能準確拆解繁體中文語句。你還可以進一步利用 `GEval` 撰寫繁體中文評分準則，專門檢查「是否誤用中國大陸術語」、「金額是否正確標示新台幣」或「是否符合台灣法規用語」。