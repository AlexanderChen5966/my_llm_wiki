---
title: 用 GitHub 雲端 Runner 讓 AI 從任何裝置開發 iOS／Android App（Claude Code 雲端 session × Xcode／Flutter）
date: 2026-12-01
tags: [dev/flutter, dev/ci-cd, ai/claude, type/how-to]
source: https://medium.com/%E5%BD%BC%E5%BE%97%E6%BD%98%E7%9A%84-flutter-app-%E9%96%8B%E7%99%BC%E5%95%8F%E9%A1%8C%E8%A7%A3%E7%AD%94%E9%9B%86/%E9%80%8F%E9%81%8E-github-%E7%9A%84%E9%9B%B2%E7%AB%AF-runner-%E4%BB%BB%E4%BD%95%E8%A3%9D%E7%BD%AE%E9%83%BD%E8%83%BD%E8%AB%8B-ai-%E7%94%A8-flutter-%E9%96%8B%E7%99%BC-ios-android-app-e8bf9e7e4f20（彼得潘的 App / AI Neverland〈透過 GitHub 的雲端 Runner，任何裝置都能請 AI 用 Flutter 開發 iOS & Android App〉，2026-10-25）
source_2: https://medium.com/%E5%BD%BC%E5%BE%97%E6%BD%98%E7%9A%84-swift-ios-app-%E9%96%8B%E7%99%BC%E5%95%8F%E9%A1%8C%E8%A7%A3%E7%AD%94%E9%9B%86/%E9%80%8F%E9%81%8E-github-xcode-runner-%E4%BB%BB%E4%BD%95%E8%A3%9D%E7%BD%AE%E9%83%BD%E8%83%BD%E9%80%8F%E9%81%8E-ai-%E9%96%8B%E7%99%BC-ios-app-fe9226d58d64（同作者〈透過 GitHub Xcode Runner，任何裝置都能透過 AI 開發 iOS App〉，2026-10-23；引 GitHub Changelog 2026-10-15 Xcode 27 runner image GA）
type: article
status: processed
asset_value: 112
---

> 來源與可信度：彼得潘同系列兩篇（Xcode 篇 48＋Flutter 篇 64，合計 112），**作者親自實測**（手機 Claude App 操作雲端環境），範例 repo 公開（`PeterPanSwift/Iceland-App3`、`PeterPanSwift/HalloweenMonster`），無業配；作者稱 Codex 雲端開發也能做到同樣的事。⚠️ 兩篇只到**模擬器截圖與錄影**；裝實機與上架作者留待後續文章，本條不涵蓋。

## T（核心論點）

> **本機沒有 Mac、沒裝 Xcode／Flutter SDK／模擬器也能開發行動 App：把「建置與模擬器」交給 GitHub Actions 的雲端 Runner，把「寫程式與指揮 Runner」交給雲端 AI session，你只要一台能連網的裝置下指令、拿交付物。**

真正值得帶走的是兩件事：① 交付物要在 prompt 裡寫成**可檢查的檔案**（錄影、上架截圖、App Icon、README，放進 repo）；② AI 第一次做時**試錯很多**，做完要請它把過程沉澱成 skill，下次直接照走——作者把 Flutter 那次的經驗開源成 `flutter-ci-demo-recording` skill。

## B（適用場景）

**適用：**
- 手上只有 Windows 電腦或 Android 手機，想做 iOS App 原型或 demo 影片
- 想快速產出**上架素材**（模擬器操作影片、加標題的上架截圖、App Icon）的個人開發者
- Flutter 專案要同時拿 iOS 與 Android 模擬器的錄影／截圖，不想在本機維護兩套模擬器
- 需要測最新 Xcode／新機型模擬器（Xcode 27 runner image 2026-10-15 GA，可跑 iPhone 18 Pro、iPhone Duo 模擬器）

**不適用 / 注意：**
- 🔴 **模擬器錄影 ≠ 實機測試**：效能、耗電、相機／推播等硬體行為仍要實機驗證（同 [[devin-macos-vm-ios-simulator-foldable-testing]] 的模擬器證據邊界）
- 裝實機與上架 App Store／Play Store 需要簽章、憑證與帳號設定，兩篇都沒示範
- 雲端 session 要開「完整網路存取權」AI 才能抓網路圖片——圖片版權與網路權限的風險要自己評估
- GitHub Actions 的 macOS Runner 用量計費與額度、雲端 AI session 的額度，原文未提，導入前自行確認
- AI 首次跑 Flutter 流程「遇到許多問題、嘗試很多做法才完成」：第一次的時間與用量不代表常態

## R（操作步驟）

### 1. 前置（只做一次）

1. **接 GitHub**：電腦版 Claude App → 自訂 → 連接器 → 探索 → 連接 GitHub 整合 → 點「修正安裝 Claude GitHub 應用程式」→ 安裝 GitHub App（出現綠色勾勾即完成）。Codex 雲端開發則在選環境時連結 GitHub 帳號
2. **建 repo**：Runner 必須掛在 GitHub repository 上才能建置，先在 GitHub 網頁建**空白** repo（如 `Iceland-App3`），專案程式讓 AI 生成

### 2. 開雲端 session 下指令

1. 手機或電腦 Claude App → Code 頁面 → 新增工作階段 → 選**雲端環境**
2. 環境設定把網路存取改成 `完整網路存取權`（方便 AI 從網路抓圖）
3. 選定 GitHub Repository；Codex 則在 prompt 裡寫 repo 名稱
4. prompt 把交付物寫清楚（作者原文）：

> 請用 Flutter 開發介紹萬聖節妖怪的 App，需求如下
> - 從網路找妖怪的圖片
> - 設定 App Icon
> - 使用 GitHub 的 runner，錄製 App 在 iPhone 18 Pro Max 和 Pixel 10 模擬器的操作影片。影片只需要 App 的操作，請刪除多餘的部分，再將影片壓縮傳給我
> - 截圖上架的圖片

（Xcode 篇同結構，改成「用 SwiftUI 開發」「使用 GitHub 的 Xcode runner，用 Xcode 27 錄製…iPhone 18 Pro Max 模擬器」「截圖上架 App Store 的圖片」）

### 3. 實測結果

| | Xcode 篇（SwiftUI，冰島介紹） | Flutter 篇（萬聖節妖怪圖鑑） |
|---|---|---|
| 平台 | iOS 模擬器（iPhone 18 Pro Max） | iOS＋Android 模擬器（iPhone 18 Pro Max、Pixel 10） |
| 操作影片 | 87 秒 | 各 40 秒 |
| 上架截圖 | 5 張（加標題） | 5 張（加標題） |
| App Icon | 極光下的草帽山剪影 | 月夜南瓜燈 |
| repo 產出 | 完整專案＋README；影片與圖片放 `Deliverables/` | 完整專案＋README |

### 4. 後續修改

之後要改 App，只要開 Claude Code 雲端 session 時綁同一個 repository 再下指令。

### 5. 🔑 把試錯過程做成 skill

Flutter 篇 AI 過程中卡關多次才完成 → 作者請 Claude 依這次經驗產出 `flutter-ci-demo-recording` skill（開源於 `PeterPanSwift/flutter-ci-demo-recording-skill`），下次同類任務直接載入，省掉重新摸索 Runner 錄影流程的時間。這是「做對一次、再固化」的典型例子：**能沉澱成 skill 的是踩過的坑與已驗證的步驟，不是第一次的 prompt**。

## C（關鍵行動）

- [ ] 拿一個小 Flutter demo 試一輪：空 repo＋雲端 session＋同樣格式的交付物 prompt，記下實際耗時、Actions 分鐘數與卡關點
- [ ] 跑完請 AI 把流程寫成 skill，與作者開源的 `flutter-ci-demo-recording` 對照，裝進自己的 skill 庫前先看過內容（第三方 skill 先審）
- [ ] 把「模擬器影片只是 demo 證據」寫進驗收清單：要上線的功能仍排實機測試
- [ ] 等作者後續「裝實機與上架」文章出來再補本條

## 原始摘要

彼得潘兩篇實作教學：GitHub Actions 的雲端 Runner（Xcode runner image 已提供 Xcode 27）讓人不用本機安裝 Xcode、Flutter SDK、Android Studio 與模擬器，從手機或任何電腦的 Claude App（或 Codex）開雲端 session，讓 AI 在 Runner 上建置 SwiftUI／Flutter App、錄製模擬器操作影片、製作上架截圖與 App Icon，成果推回 GitHub repo。Xcode 篇示範連接器與 GitHub App 安裝、建空白 repo、開完整網路存取；Flutter 篇沿用同一套前置，同時產出 iOS 與 Android 錄影，並建議把 AI 試錯過程做成 skill（作者開源 flutter-ci-demo-recording）。實機安裝與上架留待後續文章。

**合併判斷（2026-12-01）**：同作者同系列、同一套流程（Flutter 篇的前置直接引 Xcode 篇），合併為一條；wiki 既有條目沒有「GitHub Runner＋雲端 AI session 做行動 App」的主題。

## 相關連結

- [[devin-macos-vm-ios-simulator-foldable-testing]] — 🔴 雲端 macOS VM 模擬器證據的邊界（無實機、錄影經剪輯）；本條的模擬器錄影同樣不能當實機測試
- [[claude-code-cloud-scheduled-tasks-practice]] — Claude Code 雲端 session 的使用判準（材料在 GitHub、不用你在電腦前）；本條是把它用在行動 App 建置的例子
- [[skill-decision-what-to-automate]] — 什麼該做成 skill：本條「試錯過程沉澱成 flutter-ci-demo-recording skill」的判斷依據
- [[agent-device-cross-platform-testing]] — 本機路線：AI 直接操作 iOS／Android 模擬器與真機
- [[claude-gh-ci-monitoring]] — 讓 Claude 用 `gh` 顧 CI；Runner 跑完後的狀態檢查
- [[minewatch-app-store-release-architecture]] — 個人開發的 App Store 上架流程，可補本條缺的上架段
- [[synthesis-android-flutter-ai-toolchain]] — Flutter／Android AI 工具鏈精粹
