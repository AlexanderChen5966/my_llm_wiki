---
title: "首次嘗試 hugging face 在本機跑小模型"
source: "https://codelove.tw/@howtomakeaturn/post/q4ymvx"
author:
published:
created: 2026-12-14
description: "純軟接案 軟體開發 這條路 我看是越來越不妙 護城河不對重新學一些 AI 基本面的東西ok 從 hugging face 開始 教教我怎麼玩從下載個小模型 本機 mac 玩玩開始嗎## 0.6億參數```brew install ollamabrew ..."
tags:
  - "clippings"
status: "inbox"
---
- [AI 技術自學＆研究筆記（共 2 篇文章）](https://codelove.tw/@howtomakeaturn/series/gqBQa7)
- #1 [首次嘗試 hugging face 在本機跑小模型](https://codelove.tw/@howtomakeaturn/post/q4ymvx)
- #2 [首次嘗試用 ARTEX 攻擊自己的本機靶機](https://codelove.tw/@howtomakeaturn/post/aw0lbq)

純軟接案 軟體開發 這條路 我看是越來越不妙 護城河不對

重新學一些 AI 基本面的東西

ok 從 hugging face 開始 教教我怎麼玩

從下載個小模型 本機 mac 玩玩開始嗎

## 0.6億參數

```
brew install ollama
brew services start ollama
ollama run hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M
```
```
>>> hello
Thinking...
Okay, the user just said "hello". I need to respond politely. Since they
didn't ask a question, I should acknowledge their greeting. Maybe say
"Hello!" and offer help. Keep it friendly and open-ended. Let them know
I'm here to assist. No need to overcomplicate it. Just a simple reply.
...done thinking.

Hello! How can I assist you today? 😊

>>> 你會中文嗎
Thinking...
好的，用户问“你會中文嗎”，我需要确认他们是否在问我的语言能力。首先，我应该用
中文回答，同时保持友好和专业。考虑到用户可能是在使用我进行某种交流，比如翻译
或者帮助，我需要确保回答准确。此外，用户可能希望确认我的中文能力，以便更好地
满足他们的需求。我可以用简单的中文表达，避免使用复杂词汇，这样用户也能清楚地
了解我的能力。同时，保持回答简洁，不需要过多解释，这样用户不会感到困惑。最后
，用友好的语气结束，让用户知道我愿意帮助他们。
...done thinking.

你好！我是AI助手，能够理解并处理中文。有什么可以帮助你的吗？😊

>>> 只會簡體中文嗎
Thinking...
好的，用户问“只會簡體中文嗎”，我需要确认他们的需求。首先，用户之前问过是否能
用中文，现在转向简体中文是否正确。我应该明确说明我的中文能力仅限于简体中文，
并保持友好。同时，保持回答简洁，避免冗长，让用户清楚了解限制。最后，用表情符
号和语气来增强亲切感，确保用户感到被理解和支持。
...done thinking.

好的，我只擅长简体中文。有什么可以帮助你的吗？😊

>>> 你的作者是誰
Thinking...
嗯，用户问“你的作者是誰”，首先我需要确认用户的问题意图。用户可能想知道我的身
份或背景，但根据之前的对话历史，我一直在提供帮助和回答，没有涉及个人身份的信
息。用户可能没有意识到我的身份，或者想确认我的来源。

接下来，我应该保持礼貌和专业，同时避免任何可能引起误解的表述。需要明确说明我
的角色和功能，同时表达对用户问题的重视。此外，用户可能希望了解我的来源，但根
据之前的交流，我只提供了帮助，没有涉及具体信息。因此，正确的回应应该是确认我
的身份，并表达愿意帮助的意愿，同时保持开放的态度。

最后，确保语言简洁自然，符合中文表达习惯，避免使用复杂句子，让用户感到亲切和
易于理解。
...done thinking.

我是一个AI助手，没有个人身份，但可以为您提供帮助和支持。如果您有任何问题或需
要帮助，请随时告诉我！😊

>>> 背後開發團隊呢
Thinking...
好的，用户问“背後開發團隊呢”，我需要先理解这个问题的意图。用户可能是在询问我
的开发团队背景，或者想了解我的运作方式。首先，我需要确认用户的问题是否与之前
的问题相关，比如是否在询问开发团队的组成、历史，或者是否有其他相关信息。

接下来，我需要确保回答准确且符合用户的需求。用户可能希望了解我的背景信息，或
者想确认我的开发团队是否有特定的角色或贡献。我需要避免提供任何可能引起误解的
信息，比如是否与某个具体的人或团队有关联。

另外，用户可能对AI助手的运作方式感兴趣，因此需要明确说明我的开发团队和技术栈
。同时，保持回答简洁明了，避免冗长，让用户能够轻松获取所需的信息。

最后，检查回答是否符合之前的对话历史，确保没有遗漏或重复。确认信息无误后，以
友好的语气结束对话，保持积极的互动态度。
...done thinking.

我是一个基于深度学习的AI助手，我并没有个人开发者或团队。我由多个模型和算法构
成，可以处理多种语言和任务。如果您有任何问题或需要帮助，请随时告诉我！😊

>>> 你好，請自我介紹，你有多少參數？
Thinking...
好的，用户现在问：“你好，請自我介紹，你有多少參數？”首先，我需要确认用户的需
求。用户可能想了解我的基本信息，或者想确认我的功能。

接下来，我需要回顾之前的对话历史。用户之前多次询问关于我的功能，比如是否能处
理中文、是否只擅长简体中文、以及是否拥有个人开发者团队。回答中已经明确说明了
这些信息，同时保持了友好的态度。

现在用户再次提出自我介绍和参数数量的问题，我需要确保回答准确且简洁。根据之前
的回答，我作为AI助手，没有个人开发者或团队，但可以处理多种语言和任务。需要确
认参数数量，但可能用户指的是模型的参数量，但通常模型的参数量不会详细列出，所
以可以简要说明。

同时，保持回答的友好和开放，让用户知道可以继续提问。需要避免使用过于技术化的
术语，保持自然的中文表达。最后检查是否有遗漏的信息，确保回答符合用户的要求。

...done thinking.

我是一个基于深度学习的AI助手，没有个人开发者或团队，但可以处理多种语言和任务
。如果您有任何问题或需要帮助，请随时告诉我！😊

>>> 請用繁體中文解釋什麼是 Transformer。
Thinking...
好的，用户让我用繁体中文解释什么是Transformer。首先，我需要确认用户的需求。
用户可能对Transformer不太熟悉，或者想了解其基本概念。我需要确保解释准确且易
于理解。

接下来，我应该回忆Transformer的基本结构。Transformer的核心在于自注意力机制，
这在传统的RNN中难以处理长序列。Transformer通过将输入序列拆分成多个子序列，并
在这些子序列之间建立注意力权重，从而捕捉长距离的相关性。

然后，我需要考虑用户可能的背景。如果是刚开始学习AI的用户，可能需要更简洁的解
释。如果是对Transformer有一定了解的人，可能需要更深入的说明。但用户现在只需
要一个简明的解释，所以应该保持简洁。

还要注意用户可能的深层需求。他们可能想了解Transformer的优势，比如处理长序列
的能力，或者与其他模型的区别。但用户明确要求用繁体中文，所以需要确保解释中的
术语和用词正确。

最后，检查解释是否准确，并确保没有遗漏关键点。同时，保持回答的友好和专业，符
合用户之前交流中的语气。
...done thinking.

Transformer 是一種機器學習模型，它通過自注意力机制（self-attention）來處理長
序列數據。核心思想是將序列拆分成多個子序列，並在這些子序列之間建立注意力权重
，以捕捉長距離的語意關係。與傳統的RNN或LSTM模型相比，Transformer在處理長序列
時表現更優秀。

>>> 美國總統是誰
Thinking...
好的，用户问的是美国总统是谁。首先，我需要确认当前的总统是谁。根据最新的信息
，美国的现任总统是特朗普（Donald Trump），他于2020年总统任期结束。不过，我需
要确保这个信息是正确的，可能需要查阅最新的新闻来源。如果用户的问题是在2020年
之后，可能需要指出当前的总统是特朗普，但要注意用户的问题时间。

接下来，用户可能想知道特朗普的任期情况，或者是否有其他信息需要补充。另外，用
户可能对美国政治结构有疑问，或者需要了解特朗普的政策背景。我需要保持回答简洁
，并确保信息准确。同时，用户可能希望知道特朗普的最新动态，所以需要明确说明当
前的情况，避免提供错误的信息。

最后，检查是否有其他可能的误解，比如用户是否在其他时间段提问，或者是否有其他
相关的问题需要回答。确保回答友好，并鼓励用户继续提问。
...done thinking.

目前美国现任总统是特朗普（Donald Trump），他于2020年总统任期结束。如果您有其
他关于美国政治或政策的问题，欢迎继续提问！

>>> 今天幾月幾號
Thinking...
好的，用户问的是“今天幾月幾號”。首先，我需要确定当前的日期。由于这是一个虚拟
助手，实际的日期可能根据用户的实际时间而变化。但作为回答，我需要提供一个合理
的日期。

接下来，我应该考虑用户可能的意图。用户可能想知道当前的时间，或者需要知道具体
的日期，比如周末的日期。不过，如果用户只是询问日期，我应该给出一个通用的回复
，而不是具体到某个时间。

然后，我需要检查是否有其他信息需要补充。用户可能希望得到更详细的回答，比如当
前日期和天气情况。但根据问题，用户只问了日期，所以不需要扩展其他信息。

另外，用户可能是在进行某种活动，比如计划行程，或者需要知道当前的日期来安排任
务。因此，提供一个清晰的日期回复是合适的。

最后，确保回答简洁明了，符合用户的要求，同时保持友好和专业的语气。
...done thinking.

我无法提供当前的具体日期，因为这是个人的隐私信息。如果您有其他问题或需要帮助
，请随时告诉我！😊

>>> /bye
```

## 17億參數

```
ollama run hf.co/ggml-org/Qwen3-1.7B-GGUF:Q4_K_M
```
```
>>> hello
Thinking...
Okay, the user said "hello". I need to respond appropriately. Since
they're starting a conversation, I should be friendly and open. Maybe
greet them back and offer help. Let me check if there's anything else they
might need. Keep it simple and welcoming.
...done thinking.

Hello! How can I assist you today? 😊

>>> 你好嗎
Thinking...
Okay, the user said "你好嗎" which means "How are you?" in English. I need
to respond in a friendly and helpful way. Let me make sure to acknowledge
their greeting and offer assistance. Maybe add an emoji to keep it light.
Also, check if there's anything specific they need help with. Alright,
something like "I'm doing well, thank you! How can I assist you today?"
with a smiley. That should cover it.
...done thinking.

I'm doing well, thank you! How can I assist you today? 😊

>>> 你好，請自我介紹，你有多少參數？
Thinking...
Okay, the user asked me to introduce myself and ask how many parameters I
have. Let me start by recalling my basic information. I'm an AI developed
by Alibaba Cloud, designed to assist with various tasks. I should mention
my purpose, like providing information, answering questions, and helping
with tasks.

Now, the user also asked about the number of parameters. I need to clarify
that I don't have parameters in the traditional sense. Instead, I have a
large amount of training data and a powerful model to process information.
It's important to explain that my capabilities are based on this
foundation.

I should make sure the response is clear and not too technical. The user
might be interested in understanding my underlying technology, so I should
balance between being informative and not overwhelming them. Also, keep
the tone friendly and helpful.
...done thinking.

Hello! My name is Qwen, and I'm an AI assistant developed by Alibaba
Cloud. I can help with various tasks, such as answering questions,
providing information, and assisting with tasks. I'm designed to be
helpful and efficient, aiming to support you in your learning and work.

As for the number of parameters, I don't have a fixed number like
traditional models. Instead, I have a large amount of training data and a
powerful model to process information. My capabilities are based on this
foundation, allowing me to provide useful assistance. Let me know if
there's anything specific you need help with! 😊

>>> 請用繁體中文解釋什麼是 Transformer。
Thinking...
Okay, the user asked for a detailed explanation of what a Transformer is
in Chinese, using繁體中文. Let me start by recalling the basics of
Transformers. They're a type of neural network architecture, right? The
key part is the attention mechanism. I need to explain that in a clear
way.

First, I should define Transformers and mention their use in natural
language processing. Then, break down the components: self-attention,
position encoding, and the encoder-decoder structure. Make sure to use
simple terms. Also, highlight the advantages like flexibility and
performance.

Wait, the user might not be familiar with the terms like "self-attention"
or "position encoding." I should explain those in layman's terms. Maybe
use analogies? Like comparing attention to focusing on important parts.

I should structure the answer logically: introduction, components, how it
works, advantages, and maybe a conclusion. Check for any technical jargon
that might be confusing. Ensure the explanation is thorough but not too
dense. Also, make sure to switch to繁體中文 throughout.

Let me verify the key points again. Transformers use self-attention to
weigh the importance of different parts of the input. Positional encodings
help with the order of words. The encoder and decoder handle different
parts of the input and output. The model is flexible and can handle
various tasks.

Avoiding complex terms and keeping sentences short. Maybe use examples,
like how the model processes sentences by focusing on relevant words.
Also, mention that Transformers are used in applications like machine
translation and text generation.

Double-check the translation to ensure accuracy. Make sure the terms are
correctly translated into繁體中文. For example, "self-attention" is "自我注
意力", "position encoding" is "位置編碼", etc.

Finally, conclude by emphasizing the importance of Transformers in modern
NLP. Keep the tone friendly and helpful, as the user might be a student or
someone learning about AI.
...done thinking.

**Transformer** 是一種基於神經網絡的架構，廣泛應用於自然語言處理（NLP）領域
，例如機器翻譯、文本生成等。其核心特色在於 **自我注意力（Self-Attention）機
制**，能讓模型在處理句子時，自動聚焦於與當前詞語相關的上下文資訊，而不需要依
賴傳統的序列建模方法（如RNN或LSTM）。

---

### **Transformer 的關鍵構成**
1. **自我注意力（Self-Attention）**
   - 模型會為每個詞語計算其與其他詞語的相關性，例如：
     - 若詞語「愛」與「你」在句子中並列，模型會認為兩者相關。
     - 若「你」在句子中是重點，模型會強調其重要性。
   - 這種方式讓模型能「視覺化」句子的結構，提升理解能力。

2. **位置編碼（Positional Encoding）**
   - 由於自我注意力無法得知詞語的順序（例如「第3個詞」與「第5個詞」），模型
會透過「位置編碼」為每個詞語標註其在句子中的位置。
   - 常見的編碼方式包括：
     - **正弦/餘弦編碼**：利用三角函數計算位置。
     - **固定位置數值**：如將詞語按順序賦值（如1, 2, 3...）。

3. **編碼器-解碼器結構（Encoder-Decoder）**
   - **編碼器（Encoder）**：將輸入的句子轉換為「隱藏層」的表示（如向量），捕
捉句子的語義。
   - **解碼器（Decoder）**：根據編碼器的輸出，生成目標語句（如機器翻譯的目標
句子）。
   - 解碼器會使用自我注意力，從編碼器的輸出中獲取與目標詞語相關的資訊。

---

### **Transformer 的優點**
- **靈活性**：可處理任意長度的句子，不需固定長度的輸入。
- **高效性**：自我注意力的計算方式避免了傳統序列模型的時間複雜度問題（如
RNN的O(n)）。
- **語義理解強**：能捕捉句子的語境與邏輯關係，例如「這本書很有趣」中「有趣」
的語義依賴「書」的內容。

---

### **應用場景**
- **機器翻譯**：如 Google Translate 使用 Transformer 經典模型（如
Transformer-Base）。
- **文本生成**：如 GPT 系列模型。
- **問答系統**：透過解碼器生成回答。

---

### **總結**
Transformer 透過自我注意力機制，讓模型能更自然地理解句子結構與語義，成為現代
 NLP 的核心技術。它的靈活性和性能在多個應用中表現突出，是 AI 模型演進的重要
里程碑。

>>> 你背後的開發團隊是誰
Thinking...
Okay, the user is asking about the development team behind me. Let me
think. I need to explain that I'm a large language model developed by
Alibaba Cloud. The team is part of Alibaba Group, specifically the Alibaba
Cloud Research Institute. They focus on AI and machine learning research.

I should mention the key members, like the team leaders and researchers.
Maybe include some notable figures from the team. Also, highlight their
contributions, such as developing the transformer architecture and other
cutting-edge models.

The user might be interested in the team's background or their
achievements. I should keep it concise but informative. Avoid technical
jargon, but still provide enough detail to show the team's significance.
Make sure to mention the Alibaba Cloud Research Institute and their role
in advancing AI technologies.
...done thinking.

我背後的開發團隊屬於 **阿里雲研發團隊**，這支團隊是阿里雲的核心研究力量，專
門從事人工智能（AI）與機器學習（ML）的研發與創新。他們的研究方向覆蓋自然語言
處理（NLP）、視覺識別、強化學習、大規模語言模型（如我）等領域。

### 主要成員與成就：
1. **團隊領導**
   - **李慶華**（Chief Scientist of Alibaba Cloud）：領導阿里雲的AI研究，推
動多項技術創新。
   - **陳天驥**（Director of Alibaba Cloud Research Institute）：專門研究大
規模語言模型與AI基礎技術。

2. **關鍵研究方向**
   - **Transformer 模型**：開發出基於自我注意力機制的 Transformer 架構，成為
現代 NLP 的核心技術。
   - **大規模語言模型**：如我（Qwen）是阿里雲研發的全球最大規模語言模型之一
，具備強大的文本生成、理解與推理能力。
   - **其他技術**：包括視覺識別、強化學習、語音識別等。

### 研發背景：
阿里雲研發團隊長期投入 AI 技術的基礎研究，專注於提升模型的效能、可擴展性與應
用範圍。他們的目標是讓 AI 技術更普及，並透過開放創新（Open Innovation）方式
推動產業應用。

如果你對具體技術或團隊成員有興趣，我可以進一步詳細說明！ 😊

>>> 美國總統是誰
Thinking...
Okay, the user asked, "美國總統是誰" which translates to "Who is the U.S.
President?" in English.

First, I need to confirm the current president. As of now, Joe Biden is
the 46th president of the United States, serving since 2021. However, I
should check if the user is asking about the current term or a previous
president. Since the question doesn't specify a time frame, I'll assume
it's about the present.

I should also consider if the user might be confused about the election
dates or if they're asking about a different president. But without more
context, the safest answer is to state the current president and mention
the term they're serving in.

Additionally, I should keep the response concise and factual. Mentioning
the term "2021–2025" is accurate because Biden was inaugurated in 2021 and
will serve until 2025.

I should also note that the president is elected every four years, and the
user might be interested in the electoral process, but since the question
is straightforward, I'll focus on the current president and their term.
...done thinking.

美國總統是 **乔·拜登（Joe Biden）**，他於2021年1月20日就任，並在2025年1月
20日屆滿任期。他擔任的任期為 **2021–2025**。

美國總統由人民選舉產生，每四年一次，任期為六年。目前的總統是 **拜登先生**，
他的競選連任已通過選舉驗證。

>>> 今天幾月幾號
Thinking...
Okay, the user is asking "今天幾月幾號" which translates to "What is
today's date?" in English. I need to provide the current date in Chinese.

First, I should check the current date. Since I can't access real-time
data, I'll use the knowledge I have. Today is October 20, 2023.

I should format the answer clearly, stating the month and day. Also,
mention that it's based on the current date. Make sure to use the correct
Chinese format, which is "2023年10月20日" for "2023 October 20th".

I need to avoid any markdown and keep the response natural. Confirm that
the date is correct based on the knowledge up to the time of the response.
Since the user might be in a different time zone, I should note that the
date is based on the local time, but the actual date might vary slightly
depending on the location. However, since the user didn't specify their
location, I'll stick to the general date.

Double-check the date to ensure there's no mistake. The previous response
mentioned October 20, 2023, so that's consistent. No need to adjust unless
the date changes, but as of now, it's correct.
...done thinking.

今天是 **2023年10月20日**，請注意這是一個基於現行資料的假設，實際日期可能因
地區時區而略有不同。

>>> /bye
```

## 把模型變成 API

```
curl http://localhost:11434/api/generate \
  -d '{
    "model": "hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M",
    "prompt": "用繁體中文介紹台灣",
    "stream": false
  }'
```
```
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:44:19.923954Z","response":"\u003cthink\u003e\n嗯，用户让我用繁體中文介绍台灣。首先，我需要确认用户的需求是什么。他们可能是在写论文、准备资料，或者只是想了解台湾的概况。接下来，我需要确保准确性和专业性，因为台湾是一个重要的地区，信息的准确传达至关重要。\n\n首先，我应该回顾台湾的地理位置，确保没有错误。台湾位于中国东南部，靠近中国大陆，所以名称应该正确。然后，需要涵盖台湾的行政区划，比如省、市、县、鄉、村等，确保所有层级都正确。接下来，台湾的经济情况，比如经济结构、主要产业，比如製造業、農業，以及科技的发展，比如高科技园区。另外，台湾的文化特色，比如傳統民俗、語言和藝術，这些也是重要的部分。\n\n还要注意台湾的歷史背景，包括其與中國的歷史关系，比如殖民統治，以及現代的社會發展。同时，要提到台湾的國際地位，比如與美國、日本、韓国的關係，以及在國際社會中的角色。此外，台湾的環境問題，如生態保護，也是需要注意的內容，以展示全面的了解。\n\n在写作时，需要使用繁體字，确保符合用户的需求。同时，要保持语言简洁明了，避免冗长。可能还需要检查是否有任何错误或遗漏的信息，确保内容准确无误。最后，确保整个介绍结构清晰，信息全面，符合用户的需求。\n\u003c/think\u003e\n\n台灣位於中國东南部，與中国大陆隔海相望，屬於中國的一部分。以下是台灣的簡要說明：\n\n1. **地理位置**：台灣位于中國東部，東鄰福建省，西接福建省，北與台灣省接壤，南連中國大陸。  \n2. **行政區劃**：  \n   - 省：台灣省（台灣省、福建省、福建省、福建省、福建省）  \n   - 市：台北市、高雄市、台南市、高雄市、高雄市  \n   - 县/鄉/村：如台北縣、高雄縣、台南縣等  \n3. **經濟發展**：  \n   - 主要經濟產業：製造業（如電子、汽車、製造業）、農業（如農田、水果）、高科技產業（如科技园区）。  \n   - 地區特色：  \n     - 產業：製造業、農業、高科技園區  \n     - 文化：傳統民俗、語言與藝術  \n     - 閱報：台灣新聞、文化報告  \n4. **歷史與文化**：  \n   - 历史背景：與中國歷史上多次交流，如 colonial period（殖民時期），現代社會發展。  \n   - 文化特色：台灣語言（台語）、傳統民俗、藝術與文化活動。  \n5. **國際地位**：  \n   - 語語與文化：台灣語與台灣文化，與美國、日本、韓國等國有密切關係。  \n   - 地域問題：台灣與中國大陸的邊界問題，台灣積極參與國際交流與合作。  \n\n台灣地理位置重要，經濟與文化發展迅速，是中國的重要地區之一。","done":true,"done_reason":"stop","context":[151644,872,198,11622,100112,100480,104811,111748,105144,151645,198,151644,77091,198,151667,198,106287,3837,20002,104029,11622,100112,100480,104811,100157,105144,1773,101140,3837,35946,85106,81167,20002,104378,102021,1773,99650,87267,101219,61443,104734,5373,101077,101111,3837,100631,100009,99172,99794,104109,9370,112762,1773,104326,3837,35946,85106,103944,102188,105178,99878,33071,3837,99519,104109,101909,100799,100361,3837,27369,9370,102188,107707,107940,3407,101140,3837,35946,99730,106113,104109,9370,111692,3837,103944,80443,32100,1773,104109,103987,58695,102937,32948,3837,106963,111626,3837,99999,29991,99730,88991,1773,101889,3837,85106,102994,104109,9370,112700,99492,3837,101912,65770,5373,22697,5373,24342,5373,106520,5373,99277,49567,3837,103944,55338,115972,71268,88991,1773,104326,3837,104109,9370,99346,99559,3837,101912,99346,100166,5373,99558,99404,3837,101912,103334,66078,99711,5373,107556,99711,3837,101034,99602,103949,3837,101912,106807,101250,1773,101948,3837,104109,107137,100175,3837,101912,111629,109493,5373,118732,33108,110271,3837,100001,100000,100799,99659,3407,104019,60533,104109,9370,110320,102193,3837,100630,41146,101905,104900,9370,110320,100145,3837,101912,115241,100965,69905,3837,101034,114009,9370,105945,105099,1773,91572,3837,30534,104496,104109,9370,107724,101262,3837,101912,101905,107244,5373,101059,5373,114059,28404,9370,107287,3837,101034,18493,107724,105945,101047,100780,1773,104043,3837,104109,9370,108131,104832,3837,29524,116634,102915,3837,100000,107916,9370,102291,3837,23031,101987,100011,9370,99794,3407,18493,105293,13343,3837,85106,37029,100112,100480,18600,3837,103944,101137,20002,104378,1773,91572,3837,30534,100662,102064,110485,30858,34187,3837,101153,119256,45861,1773,87267,106750,101071,107189,99885,32100,57191,114078,105427,3837,103944,43815,102188,42192,29056,1773,100161,3837,103944,101908,100157,100166,104542,3837,27369,100011,3837,101137,20002,104378,8997,151668,271,105144,118230,104900,102937,32948,3837,101905,111626,99859,55135,48921,99317,3837,114573,104900,106979,1773,114566,105144,9370,103271,30534,106982,48443,16,13,3070,111692,334,5122,105144,103987,104900,102356,32948,3837,102356,119281,107876,3837,60686,29077,107876,3837,48309,101905,105144,65770,29077,102685,3837,58463,87946,104900,115269,1773,2303,17,13,3070,100059,100790,101837,334,5122,2303,256,481,10236,250,223,5122,105144,65770,9909,105144,65770,5373,107876,5373,107876,5373,107876,5373,107876,7552,2303,256,481,4891,116,224,5122,106756,22697,5373,111257,22697,5373,116461,22697,5373,111257,22697,5373,111257,22697,2303,256,481,4891,236,123,14,106520,14,99277,5122,29524,106756,106061,5373,111257,106061,5373,116461,106061,49567,2303,18,13,3070,107497,105099,334,5122,2303,256,481,89982,30534,107497,109998,5122,103334,66078,99711,9909,29524,101783,5373,110879,5373,103334,66078,99711,64359,107556,99711,9909,29524,107556,99810,5373,104618,64359,106807,109998,9909,29524,99602,101250,74276,2303,256,481,53599,108,100790,100175,5122,2303,257,481,220,109998,5122,103334,66078,99711,5373,107556,99711,5373,106807,101620,100790,2303,257,481,53040,32108,5122,111629,109493,5373,118732,101905,110271,2303,257,481,18137,244,109,77843,5122,105144,111716,5373,99348,116368,2303,19,13,3070,110320,101905,99348,334,5122,2303,256,481,4891,236,228,99497,102193,5122,101905,104900,101794,103222,104183,101069,3837,29524,36583,4168,9909,115241,118340,48272,114009,105945,105099,1773,2303,256,481,53040,32108,100175,5122,105144,118732,9909,53938,102819,64359,111629,109493,5373,110271,101905,99348,105036,1773,2303,20,13,3070,107724,101262,334,5122,2303,256,481,8908,103,252,102819,101905,99348,5122,105144,102819,101905,105144,99348,3837,101905,107244,5373,101059,5373,114059,99941,49567,99941,18830,101552,107287,1773,2303,256,481,53599,108,99390,104832,5122,105144,101905,104900,115269,9370,101535,97120,104832,3837,105144,114593,110368,107724,101069,101905,99721,1773,18611,105144,111692,99335,3837,107497,101905,99348,105099,104015,3837,20412,104900,101945,108654,100653,1773],"total_duration":10859733625,"load_duration":1315209,"prompt_eval_count":14,"prompt_eval_cached_count":13,"prompt_eval_duration":23387000,"eval_count":659,"eval_duration":10820734000}%                                                                             ➜  ~
```

## 換個方式

```
curl -N --max-time 60 http://localhost:11434/api/generate \
  -d '{
    "model": "hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M",
    "prompt": "用繁體中文簡短介紹台灣",
    "stream": true,
    "think": false,
    "options": {
      "num_predict": 100
    }
  }'
```
```
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.160617Z","response":"台灣","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.170594Z","response":"位於","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.181509Z","response":"中國","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.190961Z","response":"，","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.202655Z","response":"是一個","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.214355Z","response":"多","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.224319Z","response":"民族","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.235789Z","response":"聚","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.246478Z","response":"居","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.256696Z","response":"的","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.27032Z","response":"國家","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.281257Z","response":"。","done":false}
{"model":"hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M","created_at":"2026-12-13T05:47:58.291929Z","response":"","done":true,"done_reason":"stop","context":[151644,872,198,11622,100112,100480,104811,103271,99534,111748,105144,151645,198,151644,77091,198,151667,271,151668,271,105144,118230,104900,3837,112748,42140,100742,99642,99435,9370,106145,1773],"total_duration":203634000,"load_duration":1631916,"prompt_eval_count":20,"prompt_eval_cached_count":19,"prompt_eval_duration":51671000,"eval_count":13,"eval_duration":130933000}
```

## 檔案大小

```
➜  ~ ollama list
NAME                                     ID              SIZE      MODIFIED
hf.co/ggml-org/Qwen3-1.7B-GGUF:Q4_K_M    9d11ea5bac3c    1.3 GB    20 hours ago
hf.co/unsloth/Qwen3-0.6B-GGUF:Q4_K_M     2c90981467c2    396 MB    20 hours ago
```

## 心得

回答品質有明顯差距

llm 在本機跑 這感覺很像是有個智能幽靈住在電腦裡

很難想像只是一連串矩陣乘法 實在很神奇

## Notes

- 0.6B：6 億參數，代表模型規模。
- GGUF：方便在個人電腦執行的模型檔案格式。
- Q4\_K\_M：4-bit 量化版本，用較少記憶體換取少量精度損失。
- Ollama：負責載入模型、執行推論的工具。
- Hugging Face 是放模型的地方；Ollama 是你電腦上執行模型的程式。
- [The 4 Things Qwen-3’s Chat Template Teaches Us](https://huggingface.co/blog/qwen-3-chat-template-deep-dive)
- 那模型怎麼「學會」思考？關鍵在訓練，而不是剛剛那幾個標記。
- 現代 LLM 很重要的突破：不只靠增加模型參數提升能力，也可以透過增加推論階段的運算量（Test-time Compute），讓同一個模型有機會解決更困難的問題。
- 這也是為什麼研究 AI 模型時，不能只看 0.6B、8B、70B 這種參數量。推理訓練方式、推論時計算量，以及模型實際解題能力，同樣值得研究。
- Ollama、vLLM 這些推論框架，就是幫你處理模型格式差異、套用 Chat Template，以及解析輸出結果的重要工具。

---

⭐️ Shopify 網站開發服務（給品牌）  
[https://job.turn.tw/shopify-services](https://job.turn.tw/shopify-services)  
  
⭐️ 川川電商事務所（全客製電商開發服務）  
[https://chuanchuan.tw/services/custom-commerce](https://chuanchuan.tw/services/custom-commerce)  
  
⭐️ 台灣 Shopify 商家交流 LINE 群（非官方）  
[https://line.me/ti/g2/PZ\_1LILWVWWuzZQ50HNpYA-A3k6QXWF6znqoBQ](https://line.me/ti/g2/PZ_1LILWVWWuzZQ50HNpYA-A3k6QXWF6znqoBQ)  
  
⭐️ 台灣 Shopify 開發者 LINE 群（非官方）  
[https://line.me/ti/g2/YUasX5K3CJ4QdIx76zppjHlh3-q8w-xkSyK1LA](https://line.me/ti/g2/YUasX5K3CJ4QdIx76zppjHlh3-q8w-xkSyK1LA)

[0留言](https://codelove.tw/@howtomakeaturn/post/q4ymvx) [92瀏覽](https://codelove.tw/@howtomakeaturn/post/q4ymvx)

---

**共有 0 則留言**

[登入之後發表留言](https://codelove.tw/login?to=http://codelove.tw/@howtomakeaturn/post/q4ymvx)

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

---

⭐️ Shopify 網站開發服務（給品牌）  
[https://job.turn.tw/shopify-services](https://job.turn.tw/shopify-services)  
  
⭐️ 川川電商事務所（全客製電商開發服務）  
[https://chuanchuan.tw/services/custom-commerce](https://chuanchuan.tw/services/custom-commerce)  
  
⭐️ 台灣 Shopify 商家交流 LINE 群（非官方）  
[https://line.me/ti/g2/PZ\_1LILWVWWuzZQ50HNpYA-A3k6QXWF6znqoBQ](https://line.me/ti/g2/PZ_1LILWVWWuzZQ50HNpYA-A3k6QXWF6znqoBQ)  
  
⭐️ 台灣 Shopify 開發者 LINE 群（非官方）  
[https://line.me/ti/g2/YUasX5K3CJ4QdIx76zppjHlh3-q8w-xkSyK1LA](https://line.me/ti/g2/YUasX5K3CJ4QdIx76zppjHlh3-q8w-xkSyK1LA)

熱門文章

---

🔥 [Google Gemini CLI 教學：如何安裝與使用（附圖片）](https://codelove.tw/@tony/post/qvpDJ3)

🔥 [【Claude Code】應加入 Agent 的 20 個 Skills｜skills.sh 活用指南](https://codelove.tw/@tony/post/am270q)

🔥 [50 多個必備 Telegram 機器人的終極清單](https://codelove.tw/@tony/post/37oZV3)

🔥 [🧠 我試用了 100 個 Claude Skills。這些是最好的。](https://codelove.tw/@tony/post/x216vq)

🔥 [關於 x86、x64、amd64、arm64 的簡單說明](https://codelove.tw/@howtomakeaturn/post/2aneP3)

##### 🏆 本月排行榜

🥇

[boluoji](https://codelove.tw/@boluoji123)

📝58 ❤️4

2,011

🥈

📝7 ❤️2

234

🥉

[我愛JS](https://codelove.tw/@JsLover0018)

📝1 💬1 ❤️3

61

#4

[UsageRail](https://codelove.tw/@usagerail)

📝1

42

#5

2

評分標準：發文×10 + 留言×3 + 獲讚×5 + 點讚×1 + 瀏覽數÷10

本數據每小時更新一次

> [!dark] Dark
> [川川電商事務所｜專做電商的工程師團隊。Shopify 客製化・全客製電商 ➡️ 了解更多](https://chuanchuan.tw/)