---
title: "awesome-gamedev-agent-skills 怎麼用？79 個技能教 AI 寫遊戲"
source: "https://www.aiposthub.com/awesome-gamedev-agent-skills-godot-unity-ai-coding-guide-20261212/"
author:
  - "[[Philo]]"
published: 2026-12-13
created: 2026-12-16
description: "awesome-gamedev-agent-skills 是 GitHub 破 1.4 萬星的開源遊戲開發技能包，79 個 Skills 加一個 router，支援 Godot、Unity、Unreal、Roblox 等 12 個引擎。整理 npx 一行安裝、Claude Code 外掛安裝、版本基準與適用對象。"
tags:
  - "clippings"
status: "inbox"
---
叫 AI 代理在 Godot 專案裡加一個二段跳，結果它寫出 Godot 3 時代的舊語法，編輯器一打開就滿是錯誤，這是不少人用 Claude Code 或 Cursor 寫遊戲時會遇到的狀況。awesome-gamedev-agent-skills 想解決的就是這個問題：它把 79 個遊戲開發技能檔和一個負責分派的 router 打包成開源技能包，讓代理在寫程式前先讀對應引擎的最新寫法。

這個專案由 Abhishek Barali 建立與維護，筆者在 2026-12-12 以 GitHub API 查詢，已有 14,732 顆星、1,548 個 fork，採用 Apache-2.0 授權。v2.0.0 在 2026-11-11 發布，涵蓋 Godot、Unity、Unreal、Roblox、three.js、Phaser 等 12 個引擎。12 月上旬它在 X 中文圈被連續轉發，許多獨立開發者把它當成用 AI 做遊戲的必裝清單。

需要關心的人包括：準備參加 Game Jam 的學生、用 Godot 或 Unity 做獨立遊戲的開發者、在 Roblox 上做體驗的創作者，以及想用 three.js 或 Phaser 做網頁小遊戲的前端工程師。只要你已經在用支援 Agent Skills 的寫碼代理，安裝只需要一行指令。

## awesome-gamedev-agent-skills 是什麼：給 AI 代理的遊戲開發參考手冊

Agent Skills 是一種開放格式，每個技能是一個包含 SKILL.md 的資料夾，裡面寫著適用時機和操作說明。代理平常只看技能的名稱與描述，等任務需要時才載入完整內容，這樣不會一開始就把幾萬字塞進對話。awesome-gamedev-agent-skills 就是一整套遊戲開發專用的技能。

![awesome-gamedev-agent-skills 的 GitHub 專案卡片，顯示專案名稱與簡介](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-051-img1.png)

awesome-gamedev-agent-skills 的 GitHub 專案卡片（圖片來源：GitHub 官方 OpenGraph）

79 個技能分成幾個類別：引擎技能教代理正確使用各引擎的 API；15 個跨引擎的「學科」技能處理遊戲 AI、程序生成、存檔系統、音效設計、手感調整等通用主題；9 個類型技能對應平台跳躍、Roguelike、RPG、FPS、塔防、卡牌、視覺小說、生存製作、解謎；5 個工作流技能則涵蓋 Game Jam、快速原型、Steam 上架、itch.io 上架和遊戲設計文件。

| 類別 | 數量 | 代表技能 |
| --- | --- | --- |
| Godot | 16 | GDScript 2.0、2D 移動、TileMap、多人連線、匯出 |
| Unity | 9 | C# 腳本、Input System、NavMesh、建置流程、建置大小 |
| Unreal | 6 | Blueprint、C++ 玩法、Enhanced Input、Niagara、打包 |
| Ebitengine | 1 | Go 語言 2D 遊戲 |
| 網頁引擎 | 6 | Phaser、PixiJS、three.js 場景與 glTF 載入 |
| 其他引擎 | 12 | Bevy、pygame、LÖVE、Defold 各 1 個，Roblox 8 個 |
| 學科 | 15 | 遊戲 AI、程序生成、存檔、手感、美術資產 |
| 類型 | 9 | 平台跳躍、Roguelike、RPG、卡牌、視覺小說 |
| 工作流 | 5 | Game Jam、快速原型、Steam 與 itch.io 上架 |

延伸閱讀： [agentic-awesome-skills 是什麼？GitHub 破 5 萬星 3,000+ AI Agent Skills 免費懶人包：Claude Code、Codex、Cursor 與 Gemini CLI 一鍵套用](https://www.aiposthub.com/agentic-awesome-skills-50k-stars-3000-ai-agent-skills-guide-20261126/)

## router 怎麼挑技能：你不用記 79 個名字

這個專案最實用的設計是 router。你不需要知道哪個技能叫什麼名字，只要用一般語言描述任務，router 就會做三件事：先從專案檔案判斷引擎，例如看到 project.godot 就是 Godot、看到.uproject 就是 Unreal，判斷不出來就直接問你；再從你的需求判斷任務是概念、遊戲類型還是上架流程；最後只載入相符的 2 到 3 個技能。

官方 README 舉了幾個例子，可以看出 router 的分派邏輯：

| 你對代理說的話 | router 會載入的技能 |
| --- | --- |
| 幫我的 Godot 角色加二段跳 | `godot-2d-movement`、`platformer` |
| 幫 Unity RPG 做背包系統 | `unity-scriptableobjects`、`rpg`、`save-systems` |
| 用 Go 和 Ebitengine 做 2D 解謎 | `ebitengine-game`、`puzzle` |
| Godot 程序生成地城 Roguelike | `godot-tilemap`、`procedural-gen`、`roguelike` |
| 做風格一致的像素角色、敵人與地圖塊 | `create-game-assets` 加上偵測到的引擎匯入技能 |
| 用 butler 把遊戲上架 itch | `itch-publish` |

引擎選擇是互斥的，一次只會選一個引擎；學科、類型和工作流技能則可以疊加。只載入少數技能有實際好處，代理的上下文不會被不相關的內容占滿，回答也比較聚焦。

## 安裝步驟：npx 一行指令或 Claude Code 外掛

最簡單的方式是用 skills 命令列工具，它會自動偵測你正在用的寫碼代理，把 router 和全部 79 個技能裝到正確位置：

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills
```

這個工具需要 Node.js 22.20 以上版本。加上 `--list` 可以先預覽內容，加 `-g` 是安裝給所有專案使用，加 `-a` 可指定代理，例如 `-a cursor` 或 `-a claude-code`。

Claude Code 使用者也可以用外掛市集的方式安裝。若只做單一引擎，官方建議只裝 router 加上該引擎的套件，指令如下：

```bash
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
claude plugin install router@awesome-gamedev-agent-skills
claude plugin install godot@awesome-gamedev-agent-skills
```

引擎套件可以換成 unity、unreal、ebitengine、web-engines 或 other-engines。想一次裝全部，就把後兩行改成 `claude plugin install gamedev@awesome-gamedev-agent-skills`。

| 安裝方式 | 指令或做法 | 適合誰 |
| --- | --- | --- |
| skills CLI 全部安裝 | `npx skills add gamedev-skills/awesome-gamedev-agent-skills` | 多引擎、多種代理都想用的人 |
| Claude Code 全套外掛 | `claude plugin install gamedev@awesome-gamedev-agent-skills` | 只用 Claude Code 的人 |
| router 加單一引擎 | 先裝 router，再裝 godot 等引擎套件 | 只做一個引擎、已裝很多技能的人 |
| 手動複製 | 把技能資料夾複製到代理的 skills 目錄 | 想自己挑選或離線安裝的人 |

手動安裝時要放對資料夾：Claude Code 是 `.claude/skills/`，Codex、Gemini CLI、GitHub Copilot 和 Antigravity 共用 `.agents/skills/`，Cursor 是 `.cursor/skills/`，也會讀 `.agents/skills/`。

## 實際示範：在 Godot 專案裡加二段跳會發生什麼

README 提供了一段示意對話，說明一次請求的完整流程。你在 Godot 專案中對代理說「幫我的角色加二段跳」，router 先看到 project.godot，判斷這是 Godot 專案，接著載入負責角色控制的 godot-2d-movement 和負責跳躍手感的 platformer，其餘 76 個技能都不會載入。

接下來代理寫出的程式會以 Godot 4.7 為基準，例如角色繼承 CharacterBody2D、用 `get_gravity()` 取得重力、以 `move_and_slide()` 移動，並用一個變數記錄剩下幾次跳躍，落地時重設。這些寫法都是 Godot 4 之後的 API，正好避開代理常犯的 Godot 3 舊語法問題。

platformer 技能的價值在手感細節。官方目錄說明它涵蓋土狼時間、跳躍緩衝、可變跳躍高度、下落加速重力、蹬牆跳和檢查點，還附有跳躍計算工具。土狼時間指角色剛走出平台邊緣的短暫時間內仍可起跳，跳躍緩衝則是落地前一瞬間按下跳躍鍵也會生效，這兩個細節是很多新手做平台遊戲時漏掉、玩起來卻差很多的地方。

| 步驟 | 發生的事 |
| --- | --- |
| 1 | 你用一般語言描述需求 |
| 2 | router 從 project.godot 判斷引擎是 Godot |
| 3 | 載入 godot-2d-movement 與 platformer 兩個技能 |
| 4 | 代理依 Godot 4.7 的 API 寫出角色控制程式 |
| 5 | 你在編輯器中實際試玩並調整數值 |

## 為什麼建議只裝 router 加單一引擎

官方 README 特別提醒一個容易被忽略的問題。代理會把所有已安裝技能的描述列成清單，但這份清單有長度上限，超過時部分描述會被截掉，代理就比較難挑到正確技能。在 Claude Code 中，這個上限是上下文視窗的 1%。

如果你已經裝了很多其他技能，再把 79 個遊戲技能全裝上，就可能遇到描述被截斷的情況。官方的建議是只裝 router 加上自己用的引擎套件，或在 Claude Code 中調高 `skillListingBudgetFraction` 設定，例如設為 0.02，也可以用 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 環境變數指定字元數。

官方的測試報告也說明了這點如何影響設計。v2 版本把全部技能描述壓縮到 29,866 個字元，而第一次改寫時曾高達 56,142 個字元，縮短描述就是為了在 Claude Code 的清單預算內放得下。

## 版本基準與測試數據：哪些可信、哪些要打折

這個專案強調每個技能都根據官方引擎文件撰寫，並對準目前的版本。README 列出的基準版本包括 Godot 4.7.2、Unity 6.3 LTS、Unreal 5.8、Phaser 4.2.1、three.js r187，檢查日期是 2026-11-11。12 個引擎中有 10 個的程式碼範例在真實工具鏈上執行或編譯過。

| 引擎 | README 標示的基準版本 |
| --- | --- |
| Godot | 4.7.2 |
| Unity | 6.3 LTS（6000.3） |
| Unreal Engine | 5.8（5.9 預覽中） |
| Phaser | 4.2.1 |
| PixiJS | 8.23 |
| three.js | r187 |
| Ebitengine | v2.10.6，搭配 Go 1.25 以上 |
| Bevy | 0.20 |
| LÖVE | 11.5 |
| Defold | 1.14.1 |

技能觸發準確度方面，官方用 366 個測試提示做盲測，由另一個代理只看技能名稱和描述來挑技能。README 寫的是在需要技能的請求中，有 98.7% 載入了正確技能。測試報告說明這是模型評分而非使用者研究，每個條件只跑一次，Unity 編輯器、Unreal 編輯器、Roblox Studio 和 Godot C# 的.NET 建置也沒有實際執行過。

測試報告還做了兩個新技能的對照實驗。unity-build-size 和 game-docs 這兩個技能，分別讓有技能和沒技能的代理處理同樣三個任務，再由第三個代理在不知道誰是誰的情況下查證評分。第一輪 game-docs 版本三題全輸，作者據此改寫內容，例如要求直接起草核心機制而不是丟一個範本，第二輪才三題全勝。這個過程顯示作者會根據測試修正技能，但每個條件只跑一次，差距小時應視為平手。

換句話說，這些數字屬於作者自評，可以當成品質指標參考，但不代表在你的專案上一定有同樣表現。Unity 和 Unreal 使用者尤其要自己在編輯器裡驗證代理寫出的程式。

## 安裝量與台灣開發者的實際用法

skills.sh 頁面在 2026-12-12 顯示，這個 repo 的 80 個技能（79 個技能加上 router）累計約 170 萬次安裝，單一技能最高的是調整遊戲手感的 game-feel，約 3.08 萬次，其次是遊戲 UI 與 UX 的 game-ui-ux。這反映出很多人裝的是跨引擎的學科技能，而非只裝特定引擎。

對台灣開發者來說，幾個技能特別實用。參加 Global Game Jam 這類活動時，game-jam 技能會提醒代理先讀比賽規則、依時間縮小範圍、保留刪減清單，送出前檢查建置；prototype-fast 適合快速驗證玩法；steam-publish 和 itch-publish 則涵蓋 SteamPipe 上傳和 butler 推送。

美術資產也是 v2 版的重點。create-game-assets 技能不是隨手生一張圖，README 說明它會先鎖定視覺目標、建立同一系列的角色與道具、以固定規則統一輸出格式，最後放進遊戲裡檢查效果，同時保留授權紀錄。小團隊沒有專職美術時，這能減少角色和地圖風格不一致的問題。

Roblox 創作者則可以注意 roblox-simulator-economy 技能，它處理模擬器、大亨與放置類遊戲的經濟設計，包括升級成本曲線、每秒收入、重生節奏、大數字顯示和付費抽蛋機率，附有計算工具。這類數值設計若交給代理憑空寫，很容易出現前期太快、後期卡死的情況。

中文支援方面，技能內容是英文撰寫，但這不影響你用中文對代理下指令，代理讀英文技能後仍可用中文回答與說明。真正要注意的是遊戲內的中文字型與在地化，這部分技能包沒有專門處理，需要另外規劃。

延伸閱讀： [OpenGame 是什麼？25 款免費遊戲模板接上 AI，做原型、改版與分享怎麼開始](https://www.aiposthub.com/opengame-25-ai-game-templates-remix-guide-20261127/)

## 授權、贊助與使用前要知道的事

專案採用 Apache-2.0 授權，可以自由使用、修改與商用，NOTICE 檔案另外說明了署名與商標事項。技能檔本身只是給代理讀的文字說明，不會被編進你的遊戲，所以授權對你發行的遊戲影響很小。

README 有贊助商欄位，每個贊助項目都標示 Sponsored，作者聲明贊助不影響 router 選擇技能。這是開源專案常見的營運方式，讀者看到廣告區塊時知道它與技能內容無關即可。

還有一點要提醒，技能只能讓代理「知道正確寫法」，不能替你決定遊戲好不好玩。關卡設計、數值平衡和美術風格仍需要人來判斷，技能包能做的是減少語法過時、API 用錯這類低級錯誤，讓你把時間花在設計上。

## 適合誰、不適合誰

適合的人包括：已經在用 Claude Code、Cursor、Codex 或 Gemini CLI 寫遊戲，常被過時語法困擾的人；準備 Game Jam、需要快速做出原型的學生團隊；用 three.js、Phaser 做網頁遊戲的前端工程師；以及在 Roblox 上做體驗、想讓代理寫 Luau 的創作者。

不太適合的人包括：完全不寫程式、期待 AI 自動做出整款遊戲的人，這個技能包是給寫碼代理用的參考資料，不是遊戲生成器；使用列表外引擎的人，例如 GameMaker 或 Cocos，目前沒有對應技能；以及已經安裝大量技能、不想調整設定的人，全部安裝可能讓技能清單被截斷。

延伸閱讀： [Google Pillowfort 是什麼？畫草圖做 2D、3D 遊戲，台灣候補與免費限制先看](https://www.aiposthub.com/google-pillowfort-ai-game-canvas-taiwan-waitlist-20261205/)

## 常見問題（FAQ）

### Q1：awesome-gamedev-agent-skills 要怎麼安裝到 Claude Code？

最簡單是執行 `npx skills add gamedev-skills/awesome-gamedev-agent-skills`，需要 Node.js 22.20 以上。也可以用 `claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills` 加入市集，再安裝 gamedev 全套或 router 加單一引擎套件。

### Q2：awesome-gamedev-agent-skills 支援哪些遊戲引擎？

支援 12 個引擎：Godot、Unity、Unreal、Ebitengine、Phaser、PixiJS、three.js、Bevy、pygame、LÖVE、Defold 和 Roblox。GameMaker、Cocos 等引擎目前不在清單中。

### Q3：要用哪個技能需要自己指定嗎？

不需要。router 會從專案檔案判斷引擎，再從你的描述判斷任務，自動載入 2 到 3 個相關技能。如果判斷不出引擎，它會直接問你。

### Q4：用中文下指令可以嗎？

可以。技能內容是英文，但代理讀完後可以照你的中文需求寫程式並用中文說明。官方公布的 366 題觸發測試是英文提示，中文提示的觸發準確度沒有公布，挑錯技能時可以直接點名要用哪個技能。

### Q5：裝了很多技能後代理好像挑錯，怎麼辦？

官方說明 Claude Code 的技能描述清單上限是上下文視窗的 1%，技能太多會被截斷。建議只裝 router 加上自己使用的引擎套件，或調高 `skillListingBudgetFraction` 設定，例如 0.02。

### Q6：用這個技能包做出來的遊戲可以商用嗎？

可以。技能包採用 Apache-2.0 授權，技能本身是給代理讀的說明文件，不會成為遊戲的一部分。你的遊戲授權由你自己決定，但遊戲內使用的素材仍要各自確認授權。