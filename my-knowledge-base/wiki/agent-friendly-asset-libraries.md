---
title: 讓代理直接取用的素材庫：Cult UI／3D Garden／Three.js Assets／pixelfx／Pixel VFX Forge 怎麼選（授權 × 接入方式 × 輸出格式）
date: 2026-12-01
tags: [ai/workflow, ai/mcp, type/comparison]
source: https://tools.wingzero.tw/articles/4175（赤紅翼零〈Cult UI：開源動態元件幫助你快速搭建酷炫的網站介面，讓你在 Vibe Coding 更加如虎添翼〉，2026-11-16）
source_2: https://tools.wingzero.tw/articles/4181（赤紅翼零〈3D Garden：免費下載可商用的 GLB 模型，快速為遊戲與 3D 場景補齊素材〉，2026-11-19）
source_3: https://tools.wingzero.tw/articles/4111（赤紅翼零〈Three.js Assets：免費商用 3D 模型庫，加快網站與遊戲原型製作〉，2026-10-20）
source_4: https://tools.wingzero.tw/articles/4143（赤紅翼零〈pixelfx：給像素遊戲開發者的特效圖庫，預覽、客製到引擎匯出一次完成〉，2026-11-02）
source_5: https://tools.wingzero.tw/articles/4133（赤紅翼零〈Pixel VFX Forge：挑選範例再微調，做出自己的像素特效〉，2026-10-29）
source_6: https://tools.wingzero.tw/articles/4150（赤紅翼零〈Polyfork：免費下載可客製化 3D 模型，還能交給 AI 代理搭建場景〉，2026-11-05）
source_7: https://tools.wingzero.tw/articles/4153（赤紅翼零〈sand3d：免費 3D 資源庫，探索五大模型資料集方便在 AI 生成的專案上應用〉，2026-11-06）
source_8: https://tools.wingzero.tw/articles/4152（赤紅翼零〈sprite-gen：專為 Codex 與 Claude 打造的遊戲精靈圖 Agent Skill〉，2026-11-06）
type: reference
status: processed
asset_value: 56
---

> 來源與可信度：同一網站（tools.wingzero.tw／赤紅翼零）五篇工具介紹合併（Cult UI 12＋3D Garden 8＋Three.js Assets 12＋pixelfx 12＋Pixel VFX Forge 12，合計 56）。🔴 **五篇都是依官方頁面整理的二手介紹，作者未實測**任何一個 MCP／skill 的接入、也未把素材放進實際專案；授權、方案與整合清單以各篇發布時（2026-10～11）官方頁為準，採用前重看當下的授權頁。文末 Google 廣告 iframe 不納入。

## T（核心論點）

> **素材庫開始附 MCP／skill／API，代理可以自己搜尋、預覽、下載素材進專案，不用人在網頁間來回複製。但「代理拿得到」不等於「可以用」：選用時看三件事——授權（能不能商用、能不能轉散布檔案本身）、代理接入方式（MCP／skill／API／只有 JSON 配方）、輸出格式（能不能直接進你的引擎或框架）。**

素材進專案後仍要在目標環境驗證（尺寸、原點、效能、相依套件），這一步代理接入沒有替你做。

## B（適用場景）

**適用：**
- 用 Claude Code／Cursor／Codex 做 React 網站、Three.js 場景、像素遊戲原型，想讓代理直接找素材而不是自己畫或亂寫
- 比較「元件／模型／特效」來源時，需要一張看授權與接入方式的對照表
- 想把素材挑選流程交給代理，但要先知道哪些來源有機器可讀介面

**不適用 / 注意：**
- 🔴 **商用 ≠ 可轉散布**：3D Garden、Three.js Assets 都允許放進商業產品，但禁止把模型檔本身單獨販售、重新打包或分享下載；pixelfx 是 MIT 但 Patch Pixel 字型不在授權範圍；Pixel VFX Forge 商用要看 Scenario 平台條款
- 代理接入只解決「找與下載」，不解決風格一致、比例、骨架、碰撞、動畫系統整合
- Cult UI 需要既有的 React＋shadcn/ui＋Tailwind CSS v4 專案環境，部分元件另需 Motion 等相依套件，不是免安裝的網站製作器
- 第三方 skill／MCP 先審內容再裝，尤其會下載檔案進專案的那種
- 五篇都沒有實測：MCP 是否穩定、搜尋結果品質、下載量限制，原文都沒有資料

## R（操作步驟）

### 1. 五個來源對照（2026-10～11 官方頁描述）

| 來源 | 素材類型 | 授權重點 | 代理接入方式 | 輸出格式 |
|---|---|---|---|---|
| **Cult UI** | React 動態元件（shadcn/ui registry） | MIT（採用前看倉庫目前授權與各元件說明） | **shadcn MCP** 搜尋與安裝元件；提供給程式代理讀的文件 | 原始碼進專案（shadcn CLI），Motion＋Tailwind v4 |
| **3D Garden** | 人工製作 3D 模型（角色、建築、植被、道具…） | 個人／教育／商業可用、可改、免標示；**不可單獨販售模型檔或放進付費素材包**；免費分享須維持同授權 | **MCP**：搜尋、看渲染預覽、下載 GLB 到專案；官方列 Claude Code、Cursor、VS Code、Codex、Claude Desktop | GLB／glTF（網頁最佳化），Three.js、Babylon.js、Blender、Unity、Godot |
| **Three.js Assets** | 3D 模型＋主題素材包＋瀏覽器 Studio | 免費資產可用於個人、教育、開源、客戶與商業；付費包依方案；**不可轉售、鏡像、重新包裝或散布原始檔** | **REST API**（目錄／帳戶 API Key 下載）＋**MCP**（搜尋、預覽、取得授權範圍內連結）；另有 Blender、Unity 整合 | GLB（Draco 壓縮，部分 KTX2／LOD）、React Three Fiber |
| **pixelfx** | 像素特效（火焰、爆炸、魔法、天氣、UI、轉場…），部分含角色動作時序 | MIT、可商用，散布須保留授權聲明；**Patch Pixel 字型除外**；部分程式改作自其他 MIT 專案（看 LICENSE、NOTICE） | **Claude Code 的 pixelfx skill**：搜尋、使用、匯出、從範例延伸新效果 | JavaScript 模組（Canvas／Phaser／PixiJS）、逐格 PNG 精靈圖＋JSON 影格資訊（Godot、Unity） |
| **Pixel VFX Forge** | 像素特效編輯器（42 種範例，可文字混合後微調） | Scenario 探索作品；**商用看 Scenario 授權與平台條款**；「Create yours」導向 Scenario 平台帳戶與方案 | **Scenario Skills／Agent skill** 下載；**JSON 配方**可複製載入，交代理續編 | MP4、透明 GIF、PNG Sprite Sheet、ZIP（JSON atlas、Godot 4 SpriteFrames、配方） |

### 2. 選用三問

1. **授權**：會不會商用？會不會把素材檔隨專案開源或散布？（開源 repo 裡附上模型檔，可能就碰到「不可散布原始檔」）字型、相依套件是否另有授權？
2. **接入**：代理要怎麼拿？MCP（可搜尋、預覽）> skill（含工作流程）> API（要自己寫呼叫）> 只有配方或手動下載
3. **格式**：輸出能不能直接進你的技術棧？GLB 要確認壓縮（Draco／KTX2）載入器有沒有設好；精靈圖要確認影格尺寸、原點、播放方式

### 3. 交給代理時的指示要點

- 指定來源與授權範圍：「只用 3D Garden 或 Three.js Assets 免費資產，下載前列出授權頁網址」
- 要求代理把**每個素材的來源網址與授權**記到專案的 `ASSETS.md`（或 README 的素材段），日後查授權不用回頭找
- 下載後要在目標環境載入一次並截圖，確認比例、方向、材質；不能只回報「已下載」

## C（關鍵行動）

- [ ] 下次做 Three.js 或像素遊戲原型時，挑一個有 MCP 的來源（3D Garden 或 Three.js Assets）實際接一次，記下搜尋品質與下載限制，補回本條
- [ ] 在專案模板加 `ASSETS.md`（來源、授權、下載日期），讓代理每下載一個素材就補一列
- [ ] 裝 pixelfx skill 或 Scenario Agent skill 前先讀 SKILL.md 內容（第三方 skill 先審）
- [ ] 開源 repo 若含第三方模型檔，先確認授權允許散布原始檔；不允許就改成在 README 寫下載方式

## 原始摘要

五篇都是 tools.wingzero.tw 的工具介紹：Cult UI 是 MIT 授權的 shadcn/ui 動態元件收藏，可用 shadcn CLI 或 shadcn MCP 把元件原始碼加進 React 專案；3D Garden 提供可商用、免標示的 GLB／glTF 模型，附 MCP 讓 Claude Code、Cursor、Codex 等搜尋預覽下載；Three.js Assets 以網頁 3D 為主，有免費與付費素材包、瀏覽器 Studio、REST API、MCP 與 Blender／Unity 整合，GLB 經 Draco 等壓縮；pixelfx 是 MIT 的像素特效圖庫與 JS 程式庫，可調色盤速度後匯出精靈圖與 JSON，附 Claude Code skill；Pixel VFX Forge 是 Scenario 的像素特效編輯器，42 種範例可微調、匯出 GIF／Sprite Sheet／MP4／Godot 素材包，JSON 配方可交代理續編，並提供 Scenario Skills。

**合併判斷（2026-12-01）**：五篇單篇皆未達建條目門檻，但共同點一致——「附 MCP／skill／API、讓代理直接取用的素材庫」，合計 56 合併建條。像素畫技法（Pixel Art 入門，待合併清單 pixel-art-fundamentals）與 Scenario Blender 外掛（待合併清單 scenario-blender-mcp-ai-assets）主題不同，未併入，日後建條目時互連。

## 補充資料

**2026-12-16 補充（來源：赤紅翼零〈Polyfork：免費下載可客製化 3D 模型，還能交給 AI 代理搭建場景〉https://tools.wingzero.tw/articles/4150 ，2026-11-05）**

第六個來源，同樣是依官網整理的二手介紹、作者未實測。和表中 3D Garden／Three.js Assets 不同的地方：

- **參數化模型**：部分資產帶可讀取的設定參數，可在網站預覽器或下載檔中調整顏色、比例、部件；同套件共用色盤、比例與格線規則（減少風格與尺度對不上）；角色可換服裝、身形、區域顏色，**骨架一致所以既有動作可沿用**
- **接入**：MCP server＋REST API，讓 Claude Code、Cursor、Codex 搜尋模型、查資產資訊、**找相配資產**、預覽場景
- **格式**：GLB 下載或官方 CDN 載入；three.js 可用 ES module 直接建立場景物件（官方示例不需額外 loader 或非同步等待）；另可匯入 Godot、Blender、Unity、Unreal
- **授權**：個人與商業作品（遊戲、App、網站、客戶專案）可用、**免標註來源**；🔴 **不得轉售、重新上傳或以素材包散布原始或修改過的模型檔**（與 3D Garden／Three.js Assets 同類限制）；在自家平台代使用者託管模型要另看平台授權。付費 HD／PBR／個人 CDN 訂閱，方案價格以官方頁為準

**2026-12-16 補充（來源：赤紅翼零〈sand3d：免費 3D 資源庫，探索五大模型資料集方便在 AI 生成的專案上應用〉https://tools.wingzero.tw/articles/4153 、〈sprite-gen：專為 Codex 與 Claude 打造的遊戲精靈圖 Agent Skill〉https://tools.wingzero.tw/articles/4152 ，皆 2026-11-06）**

同站同日兩篇，都是依 GitHub／Hugging Face 官方頁整理的二手介紹、作者未實測。兩者不是「現成素材下載」，而是**讓代理自己產生素材的程式／工具**，三欄照樣適用：

- **sand3d**（github.com/Sandflow-ai/sand3d）：以 Python（透過 Blender `bpy`）**用程式描述 3D 物件**；Hugging Face 上有 Objaverse（日常物件）、CAD（機械零件）、Articraft（帶關節的可動物件）、NVIDIA SimReady（模擬資產）、AutoMate（機械組件）五組「模型程式」資料集與 Explorer。用途是讓 LLM 照它的建模詞彙寫出可重現（同一份程式產生同一網格）、可檢查修改的模型
  - 格式：GLB（網頁／引擎）、URDF（機器人模擬）、USD／USDA（Omniverse、Isaac Sim）、OBJ、STL；各格式保留的材質、關節、姿態不同，要依目標軟體確認。主要資源是程式，要網格檔得自己匯出
  - 🔴 授權分兩層：**資料集 CC BY 4.0（使用與再散布要署名）**、函式庫 Apache 2.0；執行需 Python＋相容的 Blender `bpy` 環境
- **sprite-gen**（github.com/aldegad/sprite-gen，Apache-2.0）：Python CLI＋Codex／Claude Skill，從**一張角色圖逐列生成動作影格**→ 色鍵轉透明 alpha → 組 sprite atlas＋manifest（每個動作的影格位置、速度、循環）；另有挑選預覽介面、影片轉透明循環、切圖／調色／陰影等獨立工具，可匯出 Aseprite 或給 Phaser、Flame
  - 🔴 生成要接外部影像／影片模型，**按次計費 API 的費用另計**；文件自己提醒朝向判斷可能出錯，步行、奔跑等循環要過動作檢查，產出圖集不等於可上線

## 相關連結

- [[arc-ui-mcp-claude-code-component-workflow]] — 同為「元件庫＋MCP＋shadcn registry」的路線，含授權（Pro 商業授權≠可轉售）與四輪驗收；Cult UI 是同類的另一個來源
- [[ai-threejs-game-prototype-iteration]] — 用 AI 做 Three.js 遊戲的工具分工（Blender 做 GLB、Three.js 只管畫面）；本條補「模型從哪來、能不能商用」
- [[chatgpt-blender-mcp-3d-dashboard-case-study]] — Blender MCP 讓代理自己建模；本條是「不自己建、直接取用現成素材」的另一條路
- [[claude-code-ui-design-tools-10-repos-fact-check]] — UI 設計專案查核（Skill／MCP／元件／特效分類、授權欄位要看）
- [[awesome-gamedev-agent-skills-router-pattern]] — 跨引擎遊戲開發技能庫，可與 pixelfx／Scenario 的素材 skill 並用
- [[godot-claude-code-text-project-prompt-and-acceptance-traps]] — Godot 專案驗收坑；匯入 SpriteFrames 後仍要在引擎內確認
- [[agent-skills-vs-mcp]] — MCP（查詢、取用）與 skill（工作流程）的分工，對應本條「接入方式」一欄
- [[blender-agent-skills-and-mcp]] — 原待合併的 Scenario Blender 外掛已建條：與 blender-skills 合併，談代理在 Blender 的操作層與流程知識層（📎 2026-12-15）
