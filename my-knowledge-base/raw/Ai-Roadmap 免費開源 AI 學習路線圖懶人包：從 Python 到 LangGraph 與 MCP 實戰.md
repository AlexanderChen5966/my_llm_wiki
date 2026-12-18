---
title: "Ai-Roadmap 免費開源 AI 學習路線圖懶人包：從 Python 到 LangGraph 與 MCP 實戰"
source: "https://www.aiposthub.com/udaysharmadev-ai-roadmap-free-learning-path/"
author:
  - "[[Philo]]"
published: 2026-11-23
created: 2026-11-24
description: "開源專案 udaysharmadev/Ai-Roadmap 採 MIT 授權，整理 2026 年最新 7 階段 AI 工程師學習地圖，內建 5 本 Colab 筆記本、7 個實戰專案、70 題隨堂測驗與 ReAct／CrewAI／MCP 範本，不需 API Key 就能離線開學。"
tags:
  - "clippings"
status: processed
---
想轉職或自學 AI 工程的人，最常卡在「資源太多反而不知道從哪開始」：昨天剛看完一段 LangChain 教學，今天社群又在洗版 MCP 與多代理協作，結果書籤存了幾百個連結，電腦裡卻連一個能跑的專案都沒有。

由技術創作者 Uday Sharma 維護的開源專案 **udaysharmadev/Ai-Roadmap** ，把 2026 年成為 AI／ML 工程師所需的技能拆成七個循序漸進的階段，重點是它不只是一份「連結清單」，而是一套 **不用 API Key 就能在本機離線跑測試與看進度的可執行教材庫** 。

![Ai-Roadmap 2026 免費開源 AI 工程師學習路線圖 GitHub 專案封面圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/udaysharmadev-ai-roadmap-free-learning-path-official.png)

udaysharmadev/Ai-Roadmap 整合 7 階段課程、離線測試、ReAct／CrewAI／MCP 範本與求職面試指南（圖／udaysharmadev/Ai-Roadmap GitHub） 圖片來源： [GitHub / udaysharmadev/Ai-Roadmap](https://github.com/udaysharmadev/Ai-Roadmap?ref=aiposthub.com) 。

## 5 分鐘離線開學：這份路線圖和一般清單哪裡不同

多數 GitHub 上的學習路線圖只放了滿滿的 YouTube 連結或文章書籤，看過去很容易迷失。`Ai-Roadmap` 採用 MIT 授權，除了精選免費教學影片外，還直接把可測試的 Python 程式庫（`src/ai_roadmap/`）、5 本 Colab 相容的實作筆記本（`notebooks/`）、7 個端到端作品集專案（`projects/`）、離線範例資料集（`data/samples/`）以及隨堂測驗全部包進同一個 Repo。

下載後只要安裝相依套件，就能在完全不花錢買 API Key 的情況下跑過 90 個單元測試，還能用內建 CLI 指令追蹤自己學到第幾個里程碑：

```bash
git clone https://github.com/udaysharmadev/Ai-Roadmap.git && cd Ai-Roadmap
pip install -r requirements.txt
pytest -q                                # 90 個測試，零 API Key 需求
python -m ai_roadmap.progress --summary  # 查看學習進度摘要
```

這種「先把環境跑通、再按進度解鎖」的設計，對初學者非常友善。你不需要煩惱版本衝突或範例程式碼缺漏，也不用擔心還沒學會寫迴圈就先收到昂貴的雲端 API 帳單。

延伸閱讀： [微軟破 6 萬星《AI-For-Beginners》免費課程懶人包：12 週 24 堂課從神經網路、CNN 到 Transformer 雙框架實戰](https://www.aiposthub.com/microsoft-ai-for-beginners-60k-24-lessons-free-curriculum/)

## 七大階段課程與 8 條專業路線總覽

整個主課程分成七個階段（Phase 1 到 Phase 7），從數學與 Python 基礎一路銜接到現代生成式 AI 與 MLOps 上線部署：

| 學習階段 | 核心技術與學習重點 | 對應實作資源與里程碑 |
| --- | --- | --- |
| Phase 1 基礎打底 | Python、線性代數、機率統計、Jupyter／Colab | 完成數學與 Python 基礎測驗（Milestone 1） |
| Phase 2 資料處理 | NumPy、Pandas、Matplotlib／Seaborn 視覺化 | 用 Pandas 清理自訂 CSV 資料集（Milestone 2） |
| Phase 3 傳統機器學習 | 特徵工程、Scikit-Learn 回歸分類、評估指標 | 部署 Scikit-Learn 分類模型（Milestone 3） |
| Phase 4 深度學習 | 神經網路、CNN、PyTorch／TensorFlow、Transformer | 用 PyTorch 訓練自訂 CNN 分類器（Milestone 4） |
| Phase 5 生成式 AI 與代理 | Prompting、RAG、ReAct、CrewAI、LangGraph、MCP | 建立 PDF 問答系統與 Streamlit 介面（Milestone 5） |
| Phase 6 作品集實戰 | 垃圾信分類、推薦系統、履歷解析、語音訂位機器人 | 用 CrewAI 打造多代理研究團隊（Milestone 6） |
| Phase 7 部署與 MLOps | Docker、FastAPI、Streamlit、MLflow 追蹤、雲端部署 | 容器化 API 並部署至 Render 雲端（Milestone 7） |

除了照表操課跑完七個階段，專案裡也貼心整理了 8 份獨立專題指南（包含機器學習、深度學習、電腦視覺、NLP、生成式 AI、RAG 系統、AI Agents 與 MLOps），並針對五種不同身分提供「快速選課表」：

- **學生與零基礎新手** ：循序走完 Phase 1 到 Phase 3 搭配筆記本 `01` 至 `03`，完成前三個里程碑打好統計與模型基礎。
- **想轉戰 GenAI 的軟體工程師** ：直接跳到 Phase 4 與 Phase 5，配合筆記本 `04`–`05` 與 `streamlit_rag` 範本快速掌握 RAG 與代理開發。
- **接案自由工作者（Freelancer）** ：主攻專案 `05` 至 `07` 並搭配 `docs/freelancing-guide.md`，學會把可運作的 RAG Demo 交給客戶驗收。
- **想做 AI SaaS 的創業者** ：直接跑完 `docker compose up --build` 整套流程，產出可公開存取的 API 與對話網址。
- **求職面試者** ：重點刷完 `docs/interview-preparation.md` 與 40 張閃卡，補強系統設計與模擬問答。

延伸閱讀： [微軟 12.4 萬星 Generative AI for Beginners 21 堂免費課程懶人包：從提示工程、RAG 到 AI 代理一次學完](https://www.aiposthub.com/microsoft-generative-ai-for-beginners-123k-stars/)

## 不只教寫 Code：內建 ReAct／CrewAI／MCP 範本與求職接案包

這份專案最實用的部分之一，是 `templates/` 資料夾直接附上五種可直接複製改寫的開源起手式範本：

- **RAG 與對話介面** ：`streamlit_rag` 快速搭出具備檔案檢索的互動前端。
- **多代理與協定** ：`crewai_team` 示範多角色 AI 代理分工，並提供 `mcp_server` 範本教你寫出標準的模型上下文協定伺服器。
- **服務化與實驗追蹤** ：`fastapi_ml` 負責把模型包成高效能 API，`mlflow_tracking` 則建立訓練實驗紀錄。

學完技術之後怎麼變現或找到工作？Repo 裡還附上一整套職涯與接案指南（`docs/`）：包含如何用 XYZ 法則撰寫 AI 履歷、超過 50 題涵蓋機器學習與系統設計的面試題庫、實習冷開發信（Cold email）模板、Upwork 接案報價策略，甚至教你怎麼對 LangChain 或 CrewAI 送出人生第一個開源 Pull Request。

對於喜歡網頁閱讀體驗的人，也可以執行 `pip install -r requirements-docs.txt && mkdocs serve`，直接在本機啟動完整的 MkDocs 文件網站，像翻閱線上電子書一樣瀏覽所有路線圖、測驗題庫與 40 張概念閃卡。

## 完整專案架構拆解：從 notebooks/ 到 scripts/ 一覽

這套 Repo 的目錄結構規劃得相當乾淨，幾乎把自學過程中會用到的練習環境與驗證工具都標準化了，對想建立良好工程習慣的新手特別有幫助：

- **`src/ai_roadmap/`** ：核心可測試程式庫，涵蓋基礎數學、資料清理、特徵工程、PyTorch 訓練、RAG 檢索與學習進度追蹤模組。
- **`notebooks/`（01–05）** ：五本已經過編排的互動式筆記本，從頭到尾都能直接執行，並完全相容 Google Colab 免環境設定雲端運算。
- **`projects/`（01–07）** ：七個獨立的作品集專案，每個資料夾都附上專屬 `README`、`requirements.txt` 與 CLI 啟動介面，方便直接放進個人履歷。
- **`scripts/` 與 `data/samples/`** ：內建自動化檢查腳本（連結驗證、負載測試與 Repo 檢查）以及離線 CSV 範例資料集，確保就算在沒有網路的環境也能正常跑完練習。

## 為什麼 2026 年的 AI 學習地圖把「MCP 與多代理」擺在核心位置？

回顧過去兩年的自學教材，多數課程講完 Prompt Engineering 與基礎 RAG 就草草結束，但 2026 年企業真正缺的是能把模型接進真實業務流程的工程人才。

這也是 `Ai-Roadmap` 在 Phase 5 與 Phase 6 特別加重 **ReAct 推理迴圈、LangGraph 狀態機、CrewAI 多代理協作以及 Model Context Protocol（MCP）** 的原因。透過把這些框架直接拆解成可獨立執行的範本與里程碑，學習者不再只是紙上談兵，而是能實際寫出會呼叫外部工具、具備除錯與實驗追蹤能力（MLflow）的完整 AI 系統。

對台灣想轉職或接案的工程師而言，這份開源 Repo 等於幫你省下了大量篩選過時教學的時間，照著七個階段把筆記本與專案實作跑完，就能拿出一份符合市場最新規格的技術作品集。

更難得的是，作者在專案裡還附上完整的模擬面試與開源貢獻指南，教你如何從閱讀原始碼、撰寫單元測試到發出第一個 Pull Request，幫助自學者真正跨越「只會看教學影片、卻不敢進企業程式碼庫協作」的最後一道門檻。

如果你正準備在年底前重新盤點自己的 AI 技能樹，不妨先把這份 Repo 放進書籤並在本機跑通 `pytest -q`，用每週推進一個里程碑的節奏，紮實建立屬於自己的 AI 工程實戰履歷。

延伸閱讀： [Anthropic 官方 2.3 萬星 Claude 免費互動課程懶人包：從提示工程、Tool Use 到提示詞評測一次上手](https://www.aiposthub.com/anthropic-courses-23k-stars-claude-tutorials/)

## 怎麼安排學習節奏最有效？

對於時間有限的上班族或學生，不建議把所有影片從頭到尾看完才寫程式。最好的做法是先在 `docs/quizzes/` 挑對應階段的 10 題測驗自我檢測，確定哪塊不熟再回頭看對應的 YouTube 課程（如 Andrej Karpathy 的神經網路系列、StatQuest 或 CampusX 課程）。

每學完一個階段，就馬上打開 `notebooks/01` 到 `05` 跑一遍程式碼，並用 `python -m ai_roadmap.progress --check N` 勾選里程碑，最後從 `projects/01` 到 `07` 挑兩到三個貼近目標職務的題目（例如本機 Ollama 客服機器人或 CrewAI 多代理研究群組）做成可展示的線上 Demo，這樣學起來才會有實質作品集產出。

## 常見問題（FAQ）

### Q1: 完全沒有付費的 OpenAI 或 Anthropic API Key，可以學這套教材嗎？

可以。專案的快速啟動設計就是「零 API Key 離線運行」，前期的數學、Pandas、Scikit-Learn、PyTorch 與內建的 90 個單元測試都不需要任何外部金鑰；進階的對話與 RAG 專案也能搭配本地運行的 Ollama 模型完成練習。

### Q2: 已經是後端或全端軟體工程師，一定要從 Phase 1 開始學嗎？

不需要。根據官方提供的路線建議表，有程式基礎的開發者可以直接切入 Phase 4 與 Phase 5，重點補齊 Transformer 觀念、向量資料庫、RAG 檢索優化、ReAct／LangGraph 代理架構與 MCP 協定，再直接拿 `templates/` 裡的範本改寫實戰。

### Q3: 專案裡的 docs/quizzes/ 和閃卡要怎麼使用？

Repo 內建 7 個階段共 70 題問答測驗以及 40 張概念閃卡（`docs/flashcards.md`），此外也可以執行 `mkdocs serve` 在本機啟動完整的文件網站，方便用網頁版介面刷題與複習面試考點。

### Q4: 這份學習路線圖適合用來準備台灣或外商的 AI 工程師面試嗎？

非常適合作為骨幹架構。它不僅涵蓋了面試必考的評估指標（Precision、Recall）、PEFT／QLoRA 微調與系統部署（Docker + FastAPI），還提供系統設計問答與開源貢獻指引，能幫求職者從單純「會呼叫 API」進階到具備完整工程交付能力。