---
title: "Codex：7 組實用提示詞，讓 AI 先找根因、規劃修改並檢查程式碼 | 教學與資訊"
source: "https://tools.wingzero.tw/articles/4234"
author:
  - "[[赤紅翼零]]"
published: 2026-12-16
created: 2026-12-17
description: "整理 X 使用者 @LDT0545 分享的七組 Codex 提示詞，附英文原文與台灣繁體中文翻譯，涵蓋除錯、測試、規劃、程式碼審查、重構與 AGENTS.md。"
tags:
  - "clippings"
status: "inbox"
---
使用 Codex 時，只說「修好這個錯誤」、「讓它能動」或「整理程式碼」，往往沒有交代驗收方式。AI 可能改了很多檔案，卻沒有處理真正的問題。

X 使用者 @LDT0545 分享了七組可直接複製的提示詞，涵蓋找出根因、重現錯誤、規劃修改、程式碼審查、重構與累積專案知識。以下保留英文原句，並附上台灣繁體中文翻譯及使用時機。

## 1\. 修改前先找出真正的錯誤原因

適合原因不明或反覆出現的問題。先要求 Codex 說明根因，再進行修正。

**英文原文**  
`find the root cause before you touch any code. explain it in 3 lines, then fix it.`  
**台灣繁體中文**  
先找出根本原因，再動任何程式碼。用 3 行說明原因，接著修正。

## 2\. 寫測試證明錯誤存在

如果錯誤可以重現，先讓測試失敗，再修正並確認測試通過，有助於避免問題再次發生。

**英文原文**  
`write a failing test that reproduces this bug. then make it pass.`  
**台灣繁體中文**  
先寫一個會失敗的測試來重現這個錯誤，再修改程式碼讓測試通過。

## 3\. 先規劃，再開始修改

功能涉及多個步驟時，可先審閱計畫，確認方向後才讓 AI 動手。

**英文原文**  
`make a plan in steps. wait for my ok before you edit any file.`  
**台灣繁體中文**  
先列出分步計畫。等我同意後，再修改任何檔案。

## 4\. 先確認會改到哪些檔案

範圍不清楚時，先看檔案清單與修改理由，避免不必要的變更。

**英文原文**  
`list every file you'll change and why. no changes yet.`  
**台灣繁體中文**  
列出你打算修改的每個檔案及原因。先不要做任何修改。

## 5\. 請 Codex 審查自己的修改

完成修改後，請它檢查可能的錯誤、回歸風險與缺少的測試。重要變更仍值得由人類審查。

**英文原文**  
`review your last diff like a senior engineer who wants to reject it.`  
**台灣繁體中文**  
像一位準備退回這次修改的資深工程師一樣，仔細審查你剛才的程式碼差異。

## 6\. 重構時維持既有行為

整理程式碼時，明確要求維持功能，再執行相關測試檢查結果。

**英文原文**  
`refactor this without changing behavior. run the tests after.`  
**台灣繁體中文**  
重構這段程式碼，維持原本的行為。完成後執行測試。

## 7\. 把專案知識寫進 AGENTS.md

將已確認且適合長期保留的專案規則、測試指令與注意事項整理進 AGENTS.md，讓後續工作有一致的參考。寫入前請檢查內容是否正確，並避免放入密鑰或個資。

**英文原文**  
`add what you learned about this repo to AGENTS.md.`  
**台灣繁體中文**  
把你從這個程式碼儲存庫學到的事項整理到 AGENTS.md。

## 如何搭配使用

除錯時可先用第 1、2 組確認原因與重現方式。大型修改可先用第 3、4 組確認範圍，再用第 5、6 組檢查修改結果。每組提示詞都可加上錯誤訊息、相關檔案與專案的測試指令，讓 Codex 更容易驗證成果。實際處理時間仍取決於問題複雜度與測試環境。

原始貼文  
[X 使用者 @LDT0545 的貼文](https://x.com/LDT0545/status/2132833939022811521)