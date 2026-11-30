---
title: "stitch-skills：Google 釋出的 Stitch Agent Skill，讓你網頁的前端設計及互動更有質感 | 網路資源"
source: "https://tools.wingzero.tw/articles/4188"
author:
  - "[[赤紅翼零]]"
published: 2026-11-22
created: 2026-11-26
description: "stitch-skills 是一套搭配 Google Stitch MCP 使用的 Agent Skills 與外掛，能讓 AI 代理從文字或圖片產生、修改介面設計，整理設計系統，並協助把 Stitch 畫面轉成 React／React Native 程式碼。適合想串起 UI 設計與前端實作的開發者；使用前需先設定 Stitch MCP。"
tags:
  - "clippings"
status: "inbox"
---
網站連結 [https://github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

想用 AI 協助設計網站介面，常會遇到兩段工作各自分開：先在設計工具中探索畫面，再把設計轉成能執行、能維護的前端程式。 **stitch-skills** 是 Google Labs Code 維護的一組 Agent Skills 與外掛，專為搭配 Google Stitch 的 MCP 伺服器使用，目標是讓 AI 代理能在設計與實作之間接續工作。它不是獨立的線上設計編輯器，也不是單獨的網站產生器；使用者需要有 Stitch 及可連接 MCP 的代理工具。

專案將功能整理成三組：`stitch-design`、`stitch-build` 與 `stitch-utilities`。設計相關技能可以依文字描述或參考圖片產生介面，也能修改既有畫面、探索不同版本，並整理或擷取設計系統資訊，例如將樣式規則整理成 DESIGN.md。這讓設計方向、色彩、字體和元件規則有機會以可重用的形式保留下來，降低同一專案不同頁面風格不一致的情況。

當畫面方向確認後，建置技能可協助把 Stitch 設計轉成 React 或 React Native 程式碼、建立 Vite 網站，也提供產生導覽影片或多頁網站流程等工作輔助。工具技能則包含改善設計提示詞、整理專案規格文件、上傳素材等用途。這些都是交給 AI 代理執行的工作流程指引；實際輸出仍要由開發者檢查版面、互動、響應式行為、無障礙需求與程式碼品質，不能把生成結果直接視為完成品。

對已使用 Google Stitch、希望把介面探索和前端原型串接起來的設計師與開發者，這套技能能提供較明確的操作方式，減少每次都從空白提示開始的摸索。專案也依 Agent Skills 開放標準設計，可依不同代理環境採用；README 提到 Codex、Antigravity、Gemini CLI、Claude Code、Cursor 等使用情境，部分環境可透過外掛安裝，或只選擇需要的技能。若採取選擇性安裝，應一併檢查該技能所需的相依技能與工具。

開始前要先依照 [Stitch MCP 設定說明](https://stitch.withgoogle.com/docs/mcp/setup) 完成伺服器連線與所需環境設定。若代理無法連上 MCP，相關技能就無法操作 Stitch；不同代理的安裝方式也可能不同，建議依照 [專案 README](https://github.com/google-labs-code/stitch-skills) 選擇相符流程。另須留意，README 明確表示這不是 Google 官方支援的產品，因此使用前應確認依賴工具、權限與輸出內容。

此倉庫採用 Apache-2.0 授權，使用與散布程式碼時仍應遵守授權條款及其聲明。完整功能、安裝方式與授權細節，請以 [stitch-skills GitHub 專案](https://github.com/google-labs-code/stitch-skills) 及其 [LICENSE](https://github.com/google-labs-code/stitch-skills/blob/main/LICENSE) 為準。