---
title: "使用 Antigravity 和 Gemini 4 打造智慧家庭能源系統的 Agentic 工程方法"
source: "https://codelove.tw/@tony/post/ag2lp3"
author:
published:
created: 2026-11-26
description: "要執行屋頂太陽能、家用電池、兩台電動車（*EV*）以及動態逐時電價，需要精密協調。若沒有自動化，這些系統只會彼此衝突。在家裡，我使用東西向雙面太陽能板連接一台混合式**逆變器**與 10 kWh 電池，並搭配一台插電式油電混合車、一台電動車，以及電力公司的動態電價。晴天時，絕不應該買市電，因為太..."
tags:
  - "clippings"
status: "inbox"
---
[小編精選 - 技術文章翻譯](https://codelove.tw/@tony) · [11月25日](https://codelove.tw/@tony/post/ag2lp3 "2026-11-25 13:02:35")

## 使用 Antigravity 和 Gemini 4 打造智慧家庭能源系統的 Agentic 工程方法

要執行屋頂太陽能、家用電池、兩台電動車（ *EV* ）以及動態逐時電價，需要精密協調。若沒有自動化，這些系統只會彼此衝突。

在家裡，我使用東西向雙面太陽能板連接一台混合式 **逆變器** 與 10 kWh 電池，並搭配一台插電式油電混合車、一台電動車，以及電力公司的動態電價。晴天時，絕不應該買市電，因為太陽能就能免費替電池充電。陰天、雲多的日子，則應只在每小時最便宜的時段購買市電。此外，如果你在插電充電之前先用市電替家用電池充電，車子會立刻把你剛充好的家用電池電量吸走。

上個週末，從星期六晚上開始花了幾個小時實作後，我打造了 **[cheap-watts](https://github.com/rsamborski/cheap-watts)** ，用來自動化這套流程，並將其開源到 GitHub；整個專案包含完整的離線單元測試套件，且歷經 25 次以上的提交。

最棒的是？我幾乎沒有親自碰到程式碼。

透過在 **[Google Antigravity](https://g.dev/ai/antigravity-rs)** 中結合 **[Gemini 4 Hydrogen](https://g.dev/cloud/gemini-4-hydrogen)** 與 **[Gemini 4 Carbon](https://g.dev/cloud/gemini-4-carbon)** ，我實踐了 **代理式工程（agentic engineering）** ，並把注意力放在高層架構上。以下是這個週末開發的三個主要心得：

- **雙模型工作流程。** 用 Gemini 4 Hydrogen 進行快速互動式規格討論，並用 Gemini 4 Carbon 進行跨檔案程式撰寫與測試。
- **乾淨的硬體抽象層。** 把實體逆變器與車輛 API 隔離在介面之後，讓硬體意外只需要一個 commit 就能修正。
- **自動化安全閘門。** 結合機密掃描、pull request（ *PR* ）檢查，以及 `--dry-run` 旗標，讓代理能快速行動又不會冒著洩漏正式金鑰或損壞硬體的風險。

## 拆分工作流程：用 Gemini 4 Hydrogen 寫規格，用 Gemini 4 Carbon 寫程式

多數開發者會把所有任務都交給單一 AI 模型。不是你得在一個偏重推理的模型前等待、來回反覆打磨早期想法，就是你讓一個快模型處理跨檔案重構，結果邊界情況漏掉一堆。

在 Antigravity 裡，我依照各自最擅長的事情，把工作流程拆成兩個模型：

- **Gemini 4 Hydrogen 用於腦力激盪與需求整理。** 初期架構工作是一段快速對話。你會驗證假設、權衡取捨，並定義邊界情況。Hydrogen 回應快、配額使用效率高，很適合互動式探索。週六晚上，在生成第一個 `.py` 檔案之前，我先和 Hydrogen 一起撰寫了 `docs/planning/` 下的三份規劃文件。我建立了架構決策紀錄（Architecture Decision Record，`adr-001-initial-architecture.md`）、五階段執行計畫（`execution-plan.md`）以及任務待辦清單（`tasks.md`）。
- **Gemini 4 Carbon 用於寫程式。** 規格準備好後，我就切換到 Carbon 進行實作。Carbon 是為長期軟體工程而打造的。我把 `tasks.md` 中的一個階段以及 `ADR-001` 交給它。Carbon 建立了模組骨架、撰寫二進位通訊協定的位元遮罩、生成離線 JSON fixtures，並持續跑 `pytest`，直到所有測試都通過。

這樣的拆分改變了我週末的使用方式。與其親自除錯 OAuth 權杖輪替或手動計算 Modbus 註冊位址偏移，我改以系統架構師的角色工作。我定義規則、在本地網路上測試硬體連線，並審查 PR。

## cheap-watts 系統架構內部

[![Architecture diagram: solar forecasts, dynamic tariffs, and battery and EV state of charge feed a 30-minute planner that updates the inverter over local LAN Modbus and emails EV charging windows.](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/oa1sllqaxza0bfk4mlgl.png)](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/oa1sllqaxza0bfk4mlgl.png)

在週六的腦力激盪會議中，我和 Gemini 4 Hydrogen 一起排除了建立網頁儀表板的想法。儀表板會為本應在背景無人值守運作的服務增加前端維護負擔。

因此，我把 `cheap-watts` 設計成無頭式 Python 3.12 命令列介面（CLI），由 `uv` 管理，並透過 `cron` 每 30 分鐘觸發一次。每天執行 48 次，能讓排程器對天氣變化與已插電車輛保持即時回應，同時仍低於車輛遠端資訊服務 API 每帳號每天 50 次請求的配額。

從週六晚上到週二的 git 歷史，可看出四個關鍵架構決策。

### 從雲端 API 轉向本地 LAN Modbus

在週六晚上第二階段，Gemini 4 Carbon 建立了電力公司電價、Open-Meteo 太陽能預報、車輛遠端資訊服務，以及逆變器供應商雲端 API 的唯讀用戶端。太陽能預報用戶端支援東向（-90°）與西向（90°）雙屋面板，且不需要 API 金鑰。緊接著，我新增了一個唯讀的 `cheap-watts probe` CLI 命令，用來測試正式憑證。

在週日執行 `probe` 後，我發現了第一個硬體限制。我的逆變器 Wi-Fi 棒狀記錄器是連到第三方手機 App，而不是逆變器製造商的雲端平台。那個平台沒有自助式開發者金鑰，也沒有公開的充電排程寫入端點。

由於我已經把逆變器操作封裝在 Python `Protocol`（`InverterClient`）之後，這次轉向只需要一個 commit。我請 Gemini 4 Carbon 在同一個 protocol 後方建立本地 LAN 適配器。Carbon 實作了一個透過本地 8899 連接埠運作的 Modbus-over-TCP 用戶端。它會讀取即時註冊值，並寫入逆變器的 6 槽充電排程，同時保留星期與發電機位元遮罩不變。本地 LAN 控制移除了雲端速率限制，不需要任何外部 API 金鑰，也不會影響手機 App。

### 先太陽能、後電池的邏輯，以及先車後電池的排序

[![Decision flowchart for each 30-minute cron run: sunny forecasts turn grid charging off for free solar and slow EV charging, while low-sun forecasts schedule the EV window first before locked cheap grid battery charging.](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/ou94hxo3s6dp6vzzyrat.jpg)](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/ou94hxo3s6dp6vzzyrat.jpg)

要協調家用電池與兩台 EV，需要清楚的排序規則，這些規則寫在 `src/engine/planner.py` 中：

- **晴天預報。** `cheap-watts` 會把整天的市電充電功能 **關閉** ，讓屋頂太陽能免費替電池充電。如果某台車電量偏低，它會寄信提醒我插上車子，利用多餘的太陽能進行慢速白天充電。
- **陰天預報（低日照）。** 排程器會計算補足一般每日用電量與可配置緩衝所需的市電缺口。接著它會把市電充電 **打開** ，並在最便宜的電價時段補足該缺口。
- **先車後電池。** 車輛電量狀態來自車廠的遠端資訊服務 API，並透過互動式 OAuth 2.0 Device Code CLI 流程授權一次即可。當 EV 或插電式油電混合車正在充電，或需要充電時段時，`cheap-watts` 會封鎖逆變器市電充電可用的那些時段。它會把最便宜的電池充電時段排在 **車輛時段結束之後** ，這樣車充就不會立刻把剛由市電購買來的 kWh 從家用電池中抽走。

### 透過黏性日充電計畫，避免充電中途反覆改寫

當這條管線每 30 分鐘根據即時資料執行後，一個細微但有狀態的排程 bug 出現了。

假設電力公司公布隔日電價，而 `cheap-watts` 安排電池在 02:00 到 04:00 進行市電充電。到了 02:30，`cron` 又執行一次。因為電池現在電量更高，無狀態的排程器會計算出更小的缺口，並在充電途中重寫目前的充電計畫。把 24 小時前瞻視窗往前滾動，也可能在逆變器 6 槽 00:00..24:00 排程環狀結構上造成 25 小時回捲碰撞。

我把這個症狀描述給 Antigravity，但沒有手動編輯 `planner.py`。Gemini 4 Carbon 加入了黏性排程保護，將每日充電計畫鎖定在電力公司啟用中的日前電價視窗。排程會在每 30 分鐘的執行之間保持鎖定，只有在以下情況才會提早解鎖：

- EV 插上電或產生充電衝突（`ev_conflict_override`）。
- 電力公司公布新的日前電價視窗（`new_tariff_horizon`）。
- 天氣預報在晴天與低日照兩種模式之間切換（`solar_regime_changed`）。

### 只發送訊號型通知，以及具韌性的迷你電腦部署

沒有人想一天收到 48 封狀態郵件。`cheap-watts` 會把上一次套用的排程與通知時間戳記儲存在 `data/state.json`。它只會在電池充電計畫改變，或新的 EV 建議觸發且超出 12 小時冷卻期時，才寄送 SMTP 電子郵件。

在家用迷你電腦上部署時，我和 Gemini 4 Hydrogen 比較了本地 `uv` 執行與 GitHub Container Registry（ghcr.io）。我選擇了 [ghcr.io](http://ghcr.io/) ，並採用分離式 `crontab` 設定：

```bash
# 使用快取的本地映像，每 30 分鐘執行一次最佳化：
*/30 * * * * docker run --rm --network host --env-file /opt/cheap-watts/.env -v /opt/cheap-watts/data:/app/data -v /opt/cheap-watts/logs:/app/logs ghcr.io/rsamborski/cheap-watts:latest run >> /opt/cheap-watts/logs/cron.log 2>&1

# 以另一個每小時排程拉取映像更新：
15 * * * * docker pull --quiet ghcr.io/rsamborski/cheap-watts:latest >> /opt/cheap-watts/logs/cron.log 2>&1
```

將 `docker pull` 與 `docker run` 分開，可確保暫時性的網路中斷或 GitHub 故障，永遠不會阻擋對逆變器的本地 LAN Modbus 控制。

## 透過 romin-security 技能與 PR 閘門，確保代理式工程安全

[![Pipeline diagram: an Agent PR passes five automated checks (romin-security, Gitleaks, Ruff and Black, Pytest over 90% coverage, and Docker smoke test) before publishing a container image to GitHub Container Registry for the mini PC.](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/l8t6i3h9apbpyk0wipjk.jpg)](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/l8t6i3h9apbpyk0wipjk.jpg)

讓 AI 編碼代理在含有公用事業 API 權杖、車輛 OAuth 憑證與實體逆變器註冊值的程式庫裡快速行動，風險非常高。只要在公開 GitHub 倉庫中有一個錯誤 commit，幾秒內就可能被自動掃描器抓到正式金鑰。

在週六晚上寫第一行應用程式程式碼之前，我先執行了 **[`romin-security` 技能](https://github.com/palladius/gemini-cli-palladius-public-goodies/tree/main/skills/romin-security)** 。這個技能由 Riccardo Carlesso 根據 [Romin Irani 的安全指南](https://medium.com/google-cloud/the-hackathon-security-guide-how-to-vibe-code-without-burning-down-your-project-0653cf6a82b9) 進行整理。其設計目的是在快速代理式開發時防止機密外洩，並從一開始就保護了這個倉庫：

- **零硬編碼機密。** 所有憑證都從 `.env` 載入（`.env.example` 保持空白），並包裝在 Pydantic 的 `SecretStr` 欄位中，確保金鑰不會出現在堆疊追蹤或日誌裡。已輪替的車輛 OAuth refresh token 使用 `0600` 檔案權限。
- **自訂 Gitleaks 規則。** 我加入了 `.gitleaks.toml` 與自訂樣式，包括電力公司使用的 `sk-` 個人 API token。Gitleaks 會在本地 `pre-commit` hooks 與 GitHub Actions 中執行，並設定 `fetch-depth: 0` 來掃描完整提交歷史。
- **CI 最小權限與開源前清理。** 每個持續整合（CI）工作流程都設定 `permissions: {}`，並將第三方 actions 鎖定到完整 commit SHA。在把倉庫公開之前，我清除了個人資料、一般化車輛設定，並新增了 `SECURITY.md`。

### 透過 AGENTS.md 與受保護的 PR 強化品質

當核心引擎可運作後，我在 GitHub 上保護了 `main` 分支，並把代理規則寫入 `AGENTS.md`。無論是我還是 Antigravity，都不能直接推送到 `main`。每一個 bug 修正、重構或新功能都必須使用分支，並在合併前通過五道 PR 關卡：

- **Gitleaks：** 掃描完整 commit 歷史中的機密。
- **Ruff：** 執行 Python 靜態 lint 檢查。
- **Black：** 驗證程式碼格式一致性。
- **Pytest：** 執行離線 fixture 測試套件，並強制 **`> 90%` 分支覆蓋率** （`pyproject.toml` 中的 `fail_under = 90`）。
- **Docker build 與 CLI smoke test：** 確認容器映像能正常啟動，之後才把 `:latest` 發佈到 [ghcr.io](http://ghcr.io/) 。

這些關卡在自動執行時能有效約束 Gemini 4 Carbon。當某項變更使測試覆蓋率低於 90% 或觸發 lint 規則時，`pre-commit` 與 CI 會阻止合併。代理會先自行修正失敗專案，再讓我審查 PR。

## 真實世界測試：從 --dry-run 切換到正式模式

單元測試只能驗證數學，不會驗證真實的天氣預報或逆變器韌體怪癖。由於 `cheap-watts` 會對一台 10 kW 並網混合式逆變器寫入 Modbus 保持註冊值，我從一開始就把 `--dry-run` 設計成嚴格的硬體安全閘門。

在 `--dry-run` 模式下，容器會查詢所有即時輸入：電力公司電價、雙串列太陽能預報、車輛遙測，以及本地逆變器的 Modbus 註冊值。它會跑完整個排程器，跳過所有 Modbus 寫入呼叫，並在變更通知信件標題前加上 `[DRY-RUN]`。

在正式上線前，我先讓 `cheap-watts` 在我的迷你電腦上以 `--dry-run` 模式執行了好幾天，並監控它發出的 `[DRY-RUN]` 警示。到目前為止，每一個決策都很準確，從建議最便宜的車輛充電時段，到在車子充飽後立刻安排電池市電充電的容量都很準。每次收到警示時，我都會先驗證排程，然後手動套用完全相同的設定。

經過那段測試期後，我把 `crontab` 裡的 `--dry-run` 拿掉，將 `cheap-watts` 切換到正式模式。每次推出重大更新時，我都會先把 `--dry-run` 打開，確認沒有任何東西壞掉，再重新啟用對逆變器的即時寫入。

## 下一步

想探索這個專案，或在你的下一個週末開發中嘗試代理式工程工作流程嗎？以下是可前往的方向：

- **在 GitHub 上查看程式碼。** 瀏覽 [cheap-watts 倉庫](https://github.com/rsamborski/cheap-watts) ，查看排程器、將其改寫為符合你本地的電價 API，或重用 `AGENTS.md` 與 CI 閘門。
- **保護你的代理式工作流程。** 閱讀更多關於 [Romin Irani 的安全做法](https://medium.com/google-cloud/the-hackathon-security-guide-how-to-vibe-code-without-burning-down-your-project-0653cf6a82b9) ，並參考 Riccardo Carlesso 整理成 [GitHub 上的 `romin-security` 技能](https://github.com/palladius/gemini-cli-palladius-public-goodies/tree/main/skills/romin-security) 。
- **進一步了解 Gemini 4 Carbon。** 查看 [Gemini 4 Carbon 總覽](https://g.dev/cloud/gemini-4-carbon) 。
- **進一步了解 Gemini 4 Hydrogen。** 查看 [Gemini 4 Hydrogen 總覽](https://g.dev/cloud/gemini-4-hydrogen) 。
- **開始你自己的代理式工程專案。** 下載並使用 [Google Antigravity](https://g.dev/ai/antigravity-rs) 開發。

## 與我聯絡

我一直很好奇別人如何在專案中運用代理式工程。歡迎在社群媒體上和我分享你的配置與問題：

- [LinkedIn](https://www.linkedin.com/in/remigiusz-samborski/)
- [X](https://x.com/RemikSamborski)
- [Bluesky](https://bsky.app/profile/rsamborski.bsky.social)

---

原文出處： [https://dev.to/googleai/agentic-engineering-a-smart-home-energy-system-with-antigravity-and-gemini-4-53md](https://dev.to/googleai/agentic-engineering-a-smart-home-energy-system-with-antigravity-and-gemini-4-53md)

---

## 小編精選 - 技術文章翻譯

精選技術文章翻譯，幫助開發者持續吸收新知。

[0留言](https://codelove.tw/@tony/post/ag2lp3) [62瀏覽](https://codelove.tw/@tony/post/ag2lp3)

---

**共有 0 則留言**

[登入之後發表留言](https://codelove.tw/login?to=http://codelove.tw/@tony/post/ag2lp3)

---

> [!secondary] Secondary
> 文字內容提供幾種功能：  
> 1) --- 會變成分隔線（上一行必須是空白）  
> 2) # 會變成一級標題  
> 3) ## 會變成二級標題  
> 4) ### 會變成三級標題  
> 5) \*\*粗體文字\*\*會顯示 **粗體文字**  
> 6) \`\`\`當第一行與最後一行會顯示程式碼  
> 7) 請搜尋 Markdown 語法，了解各種格式

[小編精選 - 技術文章翻譯](https://codelove.tw/@tony)

---

精選技術文章翻譯，幫助開發者持續吸收新知。

熱門文章

---

🔥 [Google Gemini CLI 教學：如何安裝與使用（附圖片）](https://codelove.tw/@tony/post/qvpDJ3)

🔥 [【Claude Code】應加入 Agent 的 20 個 Skills｜skills.sh 活用指南](https://codelove.tw/@tony/post/am270q)

🔥 [🧠 我試用了 100 個 Claude Skills。這些是最好的。](https://codelove.tw/@tony/post/x216vq)

🔥 [GPT-6.2 Astra vs GPT-6 Astra：費率降了，任務結果怎麼取捨？](https://codelove.tw/@boluoji123/post/amZEMq)

🔥 [2026 年程式圈很熱門的 10 個技能](https://codelove.tw/@tony/post/a9yLpa)

##### 🏆 本月排行榜

🥇

[boluoji](https://codelove.tw/@boluoji123)

📝62 💬3 ❤️9

1,759

🥈

[我愛JS](https://codelove.tw/@JsLover0018)

📝4 💬2 ❤️6

181

🥉

[站長阿川](https://codelove.tw/@howtomakeaturn)

📝5 💬3 ❤️3

146

評分標準：發文×10 + 留言×3 + 獲讚×5 + 點讚×1 + 瀏覽數÷10

本數據每小時更新一次

> [!dark] Dark
> [川川電商事務所｜專做電商的工程師團隊。Shopify 客製化・全客製電商 ➡️ 了解更多](https://chuanchuan.tw/)

<iframe sandbox="allow-forms allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts allow-top-navigation-by-user-activation" frameborder="0" src="https://googleads.g.doubleclick.net/pagead/ads?client=ca-pub-1009112352200321&#38;output=html&#38;adk=1812271804&#38;adf=3025194257&#38;abgtt=6&#38;lmt=1795684232&#38;plaf=7%3A2&#38;plat=1%3A16777216%2C3%3A128%2C4%3A128%2C9%3A32%2C16%3A8388608%2C17%3A32%2C24%3A32%2C25%3A32%2C30%3A1081344%2C32%3A32%2C41%3A32%2C42%3A32%2C43%3A32%2C44%3A32&#38;format=0x0&#38;url=https%3A%2F%2Fcodelove.tw%2F%40tony%2Fpost%2Fag2lp3&#38;pra=5&#38;aiof=14&#38;asro=0&#38;aimartd=4&#38;aieuf=1&#38;aicrs=1&#38;uach=WyJtYWNPUyIsIjI3LjIuMCIsImFybSIsIiIsIjE1OC4wLjgxMjcuMzciLG51bGwsMCxudWxsLCI2NCIsW1siQ2hyb21pdW0iLCIxNTguMC44MTI3LjM3Il0sWyJOb3QuQS9CcmFuZCIsIjI0LjAuMC4wIl0sWyJHb29nbGUgQ2hyb21lIiwiMTU4LjAuODEyNy4zNyJdXSwwXQ..&#38;dt=1795684232824&#38;bpp=2&#38;bdt=77&#38;idt=71&#38;shv=r20261118&#38;mjsv=m202611110101&#38;ptt=9&#38;saldr=aa&#38;abxe=1&#38;cookie=ID%3Db934e6665c1b4184%3AT%3D1789457068%3ART%3D1795684167%3AS%3DALNI_MY9HFNaAMzOc50bDWLpTMau_opL7w&#38;gpic=UID%3D000015717d63c1dd%3AT%3D1789457068%3ART%3D1795684167%3AS%3DALNI_MZ0CzPil6jV5KhaXFobHcQlbYl26Q&#38;eo_id_str=ID%3Dec30b0affb026999%3AT%3D1789457068%3ART%3D1795684167%3AS%3DAA-AfjZ033CkCoxpw7LBLBwCqnCB&#38;nras=1&#38;correlator=272978292636&#38;frm=20&#38;pv=2&#38;u_tz=480&#38;u_his=1&#38;u_h=1080&#38;u_w=1920&#38;u_ah=1050&#38;u_aw=1920&#38;u_cd=24&#38;u_sd=1&#38;dmc=32&#38;adx=-12245933&#38;ady=-12245933&#38;biw=1680&#38;bih=913&#38;scr_x=0&#38;scr_y=0&#38;eid=95404663%2C95408436%2C95408927%2C95409689%2C95409873%2C95410045%2C122882241%2C95340253%2C95340255&#38;oid=2&#38;pvsid=6928499933360214&#38;tmod=1643410847&#38;uas=0&#38;nvt=1&#38;fsapi=1&#38;ref=https%3A%2F%2Fcodelove.tw%2F%3Fsort%3Dlatest%26page%3D1&#38;fc=1920&#38;brdim=0%2C0%2C0%2C0%2C1920%2C30%2C0%2C0%2C1680%2C913&#38;vis=2&#38;rsz=%7C%7Cs%7C&#38;abl=NS&#38;fu=32768&#38;bc=31&#38;bz=0&#38;ifi=1&#38;uci=a!1&#38;fsb=1&#38;dtd=109" title="Advertisement" aria-label="Advertisement"></iframe>