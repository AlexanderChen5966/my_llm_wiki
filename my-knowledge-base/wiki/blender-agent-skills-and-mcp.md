---
title: 讓編碼代理在 Blender 做得好：MCP／外掛負責「能操作」，Skill 負責「做得對」
date: 2026-12-15
tags: [ai/agent, ai/mcp, ai/workflow]
source: https://tools.wingzero.tw/articles/4211（赤紅翼零〈blender-skills：讓你的 AI 協助完成品質更好 Blender 3D 的 Agent Skill〉，wingzero 網路資源，2026-12-01；介紹 EL4CTEO/blender-skills）
source_2: https://github.com/scenario-labs/blender-plugin（Scenario for Blender 官方 README，剪藏 2026-10-27；一手資料）
source_3: https://www.aiposthub.com/scenario-blender-open-plugin-ai-assets/（AI 郵報 Philo〈Scenario Blender 外掛開源：把 AI 圖片、影片與材質帶進 3D 現場〉，2026-10-15；作者未實測）
type: article
status: processed
asset_value: 60
---

三篇講的是兩種不同的東西：blender-skills（EL4CTEO）是一套給代理讀的 Blender 工作流程知識；Scenario for Blender 是一個 Blender 外掛，把雲端生成接進場景，並附本機 MCP 伺服器讓代理連進來。兩者放在一起看，剛好是讓代理在 Blender 工作的兩層。

> ⚠️ 來源可信度：source_2 是官方 README（一手）；source 與 source_3 都是二手介紹，**作者皆未實測**。blender-skills 的「28 項經測試的 Skill」「腳本已在實際 Blender 環境測試」是專案 README 的自述，未經核對。

## T（核心論點）

**讓編碼代理在 Blender 做得好，要分兩層看：MCP／外掛負責「能操作與匯入素材」，Skill 負責「建模流程與品質知識」。** 只有前者，代理能動 Blender 卻不知道遊戲資產要顧多邊形預算、UV、LOD、匯出規格；只有後者，代理知道該怎麼做，但仍要有執行管道（MCP 連現開的 Blender，或背景執行 Blender）。兩層都接上，最後一關仍是人：網格、拓樸、UV、材質、動畫是否符合製作規格，由創作者驗收。

## B（適用場景）

**適用：** 想讓 Claude Code、Codex 等代理參與 Blender 建模、材質、綁定、遊戲資產匯出；評估某個 Blender 外掛／Skill 該補哪一層；處理「代理做得出東西但品質不穩」的情境。
**不適用 / 注意：**
- blender-skills 不是模型素材庫，只要下載現成模型應改找素材庫（見 [[agent-friendly-asset-libraries]]）
- Scenario 外掛標為 **Experimental**；外掛開源（GPL-3.0-or-later）不等於生成免費——生成與部分提示輔助會消耗 Creative Units（CU），需要 Scenario 帳號與 API key＋secret
- 「本機 MCP」不代表在本機計算：提示、參考圖、場景截圖、匯出的模型會送到 Scenario 雲端；未公開的產品設計要先確認能不能外送

## R（兩層的分工與做法）

### 1. 兩層各管什麼

| 層 | 代表 | 提供什麼 | 不提供什麼 |
|---|---|---|---|
| **操作／素材層**（MCP、外掛） | Scenario for Blender（本機 `scenario-blender` MCP）、Blender MCP | 讓代理讀場景、請求生成、把圖片／影片／3D／PBR 材質／360 環境帶進場景；Blockout 把文字描述變灰模 | 建模與資產品質的專業判斷 |
| **流程知識層**（Skill） | blender-skills（EL4CTEO） | 把建模、材質、Rigify 綁定、動畫、LOD、多邊形預算、匯出（Roblox／Unity／Unreal／Godot／Web／USD）、模型品質檢查寫成代理可讀的工作指引與腳本 | 不新增 Blender 面板、不是素材庫；不保證每次產出合規 |

### 2. Skill 層：blender-skills 的設計（source）

- **路由入口**：以 `blender-core` 為入口，讓代理判斷任務再轉往對應流程（README 列 28 項），和 [[awesome-gamedev-agent-skills-router-pattern]] 是同一種路由模式
- **MCP 非必要**：有設定 Blender MCP 時，代理連目前開啟的 Blender；沒有時在背景執行 Blender——Skill 層不綁定特定操作管道
- 需求：Blender 5.2 LTS 以上（專案標示以 5.3 驗證）；支援 Claude Code、Codex、OpenCode、Gemini CLI、Copilot、Cursor，附三平台安裝腳本；MIT

### 3. 操作層：Scenario 本機 MCP 的權限設計（source_2，官方 README）

- 預設端點 `http://127.0.0.1:9876/mcp`，外掛內「Agents (MCP)」可一鍵加到 Claude Code、Codex、Cursor、Claude Desktop
- 🔴 **免憑證**：本機任何程式都能連上；已連線的代理能讀場景、**以你的帳號請求付費生成**
- **任意 Python 執行是另外開啟的權限，預設關閉**——只查場景與生成素材的任務不需要開
- 可 headless：`blender --background scene.blend --command scenario_blender`
- 另有雲端 `mcp.scenario.com`（不需 Blender，管平台的 collections、訓練、workflows），需要時兩個都接
- 憑證存在 Blender 偏好設定，不是 OS keychain；不提供瀏覽器 OAuth 登入
- 本機 MCP 設計參考 Blender Lab 的 blender_mcp；差別是改用 loopback HTTP、主執行緒派工與 Python 開關

### 4. 用代理生成素材時的工作習慣（source_3，作者建議、非官方保證）

1. **先說清楚缺哪種素材**：要風格參考做圖片、要表面效果做材質、要物件結構才生成模型；圖片沒有立體結構，材質不會修好比例
2. **先 Blockout 固定空間與鏡頭**，再逐件替換素材，免得最後才發現鏡頭沒空間
3. **指定要保留與要改的部分**：代理知道物件名稱位置，不等於知道主角是誰；換材質要指明物件與材質槽，不確定就先讀場景回報
4. **保留場景版本與當次參考**：上傳的是送出當下的版本，之後改場景不會同步
5. **費用按「可用結果」算**：總成本包含所有嘗試與人工修補（如接縫），不是只看單次生成價
6. **最小測試**：一個物件＋一個固定鏡頭——在副本生成材質 → 換角度看接縫 → 存檔關閉重開 → 交給同事改一次鏡頭或光照，能穩定完成再擴大

## C（關鍵行動）

- [ ] 評估 Blender 相關外掛／Skill 時，先問它補的是「操作／素材層」還是「流程知識層」，缺哪層補哪層
- [ ] 接 Scenario 本機 MCP 前確認：本機其他程式也能連、代理可用你的帳號花額度；任意 Python 權限沒必要就保持關閉
- [ ] 裝 blender-skills 前讀 SKILL.md 與 LICENSE（第三方 skill 先審），確認 Blender 版本 ≥ 5.2
- [ ] 代理產出的網格、UV、材質、動畫，依目標引擎的效能限制與命名規範人工驗收；可修改專案要驗「重開、換鏡頭」

## 原始摘要

**source（wingzero／blender-skills）**：blender-skills 是為 AI 程式開發代理設計的 Blender Agent Skills，把場景整理、建模（硬表面、雕刻、拓樸、UV、幾何節點）、PBR 材質與烘焙、Rigify 綁定與動畫、服裝與頭髮、遊戲資產最佳化（多邊形預算、LOD、繪製呼叫）與多引擎匯出、Cycles／EEVEE 渲染、模擬與品質檢查寫成工作指引；可選單項或以 blender-core 為入口。Blender MCP 非必要。作者提醒 Skill 不保證每次產出符合規格，應當作加速與原型助手。

**source_2（Scenario for Blender README）**：實驗性 Blender 5.0+ 外掛，把 Scenario 的圖片、影片、3D、PBR 材質、音訊、360 環境生成帶進 Blender，含 Blockout、Render Image／Video、Film tasks；需 Scenario 帳號與 API key，生成耗 CU。不上 extensions.blender.org，因該平台限制依賴外部帳號付費的外掛，改由自家 repo 發佈。本機 MCP 免憑證、任意 Python 預設關閉、可 headless。

**source_3（AI 郵報）**：解讀外掛價值在於生成結果能否回到可修改的場景，而不只是漂亮預覽；拆開圖片／材質／模型三種交付、先灰模、指定材質槽、按可用結果算成本，並建議一物件一鏡頭的最小驗收循環。

**合併判斷（2026-12-15）**：blender-skills（18）與 Scenario 兩篇（24＋18）單篇皆未達門檻，共同主題是「讓代理在 Blender 工作」，合計 60 合併建條。與 [[chatgpt-blender-mcp-3d-dashboard-case-study]] 不重疊：該條的論點是「把驗收標準寫進提示詞」，本條談的是工具分層。

## 相關連結

- [[chatgpt-blender-mcp-3d-dashboard-case-study]] — 用 Blender MCP 做 3D 大螢幕的實例；論點是驗收標準寫進提示詞，本條補「工具要分哪兩層」
- [[awesome-gamedev-agent-skills-router-pattern]] — 同樣是領域技能庫＋路由入口的模式
- [[agent-skills-vs-mcp]] — MCP（取用、操作）與 skill（工作流程）的一般分工，本條是 Blender 的具體例子
- [[agent-friendly-asset-libraries]] — 不自己生成、直接取用現成素材的另一條路（含 Scenario 的 Pixel VFX Forge）
- [[claude-codex-video-toolchain-selection]] — 官方 Blender Lab MCP 與社群版 MCP for Blender 的差別與安全設定
- [[ideas/ai-3d-code-structure-vs-appearance-acceptance]] — 3D 結構與外觀分開驗收
- [[ideas/scenario-labs-3d-collection-dataset]] — 同為 Scenario Labs 的 3D 案例資料集
