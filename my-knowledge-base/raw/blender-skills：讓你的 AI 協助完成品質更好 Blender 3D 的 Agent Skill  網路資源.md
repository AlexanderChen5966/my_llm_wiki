---
title: "blender-skills：讓你的 AI 協助完成品質更好 Blender 3D 的 Agent Skill | 網路資源"
source: "https://tools.wingzero.tw/articles/4211"
author:
  - "[[赤紅翼零]]"
published: 2026-12-01
created: 2026-12-01
description: "blender-skills 是一套開源 Blender Agent Skills，將建模、材質、Rigging、動畫、匯出與品質檢查等流程整理成 AI 代理可參照的專業工作指引。搭配支援的程式開發代理與 Blender，協助把自然語言需求轉化為更具體、可重複的 3D 製作步驟。"
tags:
  - "clippings"
status: processed
---
網站連結 [https://github.com/EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)

blender-skills 是一套為 AI 程式開發代理設計的 Blender Agent Skills，將 3D 製作工作拆解為可重複參照的流程指引，涵蓋從場景整理、建模、材質到動畫、匯出與品質檢查。它的定位不是另一個 3D 模型素材庫，也不是安裝後新增面板的傳統 Blender 外掛；它提供代理可讀取的專業任務知識與腳本工作流程，讓使用者能以自然語言描述目標，再由支援的 AI 代理協助操作 Blender。

對需要製作遊戲資產、角色、場景或產品視覺的創作者來說，這種方式的價值在於把常見技術步驟整理成一套工作參考，減少每次都要從空白提示開始說明的成本。專案 README 目前列出 28 項經測試的 Skill，並說明相關腳本已在實際 Blender 環境中測試。

從工作內容來看，blender-skills 覆蓋完整度較高的 3D 製作流程，例如：

- **場景與模型製作：** 包含單位、命名與集合管理、硬表面建模、雕刻、拓樸整理、UV 展開及程序化幾何節點。
- **材質與貼圖：** 涵蓋 PBR 材質、貼圖處理與法線、環境遮蔽等烘焙工作，適合需要準備可用於遊戲或即時渲染的資產。
- **角色、服裝與動畫：** 提供 Rigify 綁定、權重與遊戲骨架、臉部表情形狀鍵、動作循環檢查、服裝穿插處理，以及頭髮製作等相關指引。
- **遊戲資產最佳化與匯出：** 涵蓋多邊形預算、LOD、繪製呼叫與 Roblox、Unity、Unreal、Godot、Web、USD 等目標的匯出流程。
- **渲染、模擬與檢查：** 包含 Cycles 與 EEVEE 渲染、燈光與外觀開發、風格化卡通效果、天氣與物理模擬，以及模型品質檢查。

使用者可依手邊任務選擇一項或多項 Skill，也能以 blender-core 作為入口，協助代理判斷任務並轉往相應流程。這讓工作不只停留在「生成一段建模程式碼」，而是有機會涵蓋資產製作、整理、檢查及交付格式等前後步驟。對常做重複性資產製作、希望以代理加速 Blender Python 工作，或正在試驗 AI 輔助 3D 流程的開發者，會比只使用一般問答提示更容易建立固定做法。

開始使用前需先具備 Blender 5.2 LTS 或更新版本，專案標示以 Blender 5.3 驗證。安裝方式是將倉庫內的 Skills 放到支援的代理環境；README 列出 Claude Code、Codex、OpenCode、Gemini CLI、Copilot 與 Cursor 等工具，並提供 macOS、Linux 及 Windows 的安裝腳本。Blender MCP 伺服器並非必要條件：有設定時，代理可以連接目前開啟的 Blender；沒有 MCP 時，則可在背景執行 Blender。若要套用這類工具，仍需依自己的作業系統與代理選擇，閱讀專案最新安裝文件。

需要留意的是，Agent Skills 提供流程知識與自動化輔助，並不代表 AI 能保證每次生成的網格、拓樸、UV、材質或動畫都符合製作規格。尤其遊戲資產通常還要依目標引擎、效能限制與團隊命名規範檢查，建議把它視為加速工作與建立原型的助手，完成後仍由創作者檢視結果。專案採用 MIT License，使用或修改前可先閱讀倉庫中的授權文件。

如果你想讓 AI 代理參與 Blender 建模、角色動畫或遊戲資產製作，blender-skills 提供了一套涵蓋多種環節的開源工作流程參考；若你只需要下載現成模型，這個專案就不是素材下載站，應改找專門的 3D 資源庫。

延伸閱讀： [blender-skills GitHub 專案與 README](https://github.com/EL4CTEO/blender-skills) ｜ [MIT License](https://github.com/EL4CTEO/blender-skills/blob/main/LICENSE)