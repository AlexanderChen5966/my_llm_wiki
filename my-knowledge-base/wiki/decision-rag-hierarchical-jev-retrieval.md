---
title: Decision RAG：用判斷模型（Jev）逐層下探階層的檢索法——與向量＋Rerank 對照實測
date: 2026-12-16
tags: [ai/agent, ai/workflow, type/comparison]
source: https://codelove.tw/@tony/post/q5V5Qx（codelove 小編譯〈新的 RAG「Decision RAG」速度快！便宜！又好用！〉，2026-11-04；原文 https://qiita.com/kikuziro/items/cc82e6e4e4c215eac99f ，kikuziro）
type: article
status: processed
asset_value: 60
---

> 來源與可信度：Qiita 作者 kikuziro 的文章經 codelove 翻譯轉載；前半是作者對「DecisionRAG」論文的消化（論文本身本庫未核對），後半是**作者自建系統的實測**（約 1,000 chunk、64 題 × 3 輪）。同作者的 Jev × RAG 系列前兩篇已收在 [[jev-implementation-guide]]（第 6 節 RAG 三個插入點、社群實測 GraphRAG）。轉載頁側欄廣告與站長電商推廣不納入。

## T（核心論點）

> **把「搜尋」從向量相似度換成判斷模型的逐層判斷：文件先建成「類別 → 文件 → 章 → 條」的樹，每一層由只輸出機率的判斷模型（Jev）比對問題與子層說明、留 top-k 往下走。** 在作者的實測中，命中率明顯高於「向量檢索＋Rerank」（Hit@1 0.91 vs 0.72），首 token 時間相近，每個 query 成本約一半。

但它的關鍵其實不在搜尋，而在**階層建構與維護**——階層品質直接決定答案品質，而這部分的成本沒有算進實測數字。

## B（適用場景）

**適用：**
- 向量搜尋因措辭不同（改寫、口語、同義詞）一直拉不高精準度的 RAG
- 資料本身就有階層：手冊、公司內部 Wiki、法規（資料夾或標題直接當階層）
- 已經在用 Rerank、成本大多花在 Rerank 的系統（作者的 NaiveRAG 成本 $0.0024 中 Rerank 佔 $0.0020）
- 想知道檢索在哪一層掉分、方便調校的場景（每層都留下分數）

**不適用 / 注意：**
- 🔴 **多跳查詢仍弱**（Hit@1 0.78 vs 0.75，差距最小）：需要把上一次搜尋結果接到下一次搜尋的問題，GraphRAG 類方法較合適
- 向量搜尋精準度本來就夠、或沒用 Rerank 時，導入的好處較薄弱
- 🔴 **階層建構與維護成本未計入**：不論用 LLM 還是判斷模型建階層都要花錢，採用前要一併評估
- 機密資料送外部 API（Jev）有疑慮；可自架的判斷模型（作者舉 Strands Decider2B）要讓伺服器常駐，不是按量計費
- 「快」是指和 NaiveRAG 差不多快，不是更快
- 單一作者、單一資料集（日本勞動法規）、64 題，不能外推到其他領域

## R（操作步驟）

### 1. 機制：圖書館式逐層縮小範圍

1. 取得目前節點所有子層的說明文字
2. 判斷模型比對「問題 vs 子層說明」，對每個子層給出機率
3. 只保留前 k 個，進入下一層
4. 重複到最底層，把留下的 chunk 交給生成用 LLM

被捨棄的分支內容完全不看，所以文件量大也能快。判斷模型不生成文字、只回機率，速度接近 NaiveRAG，判斷力接近 AgenticRAG。

| 方式 | 優點 | 缺點 |
|---|---|---|
| NaiveRAG（向量／關鍵字） | 快 | 語意接近就撈到非答案；搜尋階段漏掉的答案 LLM 補不回來 |
| AgenticRAG | LLM 反覆搜尋、聰明 | 慢、貴 |
| GraphRAG | 能沿人／物關聯追蹤 | 建圖結構麻煩 |
| **DecisionRAG** | 接近 NaiveRAG 速度＋接近 AgenticRAG 判斷 | 依賴階層；多跳弱 |

### 2. 準備階層

- 有結構的資料：資料夾、標題直接當階層
- 沒有結構的資料：論文做法是先分群，再讓 LLM 為每個群組寫說明文字
- 作者的實測階層：大分類 8 → 文件 31 → 章 120 → 條 998（就業規則 77、育兒介護休業規定範例 51、法令 11 部 805、修法通知 65 chunk）

### 3. 作者實測（自建系統，⚠️ 單一資料集）

環境：DecisionRAG＝Jev（jev-1.14.0）＋DynamoDB 存階層；NaiveRAG＝Titan v2 嵌入＋S3 Vectors＋Cohere Rerank 3.5；回答模型皆 Claude Haiku 5.5。64 題打亂順序跑 3 輪。

| 方式 | Hit@1 | Recall@5 | TTFT | Cost/query |
|---|---|---|---|---|
| DecisionRAG | **0.91** | **0.91** | 1.63 秒 | **$0.0013**（Jev 0.0011＋回答 0.0002） |
| NaiveRAG＋Rerank | 0.72 | 0.78 | 1.65 秒 | $0.0024（Rerank 0.0020＋回答 0.0004） |

各題型 Hit@1（DecisionRAG vs NaiveRAG）：

| 題型（題數） | 例子 | DecisionRAG | NaiveRAG |
|---|---|---|---|
| 直白查詢（12） | 新錄用員工試用期幾個月？ | 0.97 | 0.92 |
| **改寫查詢（12）** | 爺爺喪禮能休幾天？ | **0.92** | **0.58** |
| 多跳查詢（12） | 自請離職最晚提前幾天？公司解雇要提前幾天通知？ | 0.78 | 0.75 |
| 數值型（8） | 課長職務津貼每月多少？ | 0.96 | 0.75 |
| **時間型（10）** | 上個月刊登的所有公告 | **0.96** | **0.56** |
| 無法回答（10） | 員工餐廳每日定食多少錢？ | 0.90 | 0.77 |

指標定義與 [[rag-eval-recall-mrr-hit-rate-dedup]] 一致：Hit@1 看第 1 名是否正確、Recall@5 看交給 LLM 的 chunk 是否含正解。

### 4. 維護：階層新鮮度決定回答品質

- 文件日積月累增加，要定期整理分類；搜尋交給判斷模型，人把重點放在分類維護
- 新增資料時也可讓判斷模型先判「像既有的書架，還是需要新書架」，不必每次人工判斷
- 階層建構可用 LLM 或判斷模型，各有成本，採用評估要納入

## C（關鍵行動）

- [ ] 若手上 RAG 是「向量＋Rerank」且改寫題表現差，先挑一份本來就有標題階層的文件集（如內部手冊）小規模對照，題組照作者的六類各出幾題
- [ ] 對照時把**階層建構成本**（一次性＋增量）一起算，不只比每 query 成本
- [ ] 多跳題另外評估，不要因平均分數高就以為多跳也解決了
- [ ] 機密資料先確認能否送 Jev；不行就評估自架判斷模型（見 [[laya-open-source-decision-model]]、[[decision-model-ecosystem]]）的常駐成本

## 原始摘要

DecisionRAG 把判斷模型（Decision Model，如 Jev）用在 RAG 檢索：文件建成樹狀階層，每層由判斷模型比對問題與子層說明給機率、保留 top-k 往下走，直到最底層再交給生成 LLM。無結構資料可先分群、再由 LLM 寫群組說明。作者以日本勞動法規等約 1,000 chunk、64 題 × 3 輪實測：DecisionRAG（Jev＋DynamoDB）對 NaiveRAG（Titan v2＋S3 Vectors＋Cohere Rerank 3.5），回答模型皆 Claude Haiku 5.5，Hit@1 0.91 vs 0.72、Recall@5 0.91 vs 0.78、TTFT 1.63 vs 1.65 秒、每 query $0.0013 vs $0.0024；改寫題與時間型題差距最大。限制：階層建構與維護成本未計入、多跳查詢仍弱、機密資料送外部 API 有疑慮。作者結論：把它當成「RAG 又多一個選項」剛好，建議先小規模驗證。

**建條判斷（2026-12-16）**：asset_value 60 過門檻。[[jev-implementation-guide]] 已收同作者前兩篇（RAG 三個插入點、判斷特化型 GraphRAG），但本篇是一套完整的檢索架構＋對照實測，篇幅與焦點都足以獨立成條，與該條目雙向連結。

## 相關連結

- [[jev-implementation-guide]] — Jev API 與設計模式；第 6 節 RAG 三個插入點、社群實測「判斷特化型 GraphRAG」為同作者前作
- [[jev-system-one-model-concept]] — 判斷模型（System One）是什麼：只回型別與機率、不生成
- [[decision-model-ecosystem]] — Jev／Laya／Decisions API 選型；作者文末盼大型雲端推出按量計費判斷模型的背景
- [[laya-open-source-decision-model]] — 機密資料不想外送時的自架替代評估
- [[rag-eval-recall-mrr-hit-rate-dedup]] — Hit@K／Recall@K 指標定義，讀本篇數字的基準
- [[agentic-rag-day17-cross-encoder-reranker]] — 本篇對照組的 Rerank 階段；DecisionRAG 等於把 Rerank 的成本換成逐層判斷
- [[lightrag-architecture-and-query-modes]] — 另一條「先建結構再檢索」路線（圖結構），可對照多跳查詢表現
- [[rag-query-rewriting-protected-tokens-fallback]] — 改寫題的另一種解法：在查詢端改寫，而非換檢索方式
