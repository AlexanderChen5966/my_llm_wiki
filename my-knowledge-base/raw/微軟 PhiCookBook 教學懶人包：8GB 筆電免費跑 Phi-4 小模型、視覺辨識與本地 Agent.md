---
title: "微軟 PhiCookBook 教學懶人包：8GB 筆電免費跑 Phi-4 小模型、視覺辨識與本地 Agent"
source: "https://www.aiposthub.com/microsoft-phicookbook-edge-small-llm-guide/"
author:
  - "[[Philo]]"
published: 2026-11-23
created: 2026-11-25
description: "顯卡只有 8GB 跑不動大模型？微軟官方開源 PhiCookBook（MIT 授權），收錄 Phi-3 到 Phi-4-multimodal 的量化部署、OCR 與本地 Agent 實戰範例，筆電族必收。"
tags:
  - "clippings"
status: "inbox"
---
買了一台只有 8GB 顯存的電競筆電，或是 16GB 記憶體的輕薄本，每次看社群分享「本地跑大模型」教學卻總是直接爆記憶體？

問題往往不在你的電腦太弱，而是你挑錯了模型尺寸。動輒 30B、70B 的大型語言模型本來就為伺服器而生，把戰場換到專為邊緣裝置設計的「小語言模型（SLM）」，8GB 筆電反而能發揮驚人戰力。

微軟官方在 GitHub 開源的 [`microsoft/PhiCookBook`](https://github.com/microsoft/PhiCookBook?ref=aiposthub.com) （採 MIT 授權、累積逾 3,900 顆星），正是專門教開發者把 Phi 系列小模型搬進筆電、手機與 IoT 裝置的免費實戰食譜庫。

![微軟官方開源 microsoft/PhiCookBook GitHub 專案封面圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/microsoft-phicookbook-edge-small-llm-guide-official.png)

微軟 PhiCookBook 收錄從 Phi-3 到 Phi-4 系列小模型的邊緣部署、多模態與本地 Agent 實戰範例。（圖／GitHub） 圖片來源： [GitHub microsoft/PhiCookBook](https://github.com/microsoft/PhiCookBook?ref=aiposthub.com) 。

## PhiCookBook 是什麼？為什麼筆電開發者該收藏？

這份專案不是冷冰冰的論文介紹，而是一套直接能打開 Jupyter Notebook 執行的工程手冊，涵蓋從 **Phi-3、Phi-3.5 到最新 Phi-4 系列** 的完整應用範例。

過去許多台灣開發者想在本地做離線文件摘要、圖表 OCR 或簡單工具呼叫，常被複雜的推論引擎與量化參數勸退。PhiCookBook 把環境設定、提示詞模板與微調腳本全部拆解成模組，讓新手也能在半小時內跑通第一個本地 AI 流程。

延伸閱讀： [8GB 顯卡筆電還能跑本地 AI 嗎？RTX 4060 實測 7B／8B／14B 模型 Q4\_K\_M 量化速度與記憶體懸崖](https://www.aiposthub.com/8gb-vram-laptop-gpu-local-llm-q4-q8-guide/)

## 核心內容拆解：從 Phi-4 推理、視覺辨識到本地 Agent

PhiCookBook 最有價值的部分，在於它把「小模型能做什麼」具體落實到四種常見開發場景，而不只是單純聊天測試。

| 應用模組 | 對應主力模型 | 實戰功能亮點 | 適合台灣開發者場景 |
| --- | --- | --- | --- |
| 數學與邏輯推理 | Phi-4 / Phi-4-reasoning | 支援長上下文（最高 128K tokens）與多步驟推理 | 離線程式碼除錯、財報數字核對 |
| 多模態視覺辨識 | Phi-3-vision / Phi-4-multimodal | 圖片 OCR、圖表數據抽取、多張圖片比對與音訊理解 | 發票／表單辨識、簡報截圖轉文字 |
| 本地 Agent 工具呼叫 | Phi-4 / Phi-4-mini | 原生 Function Calling 串接外部 API 與搜尋工具 | 內網資料庫查詢、自動化腳本派工 |
| 邊緣量化與加速 | ONNX Runtime GenAI + Olive | 透過微軟 Olive 工具鏈量化，吃滿 CPU / GPU / NPU | Windows 筆電、iOS / Android 離線 App |

值得一提的是，許多開發者誤以為小模型只能做單輪問答。但透過 Phi-4 系列的原生 Function Calling 範例，你可以讓 4GB 到 8GB 記憶體佔用的小模型，精準輸出 JSON 呼叫本地 Python 腳本。

## 筆電與 Mac 實戰門檻：8GB 顯卡如何跑得順？

要在一般筆電上流暢執行 Phi 系列模型，關鍵在於「量化格式」與「推論後端」的搭配。PhiCookBook 內建了針對 **Microsoft Olive** 與 **ONNX Runtime GenAI** 的最佳化流程，能將模型壓縮到 4-bit 精度。

如果你的主力機器是 Windows 筆電（如 RTX 4060 8GB），經過 4-bit 量化後的 Phi-4-mini 或 Phi-3.5 模型，實際佔用顯存通常僅需 **3GB 至 5GB** ，還留有足夠空間開啟瀏覽器與開發環境。

如果是 Mac 用戶，也可以參考我們實測過的本地部署基準，搭配 MLX 或 Ollama 來測試小模型的真實吐字速度。

延伸閱讀： [Mac mini M4 16GB / 24GB / 48GB 本地跑 AI 實測：Ollama 與 MLX 速度差多少、能順跑幾 B 模型？](https://www.aiposthub.com/mac-mini-m4-16gb-24gb-48gb-local-llm-guide/)

## 新手該從哪個資料夾開始學？

面對整個 GitHub 專案，建議不要從頭到尾逐一瀏覽，而是依照自己的需求切入。若你想做 RAG 知識庫問答，可以直接查看向量資料庫整合範例；若你有特定產業術語要教給模型，專案內也附帶了 LoRA / QLoRA 輕量微調與安全評測腳本。

如果你連生成式 AI 的基礎概念都還在摸索，微軟另外還有一套更偏入門觀念的免費課程，很適合跟這本實戰食譜搭配閱讀。

延伸閱讀： [微軟 12.4 萬星 Generative AI for Beginners 21 堂免費課程懶人包：從提示工程、RAG 到 AI 代理一次學完](https://www.aiposthub.com/microsoft-generative-ai-for-beginners-123k-stars/)

## 常見問題（FAQ）

### Q1: PhiCookBook 支援哪些作業系統與硬體？

支援 Windows、macOS 與 Linux，並特別針對邊緣裝置提供範例。透過 ONNX Runtime GenAI 與量化工具，可在一般 8GB 顯卡筆電、Apple Silicon Mac，甚至 iOS、Android 與 IoT 裝置上執行。

### Q2: 這個專案是完全免費的嗎？可以商用嗎？

是的，`microsoft/PhiCookBook` 採用寬鬆的 MIT 授權條款，程式碼範例與教學筆記皆可免費下載、修改並用於商業專案開發；實際使用模型時則需同步留意對應 Phi 模型的授權條款。

### Q3: Phi-4 小模型真的能勝任中文任務嗎？

Phi-4 系列在多語言與推理能力上較早期 Phi-3 有明顯提升，處理繁體中文摘要、基礎翻譯與結構化資料抽取表現不錯；但若涉及高度在地化的台灣法規或冷門專有名詞，建議搭配 RAG 或 LoRA 微調使用。

### Q4: 8GB 顯卡筆電應該先從哪個模型入手？

建議優先測試 `Phi-4-mini` 或經過 4-bit 量化的 `Phi-3.5-mini`／`Phi-4-multimodal`。這些版本在 8GB VRAM 下能保有足夠的上下文長度空間，不會一載入檔案就發生記憶體溢位。