---
title: ChatGPT 排程任務的差異判準 prompt 寫法
date: 2026-08-20
tags: [ai/prompt-engineering, ai/workflow, type/how-to]
source: https://www.bnext.com.tw/article/91928/chatgpt-scheduled-task-prompt
type: note
status: processed
asset_value: 24
---

## 核心論點

ChatGPT 排程任務已能記住上次執行結果並自動比對差異，但多數人收到的仍是「每天都差不多」的廢話報告——因為 prompt 裡沒有定義「什麼變化才算有意義」，也沒有明確抑制「重整昨天資料」的行為。

## 重點整理

- 使用門檻：需 ChatGPT Plus 以上方案；入口在網頁版左側欄「排程」
- 四步驟：①寫清楚追蹤主題與精確來源清單（來源越精確越不浪費算力爬無關頁面）②定義可量化的變化判準 ③沒符合就只回「無重大變化」④設定達成後自動停止
- 判準要具體可量化，例如「出現新功能公告」「售價浮動超過 5%」「有特殊 Sale 活動」
- 關鍵抑制句：「比對上次結果，只回報符合判準的差異，沒有符合就回覆無重大變化，不要重新整理昨天的資料」——這句話是用來停止「時間戳不同、內容一樣」的廢話通知
- 通知格式要求四項：來源連結、發布時間、具體變化、建議行動
- 可直接複製的模板：「每個工作日早上 8:00，用 [來源清單] 查詢 [追蹤主題]。比對上次結果，只在出現以下情況時通知我：[有意義變化的定義]。通知時附：來源連結、發布時間、具體變化、建議行動。沒有符合的變化，只回覆：無重大變化。[目的達成後] 停止這個任務。」

## 可用之處

同一組「判準 + 抑制重述 + 停止條件」可直接搬到本知識庫的定期掃描類 Skill（daily-brief-generator、wiki-health-check）：把「什麼算有變化」寫死成可量化判準，沒變化就回一行，避免每日簡報變成內容重複的儀式性報告。

## 補充資料

**2026-12-15 補充（來源：ChatGPT Tasks（排程任務）免寫程式自動化教學，aiposthub／Philo，2026-11-25，https://www.aiposthub.com/chatgpt-tasks-scheduled-automation-no-code-guide-20261125/）**
- 三種觸發模式：單次／週期排程、條件監控（定期巡檢網頁或已授權的 Gmail／Slack／GitHub，只在符合條件時通知＝本條目判準寫法的產品化）、事件觸發（限已串接工作區整合者）
- 各方案額度（⚠️ 二手整理、未對官方核對，且與本條目「需 Plus 以上」說法不一致，以官方為準）：Free／Go 3 個、每日 1 次、彈性時間區間；Plus 5 個、最快每小時、可指定精準時間；Business／Edu 10–15 個；Pro／Enterprise 15 個；最短間隔都是每小時，不適合秒級盯盤
- 長期沒點開結果或需要重新授權卻無人回應，任務會被 Auto-Pause；建議每月進左側欄「Scheduled」巡檢一次，順手清掉已執行完的單次提醒以免佔額度
- 通知要到 Settings > Notifications > Tasks 打開 Push 與 Email，「到點沒反應」多半是這裡沒開
- 指令要寫明「台灣時間（UTC+8）」與時間範圍（過去 24 小時），並加防幻覺句「若查無符合條件的最新公開資料，請直接回覆『今日無最新動態』，切勿拿舊聞充數」——與本條目的抑制句互補
- 作者未附實測截圖；跨系統資料搬運（表單→ERP）仍超出 Tasks 能力邊界

## 相關連結

- [[agent-task-system-background-scheduling]]
- [[chatgpt-prompt-4-techniques]]
- [[ai-prompt-map-100-workflows]]
