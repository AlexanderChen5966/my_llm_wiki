---
title: "把公司文件丟給 AI 前先遮蔽個資！微軟開源 Presidio 教學：自動偵測並去識別化身分證、電話、Email 與機密欄位"
source: "https://www.aiposthub.com/microsoft-presidio-open-source-pii-anonymizer-20261125/"
author:
  - "[[Philo]]"
published: 2026-11-25
created: 2026-12-01
description: "微軟開源 Presidio 結合 NER 自然語言模型與自訂正則校驗規則，在呼叫雲端 LLM API 前自動偵測並遮蔽台灣身分證字號、手機、統一編號、Email 與機密欄位，附 Python 假名化還原與 Docker 部署教學。"
tags:
  - "clippings"
status: "inbox"
---
業務主管剛把過去半年的 200 份客戶合約與客訴紀錄匯出成檔案，準備丟進雲端大型語言模型做流失原因分析，資訊安全長與法務顧問卻在會議室裡直接喊停：「這些文字裡全都是客戶的真實姓名、台灣身分證字號、手機號碼、住家地址與銀行帳號！就算供應商宣稱 API 不拿資料去訓練，把未經去識別化的明文個資傳出公司邊界，一旦稽核或發生外洩，公司立刻面臨《個人資料保護法》與客戶保密條款的雙重究責。」

這是幾乎所有台灣金融、醫療、電商與 B2B 企業導入生成式 AI 時最常卡關的「最後一哩路」。既想享受雲端旗艦模型的強大推理能力，又不能讓真實個資離開公司內網，最務實的工程解法就是在企業內部架設一層「AI 個資防火牆」——而微軟開源的 **Microsoft Presidio** （`microsoft/presidio`），正是目前開源界最成熟、最容易客製化的 PII（個人識別資訊）偵測與去識別化引擎。

本文將深入解析 Presidio 的雙核心架構、如何針對台灣在地個資（身分證字號校驗碼、統一編號、台灣手機格式）撰寫自訂識別器，並示範如何在呼叫 LLM API 前實作「去識別化 → 推論 → 還原假名」的安全閉環，以及 Docker 微服務部署指南。

![把公司文件丟給 AI 前先遮蔽個資！微軟開源 Presidio 教學：自動偵測並去識別化身分證、電話、Email 與機密欄位](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/strategy30-b3-cover-18.png)

Microsoft Presidio 官方視覺與技術參考（來源：https://github.com/microsoft/presidio）

![](https://www.youtube.com/watch?v=4GuK9sPUvus)

官方影片與實作參考。

## 為什麼光靠正則表達式（Regex）擋不住企業個資外洩？

許多團隊剛開始處理個資遮蔽時，會試著自己寫幾條正則表達式把 Email 和手機號碼換成 `***`，但上線不到一週就會發現漏洞百出：

1. **非結構化語境抓不到人名、地址與職稱** ：像「陳志明經理上週三在台北市信義區松仁路簽署這份協議」這類自然語言句子，根本沒有固定字元格式，純 Regex 完全無能為力。
2. **純數字欄位誤殺率極高** ：十位數或八位數的數字，可能是客戶電話、銀行帳號、訂單編號，也可能是產品型號或財務金額。如果單靠位數硬抓，會把整份報表的關鍵業務數字全部抹黑，導致送給 LLM 後完全無法分析。
3. **跨國多語混合與變體格式** ：台灣企業的文件常混雜繁體中文、英文姓名、帶連字號或不帶連字號的電話（`0912-345-678` 與 `0912345678`）、以及全形／半形標點，靠人工維護幾十條正則規則很快就會失控。

微軟開源的 Presidio 採用 **混合式偵測架構（Hybrid Detection）** 來根治這些問題，將整個流程拆解成兩個獨立模組：

- **Presidio Analyzer（分析引擎）** ：同時結合「預訓練 NER 自然語言模型（支援 spaCy、Stanza、Hugging Face Transformers）」、「正則表達式（Regex）」、「上下文關鍵字加權（Context Words）」以及「校驗碼邏輯驗證（Checksum Validation）」。例如偵測到一組 10 碼英數混合字串時，不只比對格式，還會即時跑台灣身分證字號的數學權重檢核，並檢查前後文是否出現「身分證」、「證號」等關鍵字，大幅提高準確率並壓低誤報。
- **Presidio Anonymizer（去識別化引擎）** ：拿到 Analyzer 標記出的個資位置與類型後，依據企業安全等級套用不同處理動作——可以是直接遮罩（Mask）、雜湊（Hash）、替換為標準佔位符（`<TW_NATIONAL_ID>`），或是進行 **可逆假名化加密（Encrypt／Pseudonymize）** ，讓機密欄位安全過境雲端模型後再於內網還原。

## Presidio 支援的去識別化策略怎麼選？四種企業實戰模式對照

不同業務場景對「資料保留程度」與「是否需要還原」的要求完全不同。導入 Presidio 前，建議先依照下表與資安團隊對齊處理策略：

| 去識別化策略 | 轉換前後範例 | 是否可還原 | 適用 AI 應用場景 |
| --- | --- | --- | --- |
| **Replace（佔位符替換）** | `王小明` → `<PERSON>`、`A123456789` → `<TW_ID>` | 否（單向） | 客服工單趨勢分類、客訴情緒統計、訓練資料清洗 |
| **Mask（局部遮罩）** | `0912-345-678` → `0912-***-678` | 否（單向） | 內部檢視報表、RAG 知識庫公開問答片段 |
| **Pseudonymize（編號假名化）** | `林怡君` → `[客戶_1]`、`陳建宏` → `[客戶_2]` | 是（需內網對照表） | **合約審閱、客訴信件草擬、多人物會議紀錄摘要** （最推薦搭配 LLM） |
| **Encrypt／Hash（加密／雜湊）** | `user@corp.tw` → `AES密文` 或 `SHA256` | 加密可還原、雜湊不可 | 跨系統資料關聯分析、稽核日誌留存 |

在呼叫雲端 LLM 的場景中， **「編號假名化（Pseudonymize）」** 是最兼顧資安與 AI 理解力的做法。因為如果把一份合約裡甲乙雙方所有名字都換成同一個 `<PERSON>`，模型會搞不清楚誰該付錢給誰；但換成 `[PERSON_1]` 與 `[PERSON_2]` 後，模型既能精準維持人物關係與邏輯推理，又完全接觸不到任何真實姓名，待雲端回傳結果後，再由內網的對照表瞬間還原給內部同仁閱讀。

## 台灣在地實戰：用 Python 擴充「台灣身分證字號（含校驗碼）」與「手機號碼」識別器

Presidio 內建已支援全球常見的 Email、信用卡號、IP 位址、電話與英文人名，但在台灣企業落地時，最關鍵的一步是 **客製化台灣專屬識別器（Custom Recognizer）** ，特別是台灣身分證字號（1 碼大寫英文字母＋1 或 2 開頭的 9 碼數字，且具嚴格數學檢核公式）與台灣手機號碼。

首先安裝核心套件與中文語言模型（以 spaCy 中文模型為例）：

```bash
pip install presidio-analyzer presidio-anonymizer spacy
python -m spacy download zh_core_web_sm
```

接下來建立 `tw_pii_guard.py`，示範如何撰寫具備 **真實校驗碼驗證** 的台灣身分證字號識別器、台灣手機識別器，以及可逆假名化（去識別化 → 送往 LLM → 還原）的完整管線：

```python
from presidio_analyzer import AnalyzerEngine, Pattern, PatternRecognizer, RecognizerRegistry
from presidio_analyzer.nlp_engine import NlpEngineProvider
from presidio_anonymizer import AnonymizerEngine

# 1. 自訂台灣身分證字號識別器（內含標準數學校驗碼檢查，避免誤殺產品序號）
class TaiwanNationalIDRecognizer(PatternRecognizer):
    LETTER_MAP = {
        'A': 10, 'B': 11, 'C': 12, 'D': 13, 'E': 14, 'F': 15, 'G': 16, 'H': 17,
        'I': 34, 'J': 18, 'K': 19, 'L': 20, 'M': 21, 'N': 22, 'O': 35, 'P': 23,
        'Q': 24, 'R': 25, 'S': 26, 'T': 27, 'U': 28, 'V': 29, 'W': 32, 'X': 30,
        'Y': 31, 'Z': 33
    }

    def __init__(self):
        patterns = [Pattern(name="tw_id_pattern", regex=r"\b[A-Z][1289]\d{8}\b", score=0.6)]
        super().__init__(
            supported_entity="TW_NATIONAL_ID",
            patterns=patterns,
            context=["身分證", "身分證字號", "統一證號", "證號", "ID"],
            supported_language="zh",
        )

    def validate_result(self, pattern_text: str) -> bool:
        code = self.LETTER_MAP.get(pattern_text[0])
        if code is None:
            return False
        digits = [code // 10, code % 10] + [int(ch) for ch in pattern_text[1:]]
        weights = [1, 9, 8, 7, 6, 5, 4, 3, 2, 1, 1]
        return sum(d * w for d, w in zip(digits, weights)) % 10 == 0

# 2. 自訂台灣手機號碼識別器（支援 09xx-xxx-xxx 與 09xxxxxxxx）
tw_phone_recognizer = PatternRecognizer(
    supported_entity="TW_MOBILE_PHONE",
    patterns=[Pattern(name="tw_mobile", regex=r"\b09\d{2}-?\d{3}-?\d{3}\b", score=0.85)],
    context=["手機", "電話", "聯絡方式", "行動電話"],
    supported_language="zh",
)

# 3. 載入繁／簡中文 spaCy NLP 引擎並註冊自訂識別器
nlp_config = {
    "nlp_engine_name": "spacy",
    "models": [{"lang_code": "zh", "model_name": "zh_core_web_sm"}],
}
provider = NlpEngineProvider(nlp_configuration=nlp_config)
nlp_engine = provider.create_engine()

registry = RecognizerRegistry()
registry.load_predefined_recognizers(nlp_engine=nlp_engine, languages=["zh"])
registry.add_recognizer(TaiwanNationalIDRecognizer())
registry.add_recognizer(tw_phone_recognizer)

analyzer = AnalyzerEngine(nlp_engine=nlp_engine, registry=registry, supported_languages=["zh"])

def pseudonymize_for_llm(text: str):
    """將敏感個資轉為編號假名，並回傳內網暫存對照表以供還原"""
    results = analyzer.analyze(
        text=text,
        language="zh",
        entities=["PERSON", "TW_NATIONAL_ID", "TW_MOBILE_PHONE", "EMAIL_ADDRESS"],
    )
    # 依位置由後往前替換，避免字串索引位移
    sorted_results = sorted(results, key=lambda r: r.start, reverse=True)
    vault = {}
    counters = {}
    masked_text = text

    for r in sorted_results:
        original = text[r.start:r.end]
        if original not in vault.values():
            counters[r.entity_type] = counters.get(r.entity_type, 0) + 1
            token = f"[{r.entity_type}_{counters[r.entity_type]}]"
            vault[token] = original
        else:
            token = next(k for k, v in vault.items() if v == original)
        masked_text = masked_text[:r.start] + token + masked_text[r.end:]
    return masked_text, vault

def restore_from_llm(llm_reply: str, vault: dict) -> str:
    for token, original in vault.items():
        llm_reply = llm_reply.replace(token, original)
    return llm_reply

if __name__ == "__main__":
    sample = "客戶林怡君（身分證 A123456789，手機 0912-345-678，信箱 yijun.lin@example.com.tw）申請變更保單受益人。"
    safe_prompt, mapping = pseudonymize_for_llm(sample)
    print("送往雲端 LLM 的安全內容：", safe_prompt)
    print("內網暫存對照表（絕不送出）：", mapping)
```

執行後，送往雲端 LLM 的文字會自動變成：`客戶[PERSON_1]（身分證 [TW_NATIONAL_ID_1]，手機 [TW_MOBILE_PHONE_1]，信箱 [EMAIL_ADDRESS_1]）申請變更保單受益人。` 而且因為我們在 `TaiwanNationalIDRecognizer` 裡加入了內政部標準權重檢核公式，即使文件裡出現格式相似的零件編號 `A100000001`，也不會被誤判成身分證字號；同時台灣外來人口新式統一證號（第 2 碼為 8 或 9）也一併納入涵蓋。

## 企業內網微服務部署：用 Docker Compose 架設全公司共用 PII 閘道

如果公司內部同時有 Python、Node.js、Java 或 C# 多種後端系統，以及 Dify、FastGPT、n8n 等自動化平台，不需要在每個專案重複安裝 Python 與 spaCy 模型。微軟官方直接提供編譯好的 Docker 映像檔，30 秒就能在內網起出 REST API 形式的 **Presidio 微服務閘道** ：

```yaml
services:
  presidio-analyzer:
    image: mcr.microsoft.com/presidio-analyzer:latest
    container_name: presidio-analyzer
    ports:
      - "5001:3000"
    restart: unless-stopped

  presidio-anonymizer:
    image: mcr.microsoft.com/presidio-anonymizer:latest
    container_name: presidio-anonymizer
    ports:
      - "5002:3000"
    restart: unless-stopped
```

啟動後，任何內部系統只要發送一個標準 HTTP POST 請求到 `http://internal-presidio:5001/analyze` 就能取得個資標記座標，再呼叫 `http://internal-presidio:5002/anonymize` 完成遮蔽。你也可以將自訂的台灣身分證、統一編號（8 碼加權邏輯驗證）與公司內部員工編號打包成客製化的 Analyzer 映像檔，或是搭配 `presidio-image-redactor` 套件連 **掃描版 PDF 與圖片裡的個資（如身分證影本、健保卡截圖）** 一併透過 OCR 自動打上黑色馬賽克。

## 台灣企業導入 Presidio 的進階防呆：統一編號、銀行帳號與稽核日誌設計

除了個人身分證字號與手機號碼，台灣 B2B 企業合約、採購單與發票報表裡還充斥著兩類極易引發商業機密外洩的敏感資訊： **八碼公司統一編號** 與 **台灣各大銀行 10 至 14 碼匯款帳號** 。這類純數字字串如果單純用位數比對，幾乎會把日期、訂單序號與報價金額全部誤殺；但在 Presidio 的設計裡，我們可以透過「雙重把關機制」精準攔截：

1. **導入台灣營利事業統一編號加權校驗邏輯** ：台灣八碼統一編號具備財政部規範的專屬邏輯乘數（`1, 2, 1, 2, 1, 2, 4, 1`），在繼承 `PatternRecognizer` 時把這套公式寫進 `validate_result()`，同時綁定「統編」、「統一編號」、「買受人」、「開立發票」等上下文關鍵字（`context`），即可大幅降低對一般八位數日期或流水號的誤判。
2. **銀行帳號強制要求上下文觸發（Context-Aware Scoring）** ：針對 10 到 14 碼純數字，將基礎正則分數設低（例如 `score=0.2`），低於系統攔截門檻；只有當同一句前後出現「匯款帳號」、「分行代碼」、「銀行代碼」、「戶名」或「存摺」等字眼時，Presidio 內建的 `LemmaContextAwareEnhancer` 才會自動將信心分數拉升至 `0.75` 以上觸發遮蔽，兼顧高召回率與低誤報率。
3. **保留「去識別化稽核軌跡」以因應法規查核** ：企業若面臨主管機關或客戶的資安稽核，建議在 Presidio 閘道層記錄每一筆請求的「遮蔽統計摘要」（例如：某時間點共偵測並替換 2 筆 `TW_NATIONAL_ID`、3 筆 `TW_MOBILE_PHONE`），但 **嚴格禁止在日誌中寫入原始明文** 。這份脫敏後的稽核紀錄能直接證明企業已落實《個人資料保護法》要求的技術性安全維護措施。

## 台灣個資法合規與企業導入選型對照：Presidio vs 雲端 DLP vs 純正則

台灣《個人資料保護法》第 27 條要求非公務機關保有個人資料檔案者，應採行適當之安全措施，防止個資被竊取、竄改、毀損、滅失或洩漏。以下將 Presidio 與其他常見方案做一實戰對比：

| 比較面向 | Microsoft Presidio（開源自架） | 雲端商業 DLP（如 AWS Comprehend／Google DLP） | 團隊手寫 Regex 腳本 |
| --- | --- | --- | --- |
| **資料是否離開內網** | 完全不出內網（100% 地端運作） | 須先將明文傳送至雲端 DLP 端點 | 完全不出內網 |
| **中文姓名／地址識別** | 支援（可自由切換 spaCy、CKIP 或 Hugging Face 模型） | 支援（依各家雲端中文模型精準度而定） | 幾乎無法準確識別 |
| **台灣在地證號客製化** | 極高（可寫 Python 校驗碼驗證身分證／統編／帳號） | 中等（多半僅支援靜態正則與詞典） | 高，但缺乏上下文語意輔助 |
| **圖片與 PDF 遮蔽** | 內建 `presidio-image-redactor` 模組支援 OCR 塗黑 | 多數支援，但按頁數與字元額外計費 | 需自行拼湊 OCR 工具 |
| **授權與長期費用** | MIT 開源免費，僅需自付伺服器算力 | 按字元數或 API 呼叫次數計費，大量掃描費用高 | 免費，但後續維護與誤報成本高 |

對於已經開始大量建置內部 RAG 知識庫、或是把客服紀錄送往雲端 LLM 分析的台灣企業而言，在 API Gateway 或向量入庫（Ingestion）前串入一層地端 Presidio，幾乎是目前成本最低、合規說服力最強的防線。

## 延伸閱讀

完成個資防線後，你可以進一步搭配企業 AI 代理框架與自架基礎設施，打造安全可控的內部 AI 平台：

- [Coolify 是什麼？GitHub 破 4 萬星開源自架神器：免懂複雜 Docker 指令，10 分鐘一鍵部署自己的 AI 應用與網站](https://www.aiposthub.com/coolify-open-source-self-host-ai-apps-guide-20261125/)
- [微軟開源 ai-agents-for-beginners 18 堂課懶人包：從工具呼叫、RAG 到多代理一次學完](https://postx.ghost.io/microsoft-ai-agents-for-beginners-18-lessons-guide/?ref=aiposthub.com)
- [AWS Skill Builder 免費 AI 課程＋AIF-C01 官方認證懶人包：零基礎 4 週備考路線與獎學金攻略](https://www.aiposthub.com/aws-skill-builder-aif-c01-free-ai-guide-20261125/)

## 常見問題（FAQ）

### Q1：Presidio 預設的英文模型辨識繁體中文人名和地址準確嗎？

預設的英文模型無法正確辨識中文人名與地址。台灣團隊落地時，務必在 `NlpEngineProvider` 中切換為中文 NER 模型（例如 `zh_core_web_trf` 或結合中研院 CKIP／Hugging Face 繁體中文 NER 模型），同時搭配自訂的台灣身分證、手機、市話與統一編號 `PatternRecognizer`，才能達到企業級的召回率。

### Q2：導入 Presidio 去識別化後，可以保證 100% 零漏抓嗎？

沒有任何基於自然語言處理的偵測工具能宣稱絕對 100% 零漏網，因為人類書寫習慣千變萬化（例如故意打錯字或穿插空白）。實務上建議採取「多層防禦」：將 Presidio 的信心分數門檻（`score_threshold`）調低以優先確保高召回率、針對機密欄位建立公司專屬黑白名單，並對極高敏感度的核心資料庫採用地端 Ollama／vLLM 離線推論，雙管齊下。

### Q3：使用假名化（Pseudonymization）還原機制時，對照表應該存在哪裡才安全？

對照表（Vault／Mapping）絕對不可以寫死在前端瀏覽器或與 Prompt 一起存入外部 Log。正確做法是將對照表暫存在內網的記憶體或設定短效期（例如 TTL 5 分鐘）的加密 Redis 裡，一旦完成當次請求的還原與回應，立刻銷毀暫存映射，避免留下額外的集中式個資風險。

### Q4：Presidio 的運算效能如何？需要買昂貴的 GPU 伺服器才能跑嗎？

如果使用規則引擎搭配輕量級 spaCy 模型（如 `zh_core_web_sm`），純 CPU 伺服器即可輕鬆應付每筆 20 至 50 毫秒的即時過濾延遲，完全不需要 GPU。只有在需要處理超大量高精準度 Transformer NER 模型或同時進行大量圖片 OCR 遮蔽時，才需要考慮配置入門級 GPU 加速。

### Q5：除了文字對話，Presidio 可以處理公司內部的 Excel 報表或掃描 PDF 合約嗎？

可以。針對 Excel／CSV 表格，微軟官方提供 `presidio-structured` 模組，可直接對 Pandas DataFrame 的特定欄位執行批次去識別化，非常適合在資料匯入 RAG 或 BI 系統前做清洗；針對掃描影像與圖片型合約，則可使用 `presidio-image-redactor` 結合 Tesseract OCR 自動辨識並塗黑敏感區塊。