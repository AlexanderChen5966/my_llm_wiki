---
title: "Skills over MCP 是什麼？Anthropic 讓 MCP 伺服器自帶操作手冊，Claude 與 Claude Code 完整教學"
source: "https://seo.whoops.com.tw/claude-skills-over-mcp/"
author:
  - "[[Sliven 褚崇名]]"
published: 2026-11-27
created: 2026-11-30
description: "Anthropic 在 2026 年 11 月 24 日推出 Skills over MCP 公測（SEP-2640），同步將 MCP Tasks 與 Elicitation 轉為正式版。拆解遠端伺服器如何連同工具交付 SKILL.md 工作流、Claude Code 2.1.332 斜線指令與 PreSkillShellCommand 攔截機制，並對照本機 Skills、CLAUDE.md 與 AGENTS.md 分工。"
tags:
  - "clippings"
status: "inbox"
---
文章目錄（共 24 節）

## 先看重點

摘自本文

- 假設一個電商伺服器提供商品、庫存、佈景主題、折扣四組工具，Claude 知道每個工具的參數，卻不知道店家的上架流程是先建商品、再設庫存警示，然後套用哪個版型。

	[為什麼需要 Skills over MCP？工具清單說明不了流程](#%E7%82%BA%E4%BB%80%E9%BA%BC%E9%9C%80%E8%A6%81-skills-over-mcp%E5%B7%A5%E5%85%B7%E6%B8%85%E5%96%AE%E8%AA%AA%E6%98%8E%E4%B8%8D%E4%BA%86%E6%B5%81%E7%A8%8B)
- Skills over MCP 處理的是另一個問題，流程知識放在哪裡、由誰更新。

	[為什麼需要 Skills over MCP？工具清單說明不了流程](#%E7%82%BA%E4%BB%80%E9%BA%BC%E9%9C%80%E8%A6%81-skills-over-mcp%E5%B7%A5%E5%85%B7%E6%B8%85%E5%96%AE%E8%AA%AA%E6%98%8E%E4%B8%8D%E4%BA%86%E6%B5%81%E7%A8%8B)
- HTTP 是 Claude Code 的 MCP 文件建議的遠端傳輸方式，也是雲端服務支援最廣的一種。

	[Claude Code 2.1.332 實作：加入伺服器並呼叫 server:skill](#claude-code-21332-%E5%AF%A6%E4%BD%9C%E5%8A%A0%E5%85%A5%E4%BC%BA%E6%9C%8D%E5%99%A8%E4%B8%A6%E5%91%BC%E5%8F%AB-serverskill)

### 檢查網站的 SEO 基礎

從網站網址開始，檢視可讀性與頁面基礎訊號。

- 檢查標題與搜尋摘要標記
- 核對 canonical 與索引指令
- 整理公開 HTML 的待改善項目
[免費檢查網站](https://seo.whoops.com.tw/free-seo-audit/)

Skills over MCP 在 2026 年 11 月 24 日進入 Public Beta。從這一天起，MCP 伺服器可以把 `SKILL.md` 操作手冊連同工具一起交給 Claude 與 Claude Code，Claude 只在任務需要時載入這份手冊，手冊也跟著伺服器一起更新。Anthropic 選在 Model Context Protocol（MCP）推出滿兩年的這一天， [一次發布四項更新](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) 。Tasks 與 Elicitation 轉為正式版，分別負責長時間的背景執行與執行途中的人工確認。File Uploads 還沒上線，之後會讓 PDF、試算表與圖片直接送進伺服器。

MCP 現在每月有超過 7 億次 SDK 下載，Claude 上的連接器超過 10,000 個，協定卻一直少了一塊。伺服器只告訴模型「我有哪些工具」，沒有教模型碰到某個情境時，這些工具要怎麼依序串成一道完整流程，Skills over MCP 補的就是這一段。Anthropic 的說法是，Claude 現在可以像對待另一個 [AI Agent](https://seo.whoops.com.tw/what-is-ai-agent/) 一樣對待 MCP 伺服器，向它學習做法、把工作交辦給它，並在過程中交換輸入與檔案。便利的代價是指導內容改由伺服器端控制，授權連線等於同意第三方隨時更新這份操作手冊。

如果你偏好直接看兩分鐘重點與指令拆解，可以先看這支橫式完整版解說影片：

![MCP 伺服器自帶操作手冊！Skills over MCP 實作教學、Claude Code 2.1.332 指令與 3 道必做防線（點擊載入 YouTube 影片）](https://i.ytimg.com/vi/T70pyoLUSG4/hqdefault.jpg)

## 為什麼需要 Skills over MCP？工具清單說明不了流程

工具的名稱與說明能讓 Claude 知道某個伺服器做得到什麼，卻涵蓋不了特定情境該怎麼處理。假設一個電商伺服器提供商品、庫存、佈景主題、折扣四組工具，Claude 知道每個工具的參數，卻不知道店家的上架流程是先建商品、再設庫存警示，然後套用哪個版型。過去這類知識只能靠使用者在對話裡反覆貼說明，或由伺服器開發者塞進 Server Instructions。

Server Instructions 這條路早已塞不下。它是伺服器在 `initialize` 回應中一併送出的文字，長度有實際上限， [SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension) 的問題陳述直接點名，像 875 行的複雜工作流根本放不進這個通道。

同一份問題陳述還記錄了兩個長期亂象。其一是散落的發布與安裝，伺服器和「教 Agent 使用它的 Skill」分開版控、分開探索、分開安裝，使用者從 Registry 裝了一個伺服器，不會知道還有配套的 Skill 存在。其二是各自為政的變通做法，沒有共通慣例時，多個實作各自發明 URI 結構，在權威、路徑與子資源定址上互不相容。

Context Window 的壓力則來自工具定義。工具定義會一直佔用上下文，連的伺服器一多，留給實際工作的空間就被壓縮。Anthropic 過去一年用 Tool Search 把工具定義改為需要時才載入，先壓低了工具定義的體積。Skills over MCP 處理的是另一個問題，流程知識放在哪裡、由誰更新。

這套傳送慣例在規格層級已經定案。討論的起點是 SEP-2076 提出的疑問，既有的 MCP 原語夠不夠用。負責的 Skills Over MCP 工作小組在 2026 年 2 月 1 日以 Interest Group 的形式成立，4 月 16 日轉為 Working Group，9 月 13 日 SEP-2640 以 Final 狀態合併， [工作小組章程的變更紀錄](https://modelcontextprotocol.io/community/working-groups/skills-over-mcp) 把這三個時間點都留了下來。規格定案兩個多月後，Claude 端的 Public Beta 才在 11 月 24 日登場。

### SEP-2640 的設計：用既有的 Resources 傳送 Skill

SEP-2640 的正式名稱是 Skills Extension，擴充識別碼為 `io.modelcontextprotocol/skills`，設計上不新增任何傳輸方式，只定義一套用 MCP 既有 Resources 傳送 Skill 的慣例。Skill 本身是一個目錄，根目錄必定有 `SKILL.md`，檔案開頭是 YAML frontmatter，至少包含 Agent Skills 規範要求的欄位。目錄裡還可以放參考文件、指令稿、範例與素材，目錄裡的每個檔案都是一個 MCP Resource。

Skill 格式本身完全交給 Agent Skills 規範，從目錄結構、命名規則到漸進載入模型都由它決定，SEP-2640 只定義傳輸綁定，Agent Skills 日後改版會自動適用。伺服器也可以改用自己領域慣用的 URI scheme，SEP 舉的例子是 `github://owner/repo/skills/refunds/SKILL.md`，URI 末段等於 Skill 名稱這類結構限制照樣成立。

慣用的 URI 寫法是 `skill://<skill-path>/<file-path>`，例如 `skill://pdf-processing/SKILL.md`、`skill://pdf-processing/references/FORMS.md` 與 `skill://pdf-processing/scripts/extract.py`。路徑末段必須等於 frontmatter 宣告的 Skill 名稱，所以光看 URI 就能知道 Skill 叫什麼，不必先讀內容。前面的段數是伺服器自訂的組織前綴，可以依領域、團隊或版本分層。以 `skill://acme/billing/refunds/SKILL.md` 來說，refunds 是 Skill 名稱，acme 與 billing 是前綴。

傳輸層只定義了三個方法，其餘能力全部沿用既有的協定介面。

| 方法 | 必要性 | 作用 |
| --- | --- | --- |
| `skills/list` | 宣告此擴充的伺服器必須實作 | 列出伺服器提供的 Skill，每一筆帶有描述與各檔案的 SHA-256 摘要。目錄很大或動態產生的伺服器可以回傳空清單或部分清單 |
| `skills/get` | 必須實作 | 依 URI 取回單一 Skill 的項目，包含中繼資料與摘要，沒出現在任何清單裡的 Skill 也找得到 |
| `resources/directory/read` | 選填 | 列出某個目錄 Resource 的直接子項，讓 Agent 逐層瀏覽 Skill 的支援檔案 |

`skills/get` 的存在保證了一件事，Skill 不一定要出現在清單裡才算數。Skill 的 URI 可以直接透過 Resources 讀取，主機必須支援只憑一個 URI 就載入 Skill，URI 的來源可以是 Server Instructions、另一個 Skill 或使用者本人。已經把 MCP Resources 當成虛擬檔案系統在用的主機，可以比照本機檔案系統上的 Skill 來使用 MCP 送來的 Skill。

![Skills over MCP 運作架構](https://seo.whoops.com.tw/_astro/claude-skills-over-mcp-architecture.D9aqyGUp_a74Qt.webp)

圖說：Skills over MCP 運作架構。MCP 伺服器同時提供工具定義與 Skill 目錄，Claude 透過 `skills/list` 發現可用的 `SKILL.md`，需要時再經由 `skills/get` 取得該 Skill 的項目，讀取完整工作流與參考檔案。

漸進載入（Progressive Disclosure）的模型沿用 Agent Skills 規範，SEP-2640 沒有另行定義。Claude 只在任務需要時才讀取某個 Skill，平時只有名稱與描述佔用上下文，完整的 `SKILL.md` 與參考檔案要等用到才讀。Skill 內容可以是最佳實務、逐步流程，甚至是針對使用者帳號或組織調整的 Playbook，更新則跟著伺服器走。開發者把工具與指導一起出貨，使用者沒有任何東西需要自行安裝。

首批應用都由服務供應商自己維護。Shopify 的 Skill 協助 Claude 從頭到尾設計並更新商家的線上商店，HubSpot 的 Skill 在 Claude 裡完成客戶導入與設定，Atlassian 的 Skill 則讓 Claude 運用深層的組織脈絡進行洞察與工作分析。Carta 打算讓 Claude 從上傳的文件起草並發行股權，公告將它標示為即將支援。

## 本機 Skills、CLAUDE.md、AGENTS.md 與 Projects 各自負責什麼？

Skills over MCP 出現後，Claude 的事先指導多了五個常見的位置，差別在誰持有內容、何時載入，以及由誰負責更新。

| 載體 | 存放位置與維護者 | 載入時機 | 適用情境 | 更新方式 |
| --- | --- | --- | --- | --- |
| 本機 Skills | Claude Code 的 `.claude/skills/<名稱>/SKILL.md`，個人或團隊維護 | 依描述，任務需要時 | 個人與團隊的重複工作流 | 隨檔案或原始碼庫更新 |
| Skills over MCP | 遠端 MCP 伺服器，伺服器開發者維護 | 依描述，任務需要時 | 操作某項外部服務的多步驟流程 | 隨伺服器更新，免安裝 |
| CLAUDE.md | 專案根目錄或使用者設定目錄，專案擁有者維護 | 每次對話 | 專案慣例、常用指令、禁止事項 | 隨原始碼庫提交 |
| AGENTS.md | 專案根目錄，專案擁有者維護 | 每次對話，依代理支援而定 | 給多種編碼代理共用的規則 | 隨原始碼庫提交 |
| Claude Projects | Project 的指示與知識檔案，個人維護 | 每個對話 | 靜態背景知識與個人偏好 | 手動更新 |

本機 Skills 與 Skills over MCP 用的是同一種格式，差別在誰持有。Anthropic 的 [Agent Skills 說明](https://support.claude.com/en/articles/12512176-what-are-skills) 把 Skill 定義成一個資料夾，裡面裝著指示、指令稿與資源，Claude 會依任務動態載入。在 Claude Code 裡，本機 Skill 放在 `.claude/skills/<名稱>/SKILL.md`。它適合你或團隊自己的流程，例如公司內部的發布檢查、特定的程式碼審查順序，因為內容只有你們在意，也沒有對應的外部服務可以代為託管。

專案規則檔處理的是在這個原始碼庫裡工作要遵守什麼，每次對話都會載入，內容因此要短。Claude Code 讀的專案指示寫在 CLAUDE.md，設定方式在 [CLAUDE.md 教學](https://seo.whoops.com.tw/claude-md/) 有完整示範；想讓多家編碼代理共用同一份規則，則該讀 [AGENTS.md 是什麼](https://seo.whoops.com.tw/what-is-agents-md/) 。Claude Projects 提供的是對話一開始就載入的靜態背景知識，Project 的指示與知識檔案在每個對話都會帶上，適合不常變動的資料。

持有者也可以是組織本身。Team 與 Enterprise 方案的 Owner 可以代成員發布 Skill，發布後會自動出現在每位成員的技能清單，並能設定為預設啟用或停用。技能目錄裡則有 Notion、Figma、Atlassian 等合作夥伴製作的技能，設計上要搭配各自的 MCP 連接器使用。

判斷內容該放哪裡，先看變更由誰負責。每次對話都得遵守的短規則，寫進 CLAUDE.md 或 AGENTS.md，跟著原始碼庫一起提交。只有特定任務才用得到、步驟又長的流程，做成 Skill。流程若是為了操作某個外部服務，而該服務的開發者願意代為維護，交給 Skills over MCP 最省事，代價是版本由伺服器端控制。

## 同場轉正式版：Tasks、Elicitation 與 File Uploads

Skill 處理的是怎麼做，執行過程中發生的事則由同場發布的三項擴充接手。進入產品環境的 Agent，任務越來越長、後果越來越重，過去的工具呼叫卻有一條硬限制，必須跑完，Claude 才能繼續。

### Tasks：長工作交給伺服器在背景執行

Tasks 讓伺服器把耗時的操作、甚至整段 Agent 迴圈放到背景執行，Claude 繼續處理對話裡的其他事，結果完成後再回頭接手。ZoomInfo 是官方舉的例子，透過 Tasks，它能跑更深入的客戶與聯絡人研究，這類工作以前需要拆成好幾個提示詞才做得完。對使用者來說，一段等待取代了來回好幾輪。對伺服器開發者來說，則不必為了避免逾時把工作拆成多次呼叫。

Claude Code 2.1.332 的更新日誌也記了一筆與 Tasks 相關的修正。伺服器回傳的 task ID 先前超過 128 個字元，工具呼叫會以 malformed task handle 失敗，修正後長度放寬到 1,024 個字元。自建伺服器在設計 task ID 時，長度上限以此為準。

### Elicitation：高風險操作前由伺服器暫停詢問

有些動作需要使用者點頭，例如花錢或刪資料，Elicitation 讓伺服器在執行途中暫停，用表單或連結向使用者要輸入，收到之後從暫停處繼續。Supabase 用它在使用者建立付費專案前確認費用，執行破壞性 SQL 前也要再確認一次。Railway 在移除服務這類可能無法復原的變更前先詢問。GitHub 的例子更嚴格，Agent 要刪除原始碼庫之前，得讓使用者親手輸入原始碼庫名稱。

過去伺服器只有兩種選擇，把高風險動作包成一般工具呼叫，交給客戶端的權限提示把關，或者根本不提供該功能。有了 Elicitation，確認的內容可以由最了解風險的伺服器自己設計，GitHub 要求親手輸入原始碼庫名稱就是一例。這一層確認由伺服器端發起，Claude Code 執行工具呼叫時的權限模式與 Plan Mode 則是另一道關卡， [Claude Code 權限與 Plan Mode 教學](https://seo.whoops.com.tw/claude-code-permissions-plan-mode/) 有完整的設定步驟。

### File Uploads：檔案不再經過 Context Window

File Uploads 擴充讓 Claude 把檔案直接交給 MCP 伺服器，PDF、試算表與圖片都不必先轉成文字放進上下文。這項功能仍在預告階段，Anthropic 只說會在 Claude 與 Claude Code 上陸續推出。

![Skills over MCP、Tasks、Elicitation、File Uploads 與本機 Skills 比較矩陣](https://seo.whoops.com.tw/_astro/claude-skills-over-mcp-ecosystem-matrix.BpNSA_0Y_arSYw.webp)

圖說：Skills over MCP、Tasks、Elicitation、File Uploads 與本機 Skills 的比較矩陣，列出各自解決的問題、是否需要伺服器支援，以及方案資格。

四項功能都需要伺服器端實作對應的能力，本機 Skills 則由 Claude 直接讀檔，不經過任何伺服器。它們都屬於開放的 MCP 規格與其擴充，一個支援它們的伺服器在任何相容的客戶端都能運作，不綁 Claude。

### 過去一年的四項基礎強化

Tool Search 讓工具定義只在需要時載入，Anthropic 公布的效果是在多伺服器環境下減少超過 85% 的上下文佔用。無狀態的 Streamable HTTP 讓伺服器不必保存工作階段狀態，Claude 全線產品都支援，規模放大時比較容易維持可靠度。Enterprise Managed Auth 擴充讓管理員授權一次，使用者就會自動連上受支援的伺服器。MCP Apps 擴充把完整的介面帶進 Claude，可顯示在對話旁或全螢幕。

MCP 本身是由 Agentic AI Foundation 託管的開放標準，規格、SDK 與客戶端支援都來自社群的貢獻。Anthropic 在公告結尾把這兩年的進展歸功於撰寫規格、打造 SDK、上架伺服器與加入客戶端支援的維護者、貢獻者與開發者。

## 誰能用？方案資格與 Claude 的開啟方式

四項功能在各方案的開放進度不一致，差異集中在預設值與管理員權限。

| 功能 | Pro / Max / Ultra | Team | Enterprise |
| --- | --- | --- | --- |
| Skills over MCP | 預設開啟 | 管理員啟用後可用 | 即將開放 |
| Tasks | 正式可用 | 陸續推送 | 陸續推送 |
| Elicitation | 正式可用 | 陸續推送 | 陸續推送 |
| File Uploads | 即將推出 | 符合資格的方案即將推出 | 符合資格的方案即將推出 |

免費方案沒有出現在這次公告的任何一列。Team 方案的管理員需要先啟用，成員才看得到 Skills over MCP，Enterprise 則標示為即將開放。一般 Agent Skills 的狀況不同，Anthropic 的說明是 Free、Pro、Max、Ultra、Team 與 Enterprise 都能使用，前提是開啟程式碼執行功能。遠端伺服器隨工具交付的 Skill，公告目前只寫到上表的付費方案。

Claude 網頁版、Claude 桌面版與 Claude Code 都在支援範圍內，Pro、Max、Ultra 的帳號不必自行安裝任何東西。要查看技能目錄，從帳號選單的「Customize > Skills」進到技能頁面，點加號再選 Browse skills 就能打開。

連接器的驗證方式由伺服器決定，走 OAuth 或 Token 的伺服器在授權完成之後，使用方式完全相同。

1. 進入「設定 > 連接器」頁面，從目錄挑選支援 Skills 的伺服器，或加入自訂的遠端 MCP 網址。
2. 完成 OAuth 授權，或貼上伺服器發給你的 Token。
3. 回到對話直接描述任務，Claude 會依 Skill 的描述判斷是否需要載入，需要時才讀取完整的 `SKILL.md`。
![Claude 與 Claude Code 的 MCP 連接器與斜線選單操作步驟](https://seo.whoops.com.tw/_astro/claude-skills-over-mcp-ui-walkthrough.7zUYZCbR_1tfvGm.webp)

圖說：Claude 與 Claude Code 的四步操作指引，左側為 Anthropic 官方文件的 Skills 與 Tasks 圖示，右側依序列出確認方案與版本、在 Customize 的 Skills 與 Connectors 頁面或以 `claude mcp add` 加入遠端伺服器、從斜線選單以 `server:skill` 格式辨識遠端技能，以及把高風險與長耗時動作交給 Elicitation 與 Tasks。

## Claude Code 2.1.332 實作：加入伺服器並呼叫 server:skill

[Claude Code](https://seo.whoops.com.tw/claude-code/) 的操作都在終端機完成，遠端伺服器用 `claude mcp add` 加入，名稱與網址依序接在指令後面。HTTP 是 [Claude Code 的 MCP 文件](https://code.claude.com/docs/en/mcp) 建議的遠端傳輸方式，也是雲端服務支援最廣的一種。

```
# 確認版本
claude --version

# 基本語法
claude mcp add --transport http <name> <url>

# 實際範例：連接 Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 需要 Bearer Token 的私有伺服器
claude mcp add --transport http private-api https://api.example.com/mcp --header "Authorization: Bearer your-token"
```

指令成功時會印出設定已寫入的訊息，接著用 `claude mcp list` 確認連線狀態。`claude mcp get <name>` 顯示單一伺服器的細節與核准狀態，清單裡每個伺服器旁邊的健康狀態各有明確的意義。從 Pending approval 到 Blocked by enterprise managed policy 這四種狀態回報的是設定上的決定，Claude Code 不會為了顯示它們去連線。

| 顯示狀態 | 意義 | 處理方式 |
| --- | --- | --- |
| Connected | 已成功連線 | 不需處理 |
| Needs authentication | 尚未完成驗證 | 先完成 OAuth 授權 |
| Failed to connect | Claude Code 連不上該伺服器，與 list 指令本身無關 | 檢查網址是否正確、伺服器是否仍提供服務 |
| Pending approval | 專案範圍的伺服器尚未核准 | 在該專案執行 `claude` 完成審核並批准 |
| Rejected | 被 disabledMcpjsonServers 設定拒絕，只在 `claude mcp get` 顯示 | 調整該設定或請管理員處理 |
| Disabled for this project | 被專案的 disabledMcpServers 清單停用 | 從 /mcp 重新啟用 |
| Blocked by enterprise managed policy | 組織的某條政策拒絕此伺服器 | 向管理員確認是哪條政策 |

`claude mcp` 底下的子指令不止 add 與 list。`claude mcp add-json` 直接讀取一段 JSON 設定，`claude mcp login` 與 `claude mcp logout` 管理 OAuth 憑證，`claude mcp reset-project-choices` 則重設 `.mcp.json` 的核准記錄。

用 JSON 設定伺服器時，帶有 `url` 的項目必須標明 `"type": "http"`，SSE 與 WebSocket 傳輸則分別填入 `sse` 與 `ws`。沒有 `type` 的項目會被當成 stdio 伺服器，Claude Code 會跳過它並回報錯誤。

MCP 規格把這種傳輸稱為 streamable-http，所以 `streamable-http` 也可當成 `http` 的別名，從伺服器文件複製來的設定不必修改。部分服務只提供已淘汰的 SSE 端點，同樣用 `--transport http` 加入即可。2.1.265 之後的版本會先嘗試 HTTP，伺服器不接受時自動改用 SSE，要強制走 SSE 則明確指定 `--transport sse`。

預設的 scope 是 local，只對你在這個專案生效。要讓整個團隊共用，加上 `--scope project`，設定會存進專案根目錄的 `.mcp.json`，提交到原始碼庫即可。成員拉下來之後要經過一次審核批准，伺服器才會連線。

移除遠端伺服器時，Claude Code 會刪掉本機保存的 OAuth Token 與客戶端註冊資料，但不會向授權伺服器撤銷。需要完整撤銷，先執行 `claude mcp logout <name>`，再執行 `claude mcp remove <name>`。

### 用斜線選單呼叫 server:skill

來自 MCP 伺服器的 Skill 在 2026 年 11 月 25 日加入 Claude Code，對應版本為 2.1.332， [Claude Code 更新日誌](https://code.claude.com/docs/en/changelog) 把這項功能標為 beta。連上的伺服器若提供 Skill，輸入 / 時選單會以 `server:skill` 的格式列出。例如伺服器叫 notion、Skill 叫 quarterly-planning，選單項目就是 /notion:quarterly-planning。其他來源的 Skill 維持原名，不加前綴，兩者在選單裡一眼就能分辨。

不透過選單也行，直接描述任務，Claude 一樣會在判斷需要時載入 Skill。選單的用處是在你已經知道要跑哪道流程時明確指定，省去 Claude 自行判斷的步驟。2.1.331 與更早的版本沒有這項支援，/ 選單裡不會出現 `server:skill`，執行 `claude --version` 發現版本太舊就先更新。

## 資安與治理：PreSkillShellCommand 與巢狀 Skill 的重新同意

Skills over MCP 把流程指導的撰寫權交給遠端伺服器，風險也從這裡產生。Claude Code 的 MCP 文件在說明安裝之前就提醒，連接前先確認自己信任每個伺服器，會抓取外部內容的伺服器可能讓你暴露在 Prompt Injection 的風險中。Skill 讓這句提醒的分量更重，因為一份 `SKILL.md` 本身就是給模型照做的指示。過去惡意指示得藏在工具回傳的資料或說明文字裡，現在整份指導內容直接由伺服器送來。

更麻煩的是 Skill 可以夾帶 inline shell 指令。Agent Skills 允許在內文寫入要執行的命令，Skill 或指令載入時，這些命令會跟著在你的終端機執行。Skill 又隨伺服器更新，你審閱過的內容，下一次連線可能已經換掉，看過一次並不能當成長期的依據。

![Claude Code 的 MCP 指令與 PreSkillShellCommand 安全攔截流程](https://seo.whoops.com.tw/_astro/claude-skills-over-mcp-cli-security.kqrFY5k9_iYoDJ.webp)

圖說：左側為 Claude Code 2.1.330 終端機執行 `claude mcp` 指令的實測輸出，以及升級後 /shopify:design-store 遠端技能與 /local-deploy-check 本機技能在斜線選單的對照。右側為 `PreSkillShellCommand` 在設定檔 `hooks` 區段的設定範例，以及 Shell 攔截、巢狀同意與高風險確認三項治理邊界。

### PreSkillShellCommand：載入時檢查 inline shell 指令

2.1.332 同時新增 `PreSkillShellCommand` 這個 Hook 事件，讓上述風險多一道固定關卡。它的觸發時機是 Skill 或指令載入的當下，用途是檢查其中的 inline shell 指令，並在有疑慮時拒絕執行。設定方式是在 Claude Code 設定檔的 `hooks` 區段註冊這個事件，Hook 回傳拒絕，該技能夾帶的命令就不會跑。圖右的範例把事件掛上一支外部的檢查指令稿，實際的比對規則由團隊自己的政策決定。

攔截規則不該交給 Claude 自行判斷。團隊統一在設定檔註冊事件並派送給所有成員，要攔截的命令類型由團隊政策決定，例如對外連線、寫入 shell 設定檔或修改權限。

- 用 `claude --version` 確認每一位成員的版本都在 2.1.332 以上。
- 把 `PreSkillShellCommand` 寫進共用的設定檔，列出一律攔截的命令類型，並將設定檔提交到原始碼庫。
- 逐一檢查已連上的伺服器，確認它會抓取哪些外部內容、Skill 多久更新一次。
- 伺服器若有 Elicitation，實際觸發一次高風險操作，確認表單確實會跳出。
- 在 /mcp 核對成員自行加入的伺服器，未經核准的先登出再移除。

### 巢狀 Skill 必須重新取得同意

SEP-2640 允許 Skill 目錄裡再放入下一層 Skill，並為這種巢狀結構訂下三條規則。從外層 Skill 的角度看，內層 Skill 的目錄與檔案只是一般支援檔案，讀取它就是讀取一般的 Markdown，主機不得對其中的 frontmatter 生效。核准一個 Skill 只代表核准它本身，對裡面巢狀的 Skill 沒有任何表示。要把巢狀 Skill 當成一個獨立的 Skill 載入，必須重新取得使用者明確的同意，外層的核准不能替代。啟用之後，它的 frontmatter 才會以一般 MCP Skill 的規則生效。

退款流程是最容易理解的例子。你同意載入退款處理 Skill，不代表同意它資料夾裡還包著一個自動核准退款 Skill，主機必須再問一次。發布則維持平面，巢狀 Skill 和其他 Skill 一樣，透過自己的 `skills/list` 項目或明確參照發布，清單裡不會標記誰巢狀在誰底下，光看清單看不出層級。

`skill://` 的第一段依 RFC 3986 屬於 authority，在這個慣例下沒有任何語意，主機不得對它做 DNS 或網路解析。Skill 的身分也不取決於 scheme，主機不能只因為 URI 帶著 `skill://` 就認定它是 Skill，必須以 `skills/list` 的項目或明確參照為準，再由 `skills/get` 向伺服器確認。

### 企業端目前能管到哪一層

企業端目前能做到的是以整個伺服器為單位的允許與拒絕。組織政策拒絕的伺服器會顯示為 Blocked by enterprise managed policy，被允許清單、拒絕清單或其他受管 MCP 設定擋掉的伺服器，則直接從 `claude mcp list` 與 `claude mcp get` 的結果中消失。以單一 Skill 為單位的允許清單，公告與文件都尚未提及。

Anthropic 的 Agent Skills 說明也寫明，Enterprise 方案可以開啟技能掃描，檢查上傳的技能與外掛是否含惡意內容。遠端 MCP 伺服器送來的 Skill 是否納入掃描，那篇說明沒有交代。在單一 Skill 級別的管控出現之前，企業導入時等於信任伺服器供應商的每一次更新，供應商的 Skill 品質與更新頻率應該和它的資安政策一起評估。

## 什麼情況該把自家 SOP 做成 MCP Skill？

服務提供者或平台團隊在考慮要不要把自家 SOP 做成 MCP Skill 時，先看流程多久改一次。每月都在調整的作業，交給使用者放進 CLAUDE.md 或本機 Skill，很快就會跟不上，放在伺服器端隨版本更新才合理。一年改不了幾次的靜態知識，做成說明文件或 Project 知識檔的成本更低。

流程要不要跨介面使用，決定內容該放在伺服器端還是使用者端。同一套流程若要同時在 Claude 網頁版、桌面版與 Claude Code 使用，放在伺服器端寫一次就夠。若只在某一個專案的編碼工作裡用到，本機 Skill 順手得多，也省去架設與維護伺服器的成本。

流程會不會碰到付款、刪除、對外發訊這類高風險動作，則決定伺服器端要不要一併實作 Elicitation。要的話，自建伺服器可以在關鍵步驟要求人工確認，把確認的內容與稽核軌跡留在自己這端。

決定自建之後，官方的 mcp-server-dev 外掛可以幫你起頭。在終端機啟動 Claude Code，輸入 /plugin install mcp-server-dev@claude-plugins-official 安裝外掛，再執行 /mcp-server-dev:build-mcp-server，Claude 會詢問使用情境，並替你產生遠端 HTTP 或本機 stdio 伺服器的骨架。安裝時若回報找不到 marketplace，先用 /plugin marketplace add anthropics/claude-plugins-official 加入官方市集再重試。伺服器上線後，可以提交到 Anthropic Directory，目錄裡的連接器與 Claude Code 共用同一套 MCP 基礎架構，任何列在目錄上的遠端伺服器都能用 `claude mcp add` 加入。

導入前的盤點可以很具體。先列出團隊目前正在用的 MCP 伺服器，用 `claude mcp list` 確認每一個的連線狀態，再輸入 / 看哪些伺服器已經帶著 Skill 出現在選單裡。已經提供 Skill 的伺服器，挑一個低風險的任務實際跑一次，確認 Claude 載入的是預期的那一份。這份紀錄就是日後供應商更新 Skill 時的對照基準，也是 `PreSkillShellCommand` 攔截規則該寫多嚴的依據。

## Skills over MCP 常見問題

### Skills over MCP 和外掛打包有什麼不同？

外掛把 Skill、伺服器、子代理與設定打包成單一安裝物件，由使用者自己安裝與更新，適合一次發布整套工具。Skills over MCP 只負責交付 Skill，內容隨伺服器連線自動送達，使用者不必再手動更新。Skills Over MCP 工作小組的章程把外掛打包列在範圍之外，交給更廣的打包工作處理，Registry 的 Schema 決定也不歸這個小組管。

### 為什麼別的 MCP 客戶端沒有 server:skill 選單？

`server:skill` 選單是 Claude Code 2.1.332 的實作選擇，規格並沒有要求每個客戶端都這樣呈現。工作小組章程明講只能記錄模式，不能強制特定的客戶端行為，小組每週二開會，處理的正是各實作之間的互通性。只要客戶端能把 MCP Resources 當成檔案系統來讀，就能依 URI 直接讀取 `SKILL.md`，伺服器送來的 Skill 一樣可用。

### 安裝說明是寫給 Claude Desktop 或 Cursor 的，可以直接搬進 Claude Code 嗎？

可以，安裝說明寫給哪個客戶端都一樣，先在裡面找出三種輸入的其中一種，也就是網址、啟動指令或 JSON 區塊。網址用 `--transport http` 加入，啟動指令改走 stdio，JSON 區塊交給 `claude mcp add-json`，只取 `mcpServers` 裡面的物件，不取外層包裝，伺服器名稱只能用字母、數字、連字號與底線。區塊裡有 `url` 卻沒有 `type` 的項目，要先補上 http、sse 或 ws 其中一種，否則 Claude Code 會把它當成 stdio 伺服器並跳過。

### WebSocket 傳輸的 MCP 伺服器要怎麼加入 Claude Code？

`claude mcp add` 的 `--transport` 旗標不接受 WebSocket，要改用 `claude mcp add-json` 設定，把類型設成 ws，附上網址與 header，靜態 Token 直接填入，要連線時才產生則改用 `headersHelper`。WebSocket 只支援 header 驗證，不支援 OAuth，適合會主動把事件推送給 Claude 的伺服器，這類伺服器握有一條持續開啟的雙向連線。只回應請求的伺服器，官方建議改用 HTTP，因為 HTTP 同時支援 OAuth 與 `claude mcp add` 的 `--transport` 旗標，WebSocket 這兩樣都沒有。

### 自訂的 Skill 或指令取名 computer-use，為什麼載入不了？

2.1.332 起，Mac 使用者開啟電腦操作功能之後，computer-use 成為保留的技能名稱，外掛提供的或你自己寫的同名技能與指令都會停止載入。Claude Code 啟動時會顯示一行通知，要求你替這個技能或指令改名。Skill 的名稱必須和所在資料夾同名，資料夾名稱與 frontmatter 的 `name` 欄位要一起換掉，換完重新啟動 Claude Code 就會正常載入。

### 從 Git 拉下來的專案帶著.mcp.json，為什麼伺服器一直停在 Pending approval？

Claude Code 要等你信任工作區，才會採納提交在原始碼庫裡的核准設定，複製下來的原始碼庫不能替自己核准伺服器。在該資料夾執行 `claude` 並接受工作區信任對話框之後，專案範圍的伺服器才會進入審核。事先提交到 `.claude/settings.json` 的 `enableAllProjectMcpServers` 與 `enabledMcpjsonServers`，在未信任的資料夾會被忽略，2.1.207 起連未追蹤的 `.claude/settings.local.json` 裡的核准，也要等信任對話框之後才採納。

### 設定 PreSkillShellCommand 之後，啟動 Claude Code 會跳出對話框，是哪裡寫錯了？

設定多半沒寫錯，跳對話框代表 Claude Code 的版本還停在 2.1.331 或更早，這個事件要 2.1.332 才存在。這些版本不認得 `PreSkillShellCommand` 事件，啟動時只以對話框提示設定檔裡出現了這個名稱，Hook 本身不會生效。更新到 2.1.332 以上，啟動提示就不會出現，攔截才會在 Skill 或指令載入時發揮作用，設定檔一個字都不必改。

如果你的資料源原本就存放在本機硬碟（例如 Markdown 筆記庫），不需要遠端伺服器也能套用同一套開放 `SKILL.md` 漸進揭露標準，可對照參考 [Obsidian 官方本機 Skills 與原生 CLI 完整實戰](https://seo.whoops.com.tw/obsidian-skills-obsidian-cli/) ，比較本機 CLI 技能與遠端 MCP 的導入取捨。

喜歡這篇內容？讓下次搜尋，更容易遇見 Whoops。

前往 Google 選取並確認，即可完成設定。