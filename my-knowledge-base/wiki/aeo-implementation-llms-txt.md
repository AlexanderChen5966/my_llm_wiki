---
title: AEO 實作技巧與 llms.txt 規格：讓 AI 搜尋引擎引用你的內容
date: 2026-07-09
tags: [ai/workflow, type/how-to]
source: https://israynotarray.com/ai/20260408/3734112946/ ；https://www.bnext.com.tw/article/92922/geo-ai-agents-recommend-articles-7-rules（2026-12-09 補充資料）
type: article
status: processed
asset_value: 56
---

AEO（Answer Engine Optimization）的操作層技巧：AI 搜尋引擎多基於 RAG 架構挑選引用來源（可信度/內容品質/新鮮度/結構化程度四要素），因此寫法要從「長篇鋪陳」改成「先給答案再補脈絡」；技術面則有 `llms.txt`——一個主動告訴 AI 網站有什麼內容的 Markdown 導覽檔，Anthropic/Stripe/Cloudflare/Vercel/Supabase 等已採用，但 Google 官方（John Mueller）對其效果持保留態度。本篇是 [[aeo-seo-geo-llmo-glossary]] 的操作層補充。

## T（核心論點）

AI Overviews 引用來源中只有不到四成來自 Google 排名前十頁面——**Google 排名第一不代表 AI 就會引用你**，因為 AI 篩選來源的邏輯（RAG：搜尋相關文件→依可信度/品質篩選→模型基於篩選結果生成回答並標註引用）跟傳統排名演算法不完全一樣。AEO 的本質是把內容從「頁面層級」優化改成「事實/段落層級」優化，因為 AI 是以段落為單位擷取內容，不是以整篇文章為單位。

## B（適用場景）

規劃技術部落格或內容行銷的實際寫作與技術部署；判斷該不該做 `llms.txt`；理解為何 SEO 排名高但沒被 AI 引用。

## R（重點整理）

**核心寫作原則：先給答案，再補脈絡**——AI 擷取內容時通常只看每段前一兩句話，開頭若是背景鋪陳容易被跳過。段落開頭應直接回答該段核心問題，後面才補充解釋。範例對比：「在討論 X 之前，先聊聊歷史背景……」（AI 會跳過）vs「X 是一種……」（AI 可直接擷取）。

**讓每個段落能獨立存在**：AI 以段落為單位解析，每個 H2/H3 標題對應明確一個問題或概念，善用列表與表格輔助擷取。

**四個 AI 篩選來源要素**：可信度（網站公信力）／內容品質（結構清楚、有資料佐證、直接回答問題）／新鮮度（定期更新）／結構化程度（清楚標題/列表/表格）。

**用具體數據取代模糊描述**：「AI 搜尋正在快速成長」不如「Perplexity 流量過去一年成長超過兩倍」（附來源連結）容易被引用。

**建立主題權威性（Topical Authority）**：單篇文章不如系列文章群組（Topic Cluster）容易被信任，AI 偏好在特定主題有深度覆蓋的網站，建議一篇主文＋多篇延伸文互相連結。

**Schema Markup 現況更新**：FAQPage Schema 因 Google 已於 2026-05-07 完全停止顯示 FAQ 複合式搜尋結果、且官方 AI Optimization Guide 已將「結構化資料」列為不需要做的事項，**目前已不建議加**——這點會隨官方政策變動，需定期核實。Article/BlogPosting、BreadcrumbList、Person+Organization 仍建議保留。

**llms.txt 規格**：由 Answer.AI 共同創辦人 Jeremy Howard 於 2024 年提出的早期提案（非正式標準），概念與 `robots.txt` 相反——後者說「不准爬」，前者主動說「這裡有好東西」。格式是 Markdown：H1 標題（網站名，必要）+ blockquote 一兩句描述（建議）+ H2 分類區塊放連結與簡短描述（選填）+ Optional 區塊放非必要但可深入參考的連結。連結建議指向 `.md` 檔（比 HTML 更易被 AI 解析）。`llms-full.txt` 是進階版——`llms.txt` 像目錄，`llms-full.txt` 是全書內容，建議兩者都做。

**效果尚無定論**：已知 OpenAI 爬蟲（OAI-SearchBot/ChatGPT-User）確實會抓取 `llms.txt`，但抓取不代表回答時真的採用；Google 態度保留（John Mueller 將其類比為已淘汰的 meta keywords）。作者判斷：建置成本趨近零，即使現在效果未知，作為面向未來的準備成本很低。

**Hexo 實作**：`source/` 目錄放 `llms.txt`，`_config.yml` 的 `skip_render` 加入該檔名避免被渲染成 HTML；也可寫 Node.js 腳本在 build 後自動掃描文章產生。

**追蹤工具**：Semrush AI Toolkit（AI 搜尋能見度+競品比較）／Ahrefs Brand Radar（品牌在 AI 平台被提及情況）／HubSpot AEO Grader（免費，評估內容 AEO 準備度）／Google Search Console（觀察 AI Overviews 曝光）／土法煉鋼：直接在 ChatGPT/Perplexity/Gemini 輸入目標關鍵字看是否引用自己的內容。

**補充：GEO 三步行動計劃與「可引用句子」寫法**（來源：ulement.com AEO/GEO 指南）——① 用結構化資料（Schema）建立組織/作者/服務的知識圖譜，讓 AI 理解「你是誰」② 發出權威性信號：詳細作者頁面（簡歷+資格）、爭取業界權威出版物引用 ③ 發布原創數據/研究，AI 模型偏好在別處找不到的獨特資訊。**可引用句子**寫法：避免「考慮您的網站速度可能是個好主意」這種模糊建議句，改寫成「根據我們 2025 年的性能分析，網站速度提高一秒可將轉換率提高多達 20%」——具體數據+來源出處的陳述句才容易被 AI 直接擷取引用。**注意**：此來源建議加 FAQPage JSON-LD 結構化標記，與本文前段「2026-05 Google 已停止顯示 FAQ 複合式結果，官方已不建議加」的結論相矛盾——原因是此來源發布於 2025-07（政策變動前），**應以較新的政策公告為準**，此處保留作為時效性對照案例。

## C（關鍵行動）

- [ ] 檢查現有重要文章的段落開頭是否「先鋪陳後給答案」，改寫成「先答案後脈絡」
- [ ] 評估是否建置 `llms.txt`——成本低，即使 Google 暫不支援也是低成本的未來準備
- [ ] FAQPage Schema 目前已不建議加，避免做過時的技術優化
- [ ] 核心主題優先建立文章群組（Topic Cluster）而非單篇孤立文章
- [ ] 定期（至少每季）回頭更新重要文章日期與資料，AI 明顯偏好新鮮內容

## 補充資料（2026-07-16）：電商／品牌導向的 GEO 落地動作

來源：〈GEO 生成式引擎優化是什麼？讓 ChatGPT、AI 推薦你的品牌，7 個技術動作一次看〉（數位時代，2026-07-14）。此篇 7 個動作中「AI 看得懂品牌/FAQ」「結構化商品資料」「評價經營」「定期監測 AI 認知」與本條目既有內容重疊；但以下 3 個動作是既有條目未涵蓋的電商／品牌落地角度，值得補充：

- **在自己的地盤建 AI 購物顧問**：在官網/App/LINE OA 部署品牌專屬 AI 助理，連結商品與經授權的會員資料，提供即時問答與個人化推薦，避免消費者被導向競品；效果仍取決於原有客服水準與商品資料品質
- **建立顧客數據平台（CDP）整合第一方數據**：CRM/電商平台/LINE OA 數據若各自為政，AI 無法做出精準推薦；用 CDP 整合購買歷程/瀏覽行為/偏好標籤，作為訓練品牌專屬推薦模型的核心燃料
- **模擬 AI 幫顧客購物的完整流程找斷點**：親自用 ChatGPT/Gemini/Claude 模擬從商品搜尋、比較到結帳的完整流程，測試三關——AI 找得到你嗎？推薦正確嗎？能完成結帳嗎？逐一檢查資料正確性、庫存即時性與交易串接

這三點的共同角度是「品牌方主動建置 AI 可用的基礎設施與資料閉環」，而非單純優化被動內容供 AI 抓取，可視為 AEO/GEO 從「內容層」延伸到「系統與資料層」的落地動作。

**2026-12-09 補充（來源：數位時代〈怎麼讓ChatGPT推薦你的文章？2,484次實測揭密：「改標題」就能讓AI引用率飆升〉，蘇柔瑋整理，2026-11-05，https://www.bnext.com.tw/article/92922/geo-ai-agents-recommend-articles-7-rules）**

> 🔴 **二手整理＋模擬環境**：轉述 Every 評估主管 Mike Taylor 2026-10 的實驗（https://every.to/also-true-for-humans/how-to-get-ai-agents-to-recommend-your-articles ，本庫未核對）；文末自註「本文初稿為 AI 編撰」。實驗用**固定候選來源＋模擬搜尋結果**，**未測真實 AI 導流**，未測 Google AI 模式／Perplexity，樣本是單一作者 38 篇 AI 主題英文文章。文末業配略過。

- **設計**：2,484 次獨立對話、4 個模型（Claude Opus／Sonnet／Haiku 5.5、GPT-6.1-Sol），每次 5～8 筆隨機排序結果，要 AI 回答問題並引用最有用的 2 篇；分無使用者／一行提問／完整人物設定三種條件
- **只改標題＋副標、內文不動**：〈The Ultimate Guide to Prompt Engineering〉→〈Prompt Engineering in Five Principles: A Practical Guide〉，副標從觀點句改成列出五原則＋附範例，引用 2/240 → 240/240；答案導向副標 vs 抽象標語：94% vs 1%、100% vs 8%、71% vs 0%——本條「先給答案再補脈絡」延伸到**標題與摘要層**
- **資訊順序**：開頭直接講讀者學到什麼（96–100%）＞先講痛點或作者資歷（約 50%）；**只加「(Updated 2026)」年份沒用**（2% → 0%，但不能推論到價格、法規等時效性主題）——與本條「新鮮度」要素並非矛盾，是「光改年份不算更新」
- **同站同主題會互搶**：AI 常集中引用一篇（4 篇企業導入 AI 文：92%／12%／8%／0%），改主力文標題後另一篇從 65% 掉到 19%，但站內總占比上升→ 先定**主力文章**，與本條 Topic Cluster 的「一篇主文」對應；目標讀者寫明確（使用者資訊愈完整，Every 占比 42%→45%→50%）
- **AI 自己想讀 ≠ 替人找答案**：讓 AI 從 38 篇挑想讀的 5 篇，與真人流量排名相關係數約 0（偏好談 AI 自身限制的文章）；替使用者找資訊時才偏好最能回答問題的那篇

## 相關連結
- [[agent-readiness-cloudflare-audit]] — 🔑 **落地驗收工具**：用 Cloudflare 免費工具量化「AI 到底讀不讀得懂你的官網」，把本篇的實作變成可量測的體檢
- [[aeo-seo-geo-llmo-glossary]] — SEO/AEO/GEO/LLMO 四名詞範疇定義（本文是其操作層延伸）
- [[openseo-ai-seo-mcp]] — OpenSEO：把 SEO 分析封裝成 AI Skills + MCP，可作為追蹤工具之外的自動化補充
