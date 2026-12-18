---
title: "assistant-ui 是什麼？GitHub 破萬星開源 React AI 對話介面框架教學：10 分鐘打造支援串流、工具呼叫與人機協作的 ChatGPT 級前端"
source: "https://www.aiposthub.com/assistant-ui-react-ai-chat-framework-guide-20261129/"
author:
  - "[[Philo]]"
published: 2026-11-29
created: 2026-11-30
description: "assistant-ui 是什麼？GitHub 破萬星 MIT 開源 React／Next.js AI 對話前端框架完整教學！10 分鐘串接 Vercel AI SDK、LangGraph 與 MCP 工具卡片，輕鬆打造企業級 AI 助理介面。"
tags:
  - "clippings"
status: processed
---
幾乎每一家台灣軟體公司與新創團隊在開發內部 AI 助理或商業產品時，都踩過同一個看似簡單卻極度消耗工時的坑：後端串接大模型 API、RAG 檢索與工具呼叫明明兩天就寫完了，結果前端工程師光是刻一個「像 ChatGPT 一樣順滑的對話視窗」，竟然得花上兩三週還修不完 Bug。

只要親手從零寫過 AI 對話前端，你就知道魔鬼全藏在細節裡：文字高速串流吐字時，捲軸到底該自動鎖定最底端還是讓使用者往上回看？Markdown 裡的程式碼區塊還沒吐完就重新渲染導致畫面狂閃怎麼辦？如果 AI 呼叫外部查詢工具、需要把天氣卡片或訂單表格直接嵌進對話流裡，甚至在執行刪除資料前跳出「人工核准／拒絕」互動按鈕，自己手刻狀態機簡直是一場維護惡夢。

**assistant-ui** （GitHub 專案 `assistant-ui/assistant-ui`，MIT 開源授權）正是為了終結這種重複造輪子而生的 React／TypeScript 專用 AI 對話元件框架。它借鏡了 `shadcn/ui` 與 Radix UI 的無頭（Headless）組合設計哲學，不僅在 GitHub 迅速突破萬顆星，更直接內建串流渲染優化、自動智慧捲動、對話分支編輯、Generative UI 工具卡片，以及對 Vercel AI SDK、LangGraph 與 MCP 協定的深度整合。

對慣用 React、Next.js 與 Tailwind CSS 的台灣全端與前端工程師來說，學會這套開源框架能把企業級 AI 互動介面的開發週期從數週壓縮到十幾分鐘。這篇實戰指南將帶你拆解它的核心架構、與其他前端方案的選型比較，並一步步跑通第一個支援工具互動卡片的 AI 助理頁面。

![assistant-ui 是什麼？GitHub 破萬星開源 React AI 對話介面框架教學：10 分鐘打造支援串流、工具呼叫與人機協作的 ChatGPT 級前端](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/ai-news-x-30-20261129-b2-cover-20.jpg)

assistant-ui GitHub 官方視覺與技術參考（來源：https://github.com/assistant-ui/assistant-ui）

![](https://www.youtube.com/watch?v=5q5NgEFPgFY)

官方影片參考：Vercel's UI SDK explained: building blocks for AI-made interfaces

## 為什麼不該自己手刻聊天視窗？assistant-ui 的四大核心設計優勢

很多人初期會覺得「聊天介面不就是一個陣列迴圈加上輸入框嗎」，但現代 Agentic AI 的互動早已超越純文字一問一答。assistant-ui 把這幾年業界踩過的前端坑全部抽象成可自由組合的元件原語（Primitives），帶來四個立竿見影的工程優勢。

首先是 **極致流暢的串流體驗與對話分支管理** 。在高速串流輸出長篇技術文件與表格時，assistant-ui 內建了針對 React 渲染週期優化的狀態更新機制，避免每次吐出一個 Token 就觸發整頁重繪造成瀏覽器掉幀。同時，它開箱即支援使用者點擊「編輯先前問題」或「重新生成回覆」，並自動保留多條對話分支（Branching）讓你左右切換比較模型答案，體驗與頂級商業 AI 產品無異。

其次是 **原生支援 Generative UI（生成式動態元件）與人機協作（Human-in-the-Loop）** 。當後端大模型觸發一個名為 `query_order_status` 或 `approve_refund` 的工具呼叫時，你可以用 assistant-ui 提供的 `makeAssistantToolUI` 勾子，將該工具的參數與執行狀態直接綁定成自訂 React 元件。使用者看到的不再是一堆冰冷的 JSON 字串，而是互動式物流進度條、圖表，或是必須點下「確認送出」才會讓後端代理繼續執行的審核卡片。

第三則是 **完全不綁死後端引擎的 Runtime 抽象層** 。無論你的後端是用 Next.js 搭配 Vercel AI SDK、Python 寫的 LangGraph 代理、OpenAI Assistants API，還是透過公司地端部署的 Ollama、vLLM 與 MCP 伺服器轉接，assistant-ui 都提供對應的 Adapter 與自訂 Runtime 介面。前端 UI 程式碼完全不需為了換後端模型框架而打掉重寫。

第四是 **借鏡 `shadcn/ui` 的零鎖定客製化彈性** 。它不像傳統封閉式聊天外掛那樣把樣式寫死在黑盒裡，而是透過 CLI 將元件樣式與結構直接複製進你的專案資料夾，完整相容 Tailwind CSS 與無障礙鍵盤操作（A11y），設計師想改成公司品牌色系、側邊欄浮動助理（Copilot Sidebar）或滿版工作台，改起來毫無阻力。

| 前端 AI 介面方案比較 | assistant-ui（React 專用） | Gradio / Streamlit（Python 為主） | 從零手刻 React＋Tailwind |
| --- | --- | --- | --- |
| 介面美觀度與客製彈性 | 極高，支援 Tailwind 與企業設計系統無縫融合 | 偏原型展示風格，深度客製版面相當困難 | 理論上最高，但開發與維護工時極長 |
| 串流、分支與工具卡片支援 | 原生內建，支援 Generative UI 與人工審核互動 | 支援基礎串流，複雜互動卡片與分支較受限 | 需全數自行實作捲動鎖定、Markdown 穩定渲染 |
| 與後端 AI 框架整合度 | 深度支援 Vercel AI SDK、LangGraph、自訂 API | 適合直接綁定單一 Python 腳本或模型推論 | 需自行處理 SSE 串流解析與狀態同步 |
| 最適合的台灣團隊場景 | 正式商業 SaaS、企業內部 AI 入口網站、側邊欄助理 | 資料科學團隊快速 Demo、內部一次性評測工具 | 具備極特殊非標準互動且人力充沛的大型產品 |

搞懂它的架構價值後，我們馬上透過實際指令，在 10 分鐘內建立一個能跑起來的現代化 AI 對話前端。

## 10 分鐘快速上手：在 Next.js 專案中初始化並串接串流後端

assistant-ui 提供極為省心的官方 CLI 工具，只要電腦已安裝 Node.js 18 以上版本，按照以下四個步驟就能在既有或全新的 Next.js（App Router）專案中完成整合：

1. 建立或進入你的 Next.js 專案並執行一鍵初始化： 若從零開始，可以直接執行官方鷹架指令 `npx assistant-ui@latest create my-ai-app`；若要加入既有專案，則在專案根目錄執行 `npx assistant-ui@latest init`。CLI 會自動幫你設定相依套件並生成乾淨的 Thread 對話元件。
2. 安裝對應的後端串流套件（以最常見的 Vercel AI SDK 為例）： 執行 `npm install @assistant-ui/react @assistant-ui/react-ai-sdk ai @ai-sdk/openai`（若後端改接本地 Ollama、Anthropic 或 Gemini，只需替換對應的 Provider 套件即可，前端元件完全不用動）。
3. 在前端頁面掛載 Runtime 與對話視窗元件： 透過 `useChatRuntime` 指向你的 `/api/chat` 端點，再包上一層 `AssistantRuntimeProvider`，幾行程式碼就能呈現完整支援串流、複製程式碼與自動捲動的對話介面：
```tsx
"use client";

import { AssistantRuntimeProvider } from "@assistant-ui/react";
import { useChatRuntime } from "@assistant-ui/react-ai-sdk";
import { Thread } from "@/components/assistant-ui/thread";

export default function ChatPage() {
  const runtime = useChatRuntime({
    api: "/api/chat",
  });

  return (
    <AssistantRuntimeProvider runtime={runtime}>
      <main className="h-dvh w-full max-w-4xl mx-auto p-4">
        <Thread />
      </main>
    </AssistantRuntimeProvider>
  );
}
```
4. 建立對應的後端串流路由 `app/api/chat/route.ts`： 在 API 路由中呼叫 `streamText()` 回傳資料流（`result.toDataStreamResponse()`），同時可在此處掛載工具定義（Tools）或串接企業內部的 RAG 檢索 API。存檔後啟動 `npm run dev`，打開瀏覽器就能立刻體驗如原生商業產品般流暢的 AI 對話視窗。

## 進階實戰核心：用 Generative UI 打造工具呼叫卡片與人工審核按鈕

讓 assistant-ui 真正甩開一般聊天框套件的關鍵功能，就是將後端的「工具呼叫（Tool Calling）」轉譯為互動式 React 介面。這在串接 MCP 工具或企業內部 ERP、CRM 查詢時特別好用。

你可以利用 `makeAssistantToolUI` 針對特定工具名稱註冊專屬元件。假設你的 AI 助理有一個 `send_customer_email` 工具，你絕不希望模型沒經過主管同意就直接把信寄給客戶。透過 assistant-ui 的人機協作模式，前端會先攔截這個工具呼叫，在對話流中渲染出一張包含「收件者、主旨、信件草稿」的預覽卡片，底下附上「核准寄出」與「取消修改」兩個按鈕。

只有當使用者點擊按鈕、透過 `addResult({ approved: true })` 回傳確認結果後，執行流才會把結果送回後端模型並真正執行寄信動作。這套機制大幅降低了企業導入自主 AI 代理的資安與作業風險，也讓非技術背景的業務與客服人員敢於在日常工作中使用 AI 協助處理真實單據。

此外，對於需要將 AI 助理內嵌進既有系統（例如電商後台、財務報表系統或文件編輯器）的產品，assistant-ui 還提供 `AssistantModal` 浮動視窗元件與上下文感知勾子（`useAssistantInstructions`、`makeAssistantReadable`）。只要幾行宣告，就能讓右下角彈出的 AI 小幫手即時「看見」使用者目前正在瀏覽的表格數據或表單欄位，真正做到與既有業務系統合而為一。

在實務開發 Generative UI 卡片時，有兩個工程細節能讓使用者體驗瞬間拉開差距。第一是妥善處理工具執行的三種狀態：等待中（Running）、成功回傳（Complete）與執行失敗（Error）。當後端正在查詢 ERP 資料庫或等待外部 MCP 伺服器回應時，透過卡片元件直接渲染骨架屏（Skeleton）與即時進度提示，能大幅減輕使用者的等待焦慮；若發生 API 逾時或權限不足，卡片也能就地呈現「重試查詢」按鈕，而不是整段對話報錯崩潰。第二是善用型別驗證工具（如 Zod）在前後端共享工具參數定義，確保大模型傳進 React 元件的資料結構經過嚴格檢驗，就算模型偶爾漏填某個欄位，元件也能優雅顯示預設值而不致觸發前端白畫面當機。

## 企業級架構整合指南：串接本地大模型、LangGraph 與多輪記憶保存

台灣許多重視資料主權的金融、製造與醫療團隊，後端並不會把機密資料送給公有雲 API，而是自架 Ollama、vLLM 搭配 Python LangGraph 或企業級 RAG 引擎。在這種異質架構下導入 assistant-ui，有三個實戰設計重點需要提前規劃。

第一是 **選擇正確的 Runtime 轉接模式** 。若後端是以 Python FastAPI 撰寫的自訂 SSE 串流端點，或是標準 OpenAI 相容介面（如 vLLM／Ollama 的 `/v1/chat/completions`），建議在 Next.js 中間層透過 Vercel AI SDK 的 OpenAI Compatible Provider 轉發，或直接使用 assistant-ui 提供的 `useExternalStoreRuntime` 與 `useLocalRuntime`，如此就能保有完整型別安全，同時隱藏內部模型伺服器的真實位址與認證金鑰。

第二是 **持久化儲存對話歷史（Thread Persistence）** 。預設的開發範例只把對話放在瀏覽器記憶體裡，重新整理頁面紀錄就會消失。正式上線時，應搭配資料庫（如 PostgreSQL、Supabase 或公司既有 SQL 伺服器）實作 `ThreadList` 與歷史訊息載入介面，讓員工像使用 ChatGPT 左側清單一樣，隨時切換上週討論過的專案紀錄、重新命名或歸檔對話。

第三是 **效能與安全性把關** 。由於對話視窗常會渲染大模型產出的 Markdown、HTML 表格甚至 Mermaid 流程圖，務必使用 assistant-ui 推薦的安全 Markdown 解析管線（如 `remark-gfm` 搭配嚴格過濾原始 HTML 標籤），防止惡意提示詞注入引發跨站腳本攻擊（XSS）。同時針對長達數百輪的超長對話，建議結合虛擬捲動或訊息分頁載入，維持低階辦公電腦瀏覽器的順暢度。

| 企業整合情境 | 推薦 Runtime 接法 | 關鍵搭配組件 | 實務效益 |
| --- | --- | --- | --- |
| Next.js 全端＋雲端／地端 OpenAI 相容 API | `@assistant-ui/react-ai-sdk` | `Thread`＋`makeAssistantToolUI` | 開發速度最快，完整支援串流與工具卡片 |
| Python LangGraph 複雜多代理後端 | `@assistant-ui/react-langgraph` | 狀態同步＋人工審核卡點元件 | 原生對接圖狀態中斷（Interrupt）與恢復機制 |
| 既有公司內部系統加掛浮動 AI 助理 | `AssistantModal`＋外部狀態同步 | `makeAssistantReadable` 上下文注入 | 不改動原系統主版面，讓 AI 看懂當前頁面資料 |

## 台灣前端與全端開發者的導入建議：從內部工具到商業 SaaS

把 assistant-ui 納入技術堆疊的最大好處，是讓團隊把寶貴的工程資源重新聚焦在「真正創造差異化的領域知識與資料管線」上，而不是花三週跟瀏覽器捲軸和 Markdown 斷行搏鬥。

如果你是正在幫公司打造內部知識庫問答系統的工程師，今天就可以用官方 CLI 在半小時內把前端殼子立起來，接上後端 RAG 引擎與來源引用卡片，讓老闆與各部門主管在下午就能看到接近商業級水準的成品介面。如果你是獨立開發者或新創團隊，MIT 授權搭配高度模組化的元件設計，更能讓你毫無後顧之憂地快速迭代商業產品，把競爭對手遠遠甩在後頭。

從導入時程與團隊協作角度來看，建議台灣軟體團隊採用「分層漸進整合」策略來降低風險。第一週先以預設的 `Thread` 元件與 Vercel AI SDK 快速打通公司內部的純文字與檔案上傳問答，收集業務與客服同仁的真實回饋；第二週開始針對最高頻的三個內部查詢需求（例如訂單進度、庫存水位與報表匯出），撰寫專屬的 Generative UI 互動卡片與人工核准按鈕，讓介面從「聊天機器人」升級為「可操作的工作台」；第三週再補上資料庫歷史紀錄同步、角色權限控管與企業單一登入（SSO）整合。透過這套節奏，即便只有一到兩名前端工程師的小型團隊，也能在一個月內交付出兼具美感、安全與高擴充性的正式級 AI 應用，徹底告別過去前端進度永遠卡死整個 AI 專案的窘境。

## 延伸閱讀

- [SciPhi-AI R2R 是什麼？開源企業級 Agentic RAG 引擎實戰教學：多模態解析與混合檢索如何完勝傳統向量資料庫](https://www.aiposthub.com/sciphi-r2r-open-source-agentic-rag-guide-20261129/)
- [Transformers.js 是什麼？破 1.4 萬星 Hugging Face 瀏覽器原生 AI 神器教學：靠 WebGPU 免後端伺服器、直接在網頁跑本地模型](https://www.aiposthub.com/transformers-js-browser-local-ai-webgpu-guide-20261128/)
- [vLLM vs SGLang vs Ollama 怎麼選？2026 三大開源大模型推論引擎終極比較：單機開發、高併發吞吐與前綴快取實戰選型指南](https://www.aiposthub.com/vllm-vs-sglang-vs-ollama-local-llm-inference-comparison-20261128/)

## 常見問題（FAQ）

### Q1：assistant-ui 一定要搭配 Next.js 或 Vercel AI SDK 才能用嗎？

不需要。雖然它與 Next.js 及 Vercel AI SDK 的開箱整合最為順手，但核心架構完全支援純 React（如 Vite 專案）與其他後端框架，包括 Python LangGraph、FastAPI 自訂串流，以及完全在前端運作的本地 Runtime。

### Q2：如果後端用的是公司本地部署的 Ollama 或 vLLM，可以用 assistant-ui 當前端嗎？

完全可以。Ollama 與 vLLM 皆提供標準的 OpenAI 相容 API 端點，你只需在後端路由中將模型位址指向公司區網內的本地推論伺服器，前端的 assistant-ui 元件無需修改任何介面程式碼就能流暢呈現串流回覆與工具呼叫。

### Q3：assistant-ui 是完全免費的嗎？拿來做商業付費軟體需要授權費嗎？

核心元件庫採用寬鬆的 MIT 開源授權，個人開發者與企業皆可免費使用、修改並部署於商業付費 SaaS 產品中。官方雖另提供雲端託管對話歷史儲存等加值服務，但所有前端核心框架與自建後端整合皆無需付費。

### Q4：它跟直接用 Gradio 或 Open WebUI 有什麼不同？

Gradio 適合資料科學家快速產出原型展示，Open WebUI 則是功能完整的開箱即用獨立聊天平台；而 assistant-ui 是「可嵌入你自己產品的前端元件庫」，當你需要把 AI 對話、專屬業務表單卡片與公司品牌設計系統深度融合進自家網站或 App 時，assistant-ui 才是最合適的選擇。

### Q5：專案沒有用 Tailwind CSS 或 shadcn/ui，還能使用 assistant-ui 嗎？

可以。assistant-ui 底層提供完全無樣式的 Headless Primitives 元件，即使你的專案採用 CSS Modules、Styled Components 或 MUI 等其他樣式系統，依然可以直接呼叫它的核心原語取得串流、分支與工具狀態管理能力，再套上自家原本的 CSS 樣式。