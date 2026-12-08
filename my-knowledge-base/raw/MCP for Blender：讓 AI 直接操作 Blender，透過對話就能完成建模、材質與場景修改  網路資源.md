---
title: "MCP for Blender：讓 AI 直接操作 Blender，透過對話就能完成建模、材質與場景修改 | 網路資源"
source: "https://tools.wingzero.tw/articles/4214"
author:
  - "[[赤紅翼零]]"
published: 2026-12-02
created: 2026-12-03
description: "MCP for Blender 是一項社群維護的 Blender 外掛與 MCP 伺服器整合，能把 Blender 連接到 Claude、Codex、Cursor 等 AI 工具。使用者可以用文字描述 3D 製作需求，由 AI 讀取場景、執行 Blender Python、建立或修改物件，並查看視窗結果；它不是 Blender Foundation 官方產品。"
tags:
  - "clippings"
status: "inbox"
---
網站連結 [https://github.com/ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)

MCP for Blender 是一項由社群維護的 Blender 外掛與 MCP 伺服器整合，讓支援 Model Context Protocol（MCP）的 AI 助理能連接正在執行的 Blender。使用者可以用自然語言描述建模或場景修改需求，AI 再透過 Blender Python 操作場景並回看結果。它把對話式 AI 與實際 3D 編輯流程接在一起，適合想快速建立原型、調整場景，或探索 AI 協作建模的 Blender 使用者。

這個專案早期名稱是 blender-mcp，現行 Python 套件名稱為 mcp-for-blender。它由 Blender 外掛和 MCP server 兩部分組成：外掛在 Blender 內開啟連線服務，MCP server 則負責與 Claude、Codex、Cursor、VS Code、OpenCode 等相容的 AI 客戶端溝通。專案是第三方整合，並非 Blender Foundation 官方產品。

連線後，AI 可以協助完成多種 3D 工作，包括新增、修改或刪除物件，調整材質與顏色，查詢場景資訊，並以多角度視圖、相機畫面、線框、X-ray 或渲染結果檢視目前成果。README 也列出資產搜尋與匯入功能，可連接 Poly Haven、Sketchfab 與 Poly Pizza；部分版本或進階設定還支援透過外部服務生成 3D 模型、圖片、影片或可探索的場景。這些生成服務可能需要額外方案或服務設定，實際能力以專案文件與服務條件為準。

對 Blender 新手來說，MCP for Blender 可用對話方式嘗試場景搭建、物件調整與材質變化；熟悉 Blender 的創作者則能把重複操作交給 AI 起草，再自行檢視和修整。常見用途包括快速製作概念模型、調整場景佈局、產生多個材質版本、探索角色或遊戲資產，以及把動畫視角轉成預覽影像。AI 能直接操作場景並執行程式碼，因此使用者仍需檢查幾何、材質、拓樸與專案檔案是否符合自己的需求。

開始使用需要 Blender 3.0 以上、Python 3.10 以上及 uv 套件管理工具，並在 AI 客戶端與 Blender 外掛兩側完成連線設定。專案提供自動與手動安裝方式；套件改名後，新安裝應依照目前 README 使用 mcp-for-blender，既有 blender-mcp 設定則有相容說明。

**使用前請先了解安全風險：** 這個整合允許 AI 在 Blender 中執行任意 Python 程式碼，可能修改或存取本機工作內容，專案也提醒使用前先儲存檔案。外掛的 socket server 預設只監聽 localhost，但沒有驗證或加密；不要把連接埠暴露在公開網路，只有在可信任的網路環境才考慮遠端連線。README 提供 Safe Mode 選項，可檢查並阻擋部分高風險程式碼，但不應視為完整安全保證。專案的遙測設定亦需留意：內容型資料須選擇加入才會收集，預設仍會記錄最低限度的匿名使用資訊，官方文件說明可完全停用。

授權也依版本而異：README 說明 2.4.0 起採 GNU GPL v3 或更新版本，2.3.4 及更早版本則採 MIT License。若要修改、散布或用於專案，請核對自己實際使用的版本與授權檔。整體來說，MCP for Blender 為 AI 加上直接操作 Blender 的能力，能縮短從文字構想到 3D 草稿的距離；它更適合願意檢查 AI 操作成果，並能妥善管理本機程式執行權限的創作者。