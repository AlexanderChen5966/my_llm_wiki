---
title: Claude Code Artifacts：把產出變成一個會更新的網址（發佈／更新／分享／樣板／限制）
date: 2026-10-30
tags: [ai/claude, ai/workflow]
source: https://ithelp.ithome.com.tw/articles/10423413
type: article
status: processed
asset_value: 36
---

Claude Code 可把產出發佈成 claude.ai 的私人網址（artifact）：改內容時網址不變、對方打開就是最新版，取代「報告_最終版_V2」式傳檔。本條整理發佈前提、更新機制、分享權限、四種樣板與限制。

> ⚠️ **時效與性質**：來源為 iT 邦幫忙 Tim Wei（EY 顧問）「Claude Code 新手篇」系列 G9（2026-10-13 建立；published 欄空白）。**作者自註**細節依 **2026 年 10 月官方文件與 Claude Code v2.1.287**，並說「artifact 和樣板改得非常快（樣板還在 beta）」，之後請以官方文件為準。內容為個人經驗＋官方文件整理，作者自述 7～10 月做過約 37 個 artifact；本庫未獨立核對官方文件。

## T（核心論點）

**不傳檔案，傳一個網址。** 要給別人看的產出，用 artifact 發佈到 claude.ai 私人網址；它一開始只有你看得到、原地更新、每次發佈存成一個版本。官方判準（作者引述）：終端機文字不適合呈現產出時才用 artifact；作者自己的判準是「這份東西要給別人看，或我會回頭看很多次」。承接系列 G6：只給自己看用本機 HTML，要給別人看就做成 artifact。

## B（適用場景）

**適用：**
- 做完要給人看的報告（事故調查、進度會報、交接書）、方案並排比較、進度看板（長任務邊跑邊更新）、可互動小工具（試算、記帳、行程）、教學圖解（作者自己的分類）

**不適用 / 注意：**
- 🔴 **方案前提**：發佈需 **Pro 以上＋用 `/login` 登入 claude.ai 帳號**；用 **API key、Bedrock、Vertex** 使用 Claude Code 都**不能發佈**（會改存本機 HTML 或直接說不行）
- 範圍區分（本庫整理，非原文）：這是「Claude Code 發佈 artifact」的前提；[[claude-design-tool]] 依 10/23 官方說明頁為 Docs／Slides／Design 全方案（含 Free）可用，[[claude-dashboards-beta-2026-10]] 不含 Free——三者描述不同產品面，不矛盾，但**勿互相套用方案範圍**
- 只有單頁、沒有後端；外部圖片會被擋（圖須內嵌，整頁最多 16 MiB）；比純文字更花 token（官方建議圖表用 SVG、不用的互動不做、大量資料只放摘要）
- 「知道連結的任何人」＝任何人（免登入）；公司資料勿選

## R（操作步驟）

### 1. 發佈與開啟
- 一句話叫它做：「把這三個方案做成一頁比較，並排放」；做好會印出網址、瀏覽器自動開啟
- 終端機版：輸入框下方有 `⧉` 小標列出此對話做過的 artifact；`Ctrl+]` 開啟此對話最近一個
- Claude 判斷適合時可能**自己發佈**（官方說明，作者引述）
- 成品集中在 claude.ai「成品／Artifacts」頁（claude.ai 與 Claude Code 做的在同處）
- 與權限模式的關係（接 G8.5）：自己叫它做的新 artifact 發佈時**不跳詢問、不經 auto mode 審核**（因初始僅自己可見）；**Plan Mode 第一次發佈會先問**。見 [[claude-code-auto-mode-permissions]]、[[claude-code-plan-mode-permission-rules-layering]]
- 設定：`CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` 關閉自動開啟；`/config` 可整個關閉 Artifacts；專案 `CLAUDE.md` 的設計設定（顏色、字型、間距）優先於 Claude 自己的選擇

### 2. 更新（最容易踩雷）
- 同一對話內直接說「加一個細項，重新發佈」→ **同一網址**更新，對方開著頁面會直接看到新內容
- 每次發佈存成版本；頁面上方 **Share** 選單可指定別人看哪一版（改到一半可讓對方停在上一版）
- 🔴 **換了對話，沒給網址也沒用 `/artifacts` 附加，會建立新的 artifact 而非更新**（官方原文）。作者自己因此留下三份同名交接書（前兩份隔 6 天、內容 98% 相同，第三份多四成）
- 兩個解法：①把網址貼給它；②`/artifacts` 列出帳號下所有 artifact（從 claude.ai 帳號讀，`/clear` 後仍找得到），`Enter` 附加到目前對話、`o` 瀏覽器開啟、`c` 複製連結
- VS Code 內找不到 `/artifacts`（作者實測），改到「成品」頁找，把網址貼給 Claude
- 與交接檔不同（見 [[claude-code-session-handoff]]）：交接檔給下個對話的 Claude 看「做到哪」；artifact 網址讓它知道「要改哪一頁」

### 3. 分享與權限
| 方案 | 一般存取權可選 |
|---|---|
| Pro、Max | 「僅限您」或「知道連結的任何人」 |
| Team、Enterprise | 「只有受邀的人」「整個組織」「知道連結的任何人」（須管理員開啟對外分享） |

- 「知道連結的任何人」**對方免登入**（作者用無痕視窗驗證）
- 邀請特定人：輸入 email（**beta**），權限三級：可檢視（看、看留言）／留言者（加留言、下載頁面檔案）／可編輯；被邀請者須用該 email 登入 Claude
- 公開後，Claude 在每個對話第一次要改它之前會先問你
- Team／Enterprise：組織內留言可用 **Send to Claude** 或 `@claude`，Claude 會讀留言、回覆、必要時改頁面；個人方案受邀者可留言但不能在留言裡叫 Claude

### 4. 四個樣板（2026-09 起，作者稱 Dashboard 仍 beta）
| | 一般 artifact | Docs | Slides | Design |
|---|---|---|---|---|
| 怎麼改 | 請 Claude 改 | 直接打字、可多人同改 | 逐張直接改、可直接報告 | 畫布上直接改 |
| 帶走 | 傳網址 | Word、PDF、Markdown、Google Docs | PowerPoint、PDF、Google Slides | PDF、PowerPoint、HTML，單畫板 PNG |
| Claude Code 叫法 | 「做成 artifact」 | 「寫成一份文件」 | `/slides` | `/design` |

- 分辨：只要看→一般 artifact；要一起改、要帶走→樣板（人讀→Docs、上台→Slides、先看長相→Design）
- Docs 在 Claude Code 是 connector（`/mcp` 看得到 `claude.ai Claude Docs`）；**Docs 不能用 email 邀請（任何方案）**，Pro／Max 的 Docs 可連結分享、對方須有 Claude 帳號
- Dashboard 需先接資料來源（已連接的 app），詳見 [[claude-dashboards-beta-2026-10]]；動畫另見 [[claude-motion-beta-2026-10]]
- 作者實測（桌面版，單次）：Docs 截圖時已跑 4 分多鐘、Design 約 8 分鐘；Slides 完成後會列出「我自己決定的幾點」（如把系列地圖上待寫的 G8 當成已寫完）；Slides 與 Design 各留下一個空白 `Untitled`，需回成品頁刪除
- `/design` 是 G6 wireframe 的升級版：一次多方向畫板、瀏覽器內點元素即可改字／移位置（自動存檔）、畫板可匯出 PNG／PDF；官方流程「挑一個、調一下、再讓 Claude 實作」。作者帳號沒設定設計系統，配色是 prompt 裡指名的；樣板可接設計系統，React 元件可用 `/design-sync` 同步（作者標為進階、未細講）。工具細節見 [[claude-design-tool]]
- 作者事後重分類：規格書／驗收清單／交接書→Docs、進度會報→Slides、視覺方向／配色→Design、事故調查／試算／圖解→留在一般 artifact

### 5. 即時資料
- artifact 可在每次有人開啟時，透過**看的人自己的** connector 抓最新資料（例：GitHub 未處理 PR）；connector 細節作者留待 G11

## C（關鍵行動）
- [ ] 換對話要改既有 artifact 時，先貼網址或用 `/artifacts` 附加，避免產生同名多份
- [ ] 分享前確認方案可用的存取選項；公司／客戶資料不選「知道連結的任何人」，改用 email 邀請
- [ ] 把重複打的「做成 artifact，用我的配色，放這幾個區塊」寫進 `CLAUDE.md` 或變成 skill（作者下一篇 G10 的主題）
- [ ] 試過 Slides／Design 後回成品頁清掉空白 `Untitled`
- [ ] 以官方文件〈Share session output as artifacts〉核對方案與樣板最新狀態（本條為 2026-10 快照）

## 原始摘要

iT 邦幫忙 Tim Wei，Claude Code 新手篇 9（G9）。重點：artifact＝Claude Code 發佈到 claude.ai 私人網址的網頁，原地更新、版本化；需 Pro 以上＋claude.ai 登入；換對話要給網址否則新建；分享選項因方案而異；四個樣板（Docs／Slides／Design／Dashboard beta）；限制為單頁無後端、外部圖片被擋、較耗 token。來源頁尾的 iThome／iTplus 活動影音廣告（5G 資安、零信任、CipherTech、Nutanix KubeSummit）與作者簡介與主題無關，不收錄。

## 補充資料

**2026-12-15 補充（來源：AI Post Hub〈Anthropic 推出 Claude「Install as App」Beta！把 AI Artifacts 一鍵打包成 Mac／Windows 獨立桌面 App 完整教學〉，2026-11-25，https://www.aiposthub.com/claude-install-as-app-desktop-artifacts-guide-20261125/）**

> 🔴 **原文多為推測語氣、無實測截圖**：設定路徑（Settings → Features／Desktop Beta → 「Install Artifacts as Apps (Beta)」）、安裝視窗選項（名稱、圖示、Compact／Standard／Wide 尺寸）、Installed Apps 管理面板與方案說法（「Anthropic 通常會優先向付費方案推送」）都未經證實，**一律以官方文件為準**。

- **功能（依原文）**：2026-11 Claude Desktop 推出 Install as App（Beta），可把 Artifact 裝成 macOS／Windows 的獨立桌面 App——有自己的視窗與 Dock／工作列圖示、可用 Command+Tab／Alt+Tab 切換；網頁版不能用。在原對話請 Claude 改 Artifact 後，按「Update Installed App」即原地更新
- **權限（依原文）**：可逐項控制剪貼簿讀寫、檔案拖放與匯出、對外網路；純計算或處理敏感資料的工具可關掉網路，資料只留在本機沙盒（但設計階段貼給 Claude 的範例資料仍受方案隱私條款約束，原文建議用假資料測）
- **與其他做法對照（原文整理）**：比單一本機 HTML 好切換、不像 PWA 要先部署到 HTTPS 網域、不像 Electron／Tauri 要寫建置管線與簽章；適合「自己或少數同事天天用、需求常微調、不想管部署」的小工具
- **限制（依原文）**：沙盒內不能跑 Shell、不能背景監控資料夾或碰硬體（要碰本機檔案改用 MCP）；**只能自己安裝使用，產不出 `.dmg`／`.exe` 給沒裝 Claude Desktop 的人**，同事要用得透過分享 Artifact 連結自己安裝；大檔或 GPU 運算不適合；Beta 期間建議在 App 內做「匯出 JSON 備份」
- **原文的 prompt 建議**：要做成桌面 App 時，在提示詞寫明窄視窗（約 420–480px）到寬螢幕的版面、本機狀態保存＋匯出／匯入、鍵盤快捷鍵、深淺色主題；五個範例為報價試算器、個資遮蔽小幫手、會議紀錄轉待辦、開發者格式轉換盒、社群貼文字數預覽
- 與本條正文的關係：正文是「發佈成網址給別人看」，Install as App 是「裝在自己電腦上常用」；更新都要回到原 Artifact 改

**2026-12-15 補充（來源：AI Post Hub〈Claude Apps 一鍵把 Artifacts 變獨立桌面 App！Anthropic 攻佔桌面工作流的商業野心〉，Philo，2026-12-15，https://www.aiposthub.com/claude-apps-artifacts-standalone-desktop-20261215/）**：⚠️ 原文稱此功能為「Claude Apps」，與上段「Install as App」名稱不一致，照原文寫、**未核對官方名稱**；全文多為商業推測（轉換成本、取代小型訂閱工具），無產品細節、無實測，只收治理風險一點。
- **治理風險（作者觀點）**：桌面 App 一旦結合本地檔案、對外 API 或企業內部 MCP 伺服器，使用者不懂程式邏輯又放寬權限，就可能成為影子 IT 破口；多人各自生成同一用途的工具（例：三個不同稅率邏輯的報銷檢核 App）會造成版本不一致與維護債
- **建議做法（作者觀點）**：區分「只在個人本機運算的無狀態工具」與「會對外連線或讀寫公司資料的受控工具」；涉及金額、法務、對外報價的工具先經主管或資安確認邏輯，再在部門統一使用，並定期審計與集中備份

**2026-12-15 補充（來源：AI Post Hub〈Claude Install as app 是什麼？把聊天成果變 Mac／Windows 小工具，免費帳號也能試〉，Philo，2026-11-26，https://www.aiposthub.com/claude-install-app-20261125/ ）**：依官方公告 2026-11-24（claude.com/resources/articles/install-as-app）整理，作者明說非實測、本庫未對一手核對。
- **入口與條件**：打開作品 → Share 選單 →「Install as app」；用目前 Claude 帳號、不需 API 金鑰或自行封裝簽署；**所有方案（含免費）逐步開放**；開啟時**需連網並登入 Claude**、不能離線；App 呼叫 Claude 會**計入原方案額度**；**Claude Docs／Slides／Sheets 不支援安裝**
- **三層權限（官方分類）**：預設＝只能做瀏覽器內做得到的事；應用程式權限＝置頂視窗、全域快捷鍵、通知、選單列／系統匣；**完整電腦存取＝可執行程式、讀改刪檔案且不再逐次詢問**
- **授權只涵蓋當前版本**：每次更新（含自己的修改）都重新要求授權；但作品若有部分來自外部網站，那部分**可能不經詢問就變動**
- **誰能給完整存取**：個人帳號只能給自己做的作品；Team／Enterprise 可給同組織成員做的作品；**Anthropic 安裝前不審查作品**
- **組織設定**：Team 預設開、但完整電腦存取預設關；Enterprise 需擁有者開啟；HIPAA-ready 組織與混合部署不可用
- 🔴 **與上方 11-25 補充段衝突、兩說並列（以官方文件為準）**：上段依前一篇原文寫「沙盒內不能跑 Shell」；本篇與下方 kocpc 篇都說有「完整電腦存取」一層可執行程式、讀寫檔案。上段的權限項目（剪貼簿、檔案拖放、對外網路）也與本篇三層分類不同

**2026-12-15 補充（來源：電腦王阿達〈Claude 推出 Install as app 功能，用 AI 生成的工具可直接安裝到電腦！免費用戶也能使用〉，Rocky，2026-11-25，https://www.kocpc.com.tw/archives/704598 ）**：轉述同一份官方公告，未實測；「軟體商難存活」屬作者評論不收。
- **安裝位置**：Mac 在「應用程式」內的 Claude Apps 資料夾（可 Spotlight、固定 Dock）；Windows 在開始功能表 Claude Apps 資料夾或桌面捷徑
- **背景執行**：有選單列／系統匣圖示的 App 關窗後仍在背景跑；Mac 用 Cmd+Q 或從 Dock 結束，Windows 從系統匣選「Exit」
- **權限細節**：拒絕過的權限持續拒絕直到自己改；Free／Pro／Max／Ultra 中自己以外都算「組織外」，有組織外程式碼或無法確認作者時一般不給完整存取
- **解除安裝**：Claude 桌面版 File > Apps → 選 App → Uninstall，已給的權限一併撤銷、原 Artifact 保留
- **方案表**：Free／Pro／Max／Ultra 測試版陸續推出；Team 預設開（完整存取需管理員開）；Enterprise 預設關，擁有者到 Organization settings > Artifacts 開啟；HIPAA-ready／混合部署不可用
- **示範 App（Anthropic 員工製作）**：Linnet（分層影像編輯器）、Phosphor（檔案管理員）、Sift（依資料夾規則整理檔案）、Tern（內建 Claude 的終端機）、Vitals（選單列效能監看）
- 🔴 **更新方式兩說並列（以官方文件為準）**：本篇說 App 與原 Artifact 是同一份內容、**改 Artifact 會自動更新、不用重裝**（上方 aiposthub 11-26 篇也寫「已安裝的應用程式會自動更新」）；上方 11-25 補充段寫要按「Update Installed App」

**2026-12-15 補充（來源：AI Post Hub〈Claude Explore 怎麼用？把同事的 AI 作品變成自己的工具，複製資料前先看權限〉，Philo，2026-12-11，https://www.aiposthub.com/claude-explore-artifacts-team-public-copy-permissions-guide/ ）**：Explore 測試版 2026-12-09 推出；整理型二手文，作者明說改作流程非實測。
- **兩個入口**：公司探索頁（Team 預設開、Enterprise 預設關需擁有者在 Organization settings > Artifacts 啟用，前提是 artifacts 與組織內分享已開）；Everyone 公共精選（Anthropic 挑選、免登入可瀏覽，但不能在別人作品裡呼叫 Claude、連接應用、下載或存變更；**歐盟與英國不可用**）。支援網頁與 Desktop，**手機 App 不支援**；HIPAA-ready 不可用
- **找得到≠打得開≠能複製**：公司頁只顯示你原本就能開的作品，不會解鎖其他部門私人內容；搜尋只比對標題、描述、分類
- 🔴 **「Make your own」複製規則**：公司作品副本**可能帶走原始檔案與複製者看得到的已儲存資料**；公共作品副本不帶已儲存資料；留言、部分上傳檔不複製。要分享方法就先做只有假資料的範本
- 🔴 **收不回副本**：從探索頁移除只降低可見度、原連結可能仍可用；停止分享原作也不會刪掉已建立的副本
- **直接開原作會動到共用資料**：Contributor 以上可改儲存資料、其他人看得到；只想試用先做自己的版本
- **Claude picks 推薦**：約每天更新一次、**吃帳號原有用量**，可能用職務、作品活動與開啟記憶時的工作脈絡；可關閉。能點改作不等於取得商用或轉售授權

## 相關連結

- [[claude-code-newbie-guide]] — 同系列 G1（Claude Code 從零開始）
- [[claude-code-session-handoff]] — 同系列 G5：交接檔 vs artifact 網址的分工
- [[claude-code-plan-mode-permission-rules-layering]] — 同系列 G8：Plan Mode 第一次發佈會先問
- [[claude-code-auto-mode-permissions]] — 同系列 G8.5：自建新 artifact 不經 auto mode 審核
- [[claude-design-tool]] — `/design` 與 Claude Design 樣板
- [[claude-dashboards-beta-2026-10]] — Dashboard 樣板（需接資料來源，不含 Free）
- [[claude-motion-beta-2026-10]] — 同批 Artifacts 動畫範本（Team／Enterprise beta）
