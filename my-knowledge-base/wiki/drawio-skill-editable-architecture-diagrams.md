---
title: drawio-skill：把文字與程式碼變成可編輯的 draw.io 架構圖（工具導覽，無實測）
date: 2026-11-03
tags: [ai/workflow, dev/architecture]
source: https://www.aiposthub.com/drawio-skill-ai-editable-architecture-diagrams/（專案 https://github.com/Agents365-ai/drawio-skill）
type: reference
status: processed
asset_value: 27
---

drawio-skill（Agents365-ai 開源專案）把自然語言、程式碼、基礎設施設定、SQL DDL、OpenAPI 與既有圖片轉成可編輯的 `.drawio`，而非一次性圖片。

⚠️ **時效與可信度**：本條為「無實測的工具導覽」，內容整理自專案官方文件與 aiposthub 介紹（發布 2026-10-05），是 **2026-10 初的工具狀態**；**授權文中未載明**；「增量更新」「保留人工版面」皆為專案**宣稱**，來源作者也提醒需用真實修改驗證。

## T（核心論點）

價值不在第一張圖，而在**第二次、第三次修改**：可編輯（元素是物件不是像素）、來源可追蹤、增量更新。但**可編輯≠內容正確**——好修改的錯誤圖表只會更容易傳給整個團隊。

## B（適用場景）

**適用：**
- 團隊常維護、會交接的架構圖（服務、部署、資料流）
- 想讓同事能用圖形介面微調、而不是回頭重新生成整張圖
- 有程式碼／Terraform／K8s／OpenAPI 等結構化來源可以對照

**不適用／注意：**
- 本條沒有實測；與「哪個工具畫得好」的實證請看 [[ai-architecture-diagram-tool-vs-instruction-comparison]]（5 種方式同指示×3 次實測，結論是指示明確度影響大於工具選擇）。**本條不併入該條，兩者證據等級不同：該條是實證結論，本條是工具導覽**
- 輸入來源過期，圖再準確也只是更整齊地呈現過期資訊；從程式整理的靜態關係不代表實際運行（動態呼叫、環境變數、條件分支）
- 讀程式與部署設定可能含內部網址；離線核心與可選整合條件不同，**遠端模型仍會把文字送出**
- 並非每種輸出（互動 HTML、簡報、動態圖形）都保留編輯性

## R（要點）

1. **輸入**：自然語言（概念階段）、程式碼（文件列 Python／JS／Go／Rust）、基礎設施（Terraform／Kubernetes）、SQL DDL／OpenAPI、既有圖片（需對照原圖核對 OCR 結果）。各路徑條件不同，應逐項確認，不要假設共用同一指令
2. **DiagramIR 中間層**：把「內容結構／來源／幾何」分開，據此做增量更新並宣稱保留人工版面（未實測）
3. **渲染後檢查與反覆修正**：能抓文字過長、重疊；但看不出箭頭方向對不對、漏了哪個服務
4. **驗收分兩軸**：排版（可讀性）與語意（箭頭方向、漏服務）；AI 推測的連線應與有來源的連線區分
5. **與 Mermaid 的差別**：Mermaid 以文字維護；`.drawio` 可圖形化微調，工具也提供 Mermaid 路徑，選擇看團隊偏好
6. **作者建議的評估法**：選一張**常維護的圖**，先用現有方式做，再用工具生成並修正到同標準，量**含修正的總時間**；再測第二次更新（新增服務／改資料流／換資料庫）能否保留人工版面，以及同事能否接手

## C（關鍵行動）

- [ ] 若要試，挑一張範圍清楚、常修改的圖，記錄「資料準備→驗收」總時間與第二次更新結果（實測後再決定是否升級為 wiki 實證條目）
- [ ] 試用前確認授權（來源未載明）與資料外送範圍，只提供必要檔案、工具權限限定唯讀
- [ ] 驗收時排版與語意分開檢查，保留原始來源版本作比較基準

## 原始摘要

aiposthub（作者 Philo）2026-10-05 文章，整理官方 GitHub 文件並以「課程網站」為假設情境示意，無實測、無價格。

## 補充資料

**2026-12-16 補充（來源：codelove.tw 小編精選轉載〈每位前端開發者都該嘗試的 2 種 Agent Skills〉，2026-11-08，https://codelove.tw/@tony/post/ayoLgx ；原文 dev.to erikch）**——同類的另一個圖表 skill：Diagram Design（https://github.com/cathrynlavery/diagram-design ），作者在 Kiro 單次實測：
- 安裝 `npx skills add cathrynlavery/diagram-design`；輸出**獨立的 HTML＋SVG 檔**，支援 45 種圖表（架構、流程到雷達、維恩圖）
- 作者對一個沒有後端的小網站不指定題目，它自己選畫訪客流程（點擊 → 動作 → 數值 → 衍生統計），連 `localStorage` 讀寫路徑都畫出來，並沿用網站的粉紅配色
- 作者建議：**接手幾乎沒文件的 codebase，先叫它畫幾張圖再讀程式**——本條 T 的提醒同樣適用，圖畫得好看不代表連線正確，要回程式碼對照
- 與 drawio-skill 的差別：Diagram Design 出的是一次性呈現用的 HTML／SVG，drawio-skill 出可再編輯、可增量更新的 `.drawio`；要長期維護的圖選後者

## 相關連結

- [[ai-architecture-diagram-tool-vs-instruction-comparison]] — 互補：5 種方式（含 draw.io MCP／外掛）實測，結論「指示明確度＞工具」；本條是無實測工具導覽，宜對照閱讀
- [[obsidian-visual-skills]] — 同屬視覺化／圖表類 skill 脈絡
