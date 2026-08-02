# Military Realistic Fiction

这是一个用于 Codex 的军事现实主义小说创作与修订 Skill。它不只处理战争、武器和战术，也处理历史环境中的普通人生活、地方文化、习俗、习语、称谓、方言、社会关系、工业生产和后勤条件。

它可以从零创作小说，也可以在保留原有剧情和人物的基础上进行改写、扩写、校订和润色。

## 这个 Skill 能做什么

- 创作或修改历史战争、军事、军工、工业、后勤、抵抗组织、平民生活、架空历史和时间旅行题材。
- 根据国家、地区、城市和年代还原当时的政治、经济、军队、工业、交通、通信和生活条件。
- 描写当地的节日、饮食、婚丧礼俗、宗教习惯、邻里往来、行会规矩、买卖方式和日常禁忌。
- 使用符合人物身份和时代的习语、俗语、俚语、方言、口头禅、称谓和礼貌表达；必要时说明含义，避免所有人物说话一个腔调。
- 处理跨地区、跨阶层和跨语言交流，包括翻译、误解、口音、称呼变化和文化冲突。
- 在时间旅行题材中谨慎使用现代网络用语。现代词可以作为穿越者偶尔的内心表达，但历史人物不会自动理解；需要通过解释、误会、替换说法和逐渐传播来表现。
- 保留材料、机床、测量、公差、热处理、检验、采购、批量生产、成本、运输和补给等技术细节，同时用普通读者能理解的语言解释术语。
- 让战争和技术服务于人物、选择和后果，而不是把小说写成装备清单或说明书。
- 武器内容只用于历史背景、设计取舍、维护、安全和工业条件说明，不提供现实可操作的制造、改装或使用教程。

## 创作原则

### 历史与因果

故事应符合当时的时间、地点、制度、技术、货币、交通和通信条件。不得让一个主角凭个人能力轻易代替军队、工厂、政府或社会组织完成长期积累的工作。涉及史实与虚构时，应明确区分；不确定的细节应说明采用了何种假设。

### 地方文化与生活

地方感不只是地名和风景，还包括人们如何吃饭、借钱、做生意、过节、求人、拒绝别人、称呼长辈、处理邻里关系和面对陌生人。文化细节要推动人物关系或情节，避免堆砌百科资料。

### 语言与表达

- 输出语言由用户明确选择，不能根据浏览器、账号所在地或当前输入语言自动猜测。
- 口语要自然，但不能让所有对白都变成网络段子。
- 习语、俗语和方言应符合人物的年龄、职业、地区、阶层和教育程度。
- 网络用语只能偶尔出现，并且必须考虑时代、传播渠道和听者是否理解。
- 现代读者可能不熟悉的历史称谓、旧词和习俗，应在上下文中自然解释。

### 人物与情绪

人物应有自己的记忆、利益、恐惧、偏见和边界。通过吃饭、修东西、欠账、探病、送信、让步、争吵和互相帮忙等小事建立关系，不用长篇说教代替情感。每个重要选择都应带来代价、风险或新的责任。

### 节奏与可读性

技术、谈判、行军、家庭生活、邻里往来和危险场面应交替出现。章节或视频段落结尾最好落在新的发现、决定、威胁、承诺或局面变化上，而不是每次都强行制造悬念。新章节只提醒读者理解当前场景所必需的一两件事，不重复整段背景。

## 使用前建议提供的信息

```text
输出语言：中文 / English / 其他
目标读者：例如普通读者、军事爱好者、青少年读者
国家、地区、城市：
故事年份或时间范围：
设定类型：历史写实 / 架空历史 / 时间旅行 / 奇幻
任务类型：从零创作 / 修改已有稿件 / 查错 / 扩写 / 润色
主要人物：身份、年龄、职业、家庭和所属组织
主要内容：战争、军工、后勤、工坊、士兵、平民、抵抗组织等
需要重点还原的文化：习俗、节日、饮食、称谓、习语、方言、宗教或社会禁忌
语言要求：正式、口语、克制、通俗、文学化等
篇幅和格式：
```

也可以直接这样提问：

```text
请使用 military-realistic-fiction Skill，创作一篇 1936 年上海闸北的军事现实主义小说。
要求：
1. 保留当时的城市生活、饮食、邻里关系、商业习惯和地方称谓；
2. 使用符合年代的习语和口语，不让人物说现代网络流行语；
3. 写出普通人在战争压力下的选择和后果；
4. 兼顾军事、工业、交通和后勤逻辑；
5. 语言亲民、克制、易读，不写成教科书。
```

如果缺少国家、地区或年代，最好先补充。若用户要求直接开始，Skill 应明确写出采用的假设，再继续创作。

## 安装方法

### 手动安装

将本仓库中的整个文件夹复制到 Codex Skill 目录：

Windows：

```text
C:\Users\你的用户名\.codex\skills\military-realistic-fiction\
```

macOS 或 Linux：

```text
~/.codex/skills/military-realistic-fiction/
```

安装后的文件夹至少应包含：

```text
military-realistic-fiction/
├── SKILL.md
└── agents/
    └── openai.yaml
```

重新打开 Codex，然后在对话中说明使用 `military-realistic-fiction` 即可。

### 使用 Git 安装

Windows PowerShell：

```powershell
git clone https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction.git "$env:USERPROFILE\.codex\skills\military-realistic-fiction"
```

macOS 或 Linux：

```bash
git clone https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction.git ~/.codex/skills/military-realistic-fiction
```

### 在 Codex 中请求安装

```text
请从这个 GitHub 仓库安装 military-realistic-fiction Skill：
https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction

安装后请确认：
~/.codex/skills/military-realistic-fiction/SKILL.md
以及 agents/openai.yaml 都已存在。
```

## 修订已有小说时的工作流程

1. 先提取时间线、人物、承诺、技术说法和章节结尾。
2. 检查历史错误、时代错位、金钱和产量不合理、术语未解释、重复意象以及没有后果的场景。
3. 尽量保留主线，优先采用局部修改、补充短场景和移动提醒的方式。
4. 优先从采购、工坊管理、学徒关系、邻里往来、运输、配给、检验和道德压力中增加真实细节。
5. 修改后分别以普通读者和历史/技术读者的角度通读，删去既不交代地点、人物、原因，也不产生后果的装饰性句子。

## 项目结构

```text
codex-military-realistic-fiction/
├── SKILL.md
├── README.md
├── LICENSE
└── agents/
    └── openai.yaml
```

## 许可证

本项目遵循仓库中的 `LICENSE` 文件。


# Codex Military Realistic Fiction

`military-realistic-fiction` is a multilingual Codex Skill for creating, revising, expanding, and fact-checking historically grounded military, war, industrial, and time-travel fiction.

It is not limited to battles, weapons, or tactics. It also reconstructs the human world around a conflict: local customs, festivals, food, clothing, marriage and funeral practices, religion, work rituals, market behavior, debt and favors, neighborhood etiquette, social boundaries, titles, forms of address, idioms, proverbs, slang, dialect, accents, translation, and misunderstandings.

The Skill can generate a new story from scratch or revise an existing manuscript while preserving its main characters, plot, emotional direction, and intended audience.

## Core Features

- The user explicitly chooses the output language. The Skill must not infer it from the browser, account, IP address, location, interface, or the language of the current prompt.
- The user provides the story country, region, city, year, or time span. The Skill adapts the work to the relevant history, politics, institutions, customs, daily life, speech, technology, industry, transport, communications, and military conditions.
- It supports historical fiction, alternate history, time travel, and fantasy settings with a historically grounded base.
- It preserves meaningful engineering and military logic, including materials, machine tools, measurement, tolerances, heat treatment, tooling, inspection, procurement, production batches, costs, delivery time, maintenance, transport, rationing, and supply chains.
- It explains essential professional terms in accessible language rather than turning a novel into a machine manual or textbook.
- It keeps restrained literary color, local everyday life, character psychology, and morally mixed human relationships without excessive ornament, forced sentiment, or constant slang.
- It allows customs and social rules to affect decisions. A festival, funeral obligation, debt, title, taboo, work ritual, or neighborhood expectation should matter because it changes access, trust, timing, money, risk, or relationships.
- It uses period- and region-appropriate idioms, proverbs, colloquialisms, slang, dialect features, honorifics, and polite formulas. The speaker's age, class, education, occupation, and location must shape the voice.
- It handles cross-region and cross-language contact through accent, translation, code-switching, misunderstanding, changing forms of address, and unequal access to information.
- A time-travel protagonist may occasionally use a modern Internet term in private thought. People in the past do not automatically understand it. If the term is spoken aloud, show confusion and explain it in period-appropriate language. If the term spreads, show explanation, misunderstanding, repetition, resistance, and gradual in-group adoption.
- It respects historical causality and rejects historical revisionism. A single protagonist cannot casually replace the work of armies, factories, governments, institutions, engineers, workers, or social movements.
- Weapon-related material focuses on historical context, design tradeoffs, maintenance, safety, manufacturing constraints, and institutional consequences. It does not provide actionable construction, modification, or use instructions for real weapons.

## Historical and Cultural Standards

### Historical causality

Establish the date, place, political situation, institutions, technology level, money, transport, and communications before introducing major plot changes. Respect documented aggression, occupation, resistance, civilian suffering, political pressure, and industrial limitations. Do not turn history into a consequence-free power fantasy.

Separate documented background from fictional characters and events. When an important fact is uncertain, state the assumption or mark the detail as fictionalized instead of presenting an invention as established history.

### Local life

Local color is more than place names and scenery. Consider how people eat, dress, work, borrow money, keep ledgers, trade, celebrate, mourn, pray, address elders, greet strangers, refuse requests, exchange favors, and handle illness or death. Include housing, transport, queues, children, smoke, shop signs, seasonal work, and unequal human kindness when they affect a scene.

Avoid stereotypes and encyclopedia-style cultural dumps. One accurate custom shown in action is better than a paragraph of labels. Show who is expected to follow a custom, who benefits from it, who resists it, and what happens when it is broken.

### Language and dialogue

Write in the explicitly selected language with that language's natural rhythm, idiom, humor, and dialogue conventions. Do not translate Chinese syntax into English or another language word-for-word.

Use period- and region-appropriate expressions sparingly. Explain unfamiliar historical words or idioms naturally through context. Do not make every character speak in the same register, and do not turn all dialogue into modern Internet memes.

For multilingual or cross-regional settings, track who understands which language, accent, title, idiom, joke, or taboo. Let translation and misunderstanding affect trust, access, timing, negotiation, danger, or belonging.

## Recommended User Input

Before substantial writing, provide:

```text
Output language: Chinese / English / Français / 日本語 / another language
Target readers: optional country, language community, age group, or platform
Story country/region/city:
Story year or time span:
Setting type: historical / alternate history / time travel / fantasy
Task type: generate from scratch / improve an existing work / fact-check / expand / polish
Main subject: war, military industry, logistics, workshop, soldiers, civilians, resistance, etc.
Main characters: identity, age, occupation, family, and organization
Culture and language focus: customs, festivals, food, titles, idioms, proverbs, dialect, religion, taboos
Desired tone, length, and format:
```

Do not silently invent a missing country, region, year, or task type. Ask first when the omission would materially change the story. If the user explicitly requests a best-effort draft, state the assumptions and keep unsupported local details cautious.

### Example request

```text
Use the military-realistic-fiction Skill to write a historically grounded story set in Zhabei, Shanghai, in 1936.

Requirements:
1. Preserve period-appropriate city life, food, clothing, neighborhood relations, commercial customs, and local forms of address.
2. Use speech, idioms, and social etiquette appropriate to the period. Do not put modern Internet slang in historical characters' mouths.
3. Show ordinary people's choices, debts, fears, and consequences under wartime pressure.
4. Keep military, industrial, transport, and logistics details plausible.
5. Use restrained, accessible prose rather than textbook exposition.
```

## Installation

### Manual installation

1. Download or clone this repository.
2. Copy the complete Skill folder into the Codex skills directory.

Windows:

```text
C:\Users\<your-name>\.codex\skills\military-realistic-fiction\
```

macOS or Linux:

```text
~/.codex/skills/military-realistic-fiction/
```

The installed folder should contain:

```text
military-realistic-fiction/
├── SKILL.md
└── agents/
    └── openai.yaml
```

3. Restart or refresh Codex if the Skill does not appear immediately.
4. Ask Codex to use `military-realistic-fiction` and provide the story settings.

### Git installation

Windows PowerShell:

```powershell
git clone https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction.git "$env:USERPROFILE\.codex\skills\military-realistic-fiction"
```

macOS or Linux:

```bash
git clone https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction.git ~/.codex/skills/military-realistic-fiction
```

### Ask a Codex agent to install it

```text
Install the military-realistic-fiction Codex Skill from this repository:
https://github.com/BlazingShadowUnitedSociety/codex-military-realistic-fiction

After installation, verify that SKILL.md is located at:
~/.codex/skills/military-realistic-fiction/SKILL.md
and that agents/openai.yaml is also installed.
```

The agent may ask for permission before writing to the Skill directory. Approve only when the repository and destination are correct.

## Generation Workflow

1. Confirm the user's selected language, readers, setting, task, subject, and cultural focus.
2. Research the chosen setting using reliable sources where available. Check history, local life, customs, language, technology, military capacity, industry, transport, and logistics.
3. List the constraints that matter to the story: protagonist limits, historical pressure, technical problem, resources, relationships, cultural boundaries, moral costs, and likely reader hooks.
4. Create a compact premise and outline. Give every scene a goal, obstacle, concrete local or technical detail, emotional shift, and consequence.
5. Draft in the selected language. Introduce professional terms with plain explanations and use customs in action rather than lectures.
6. Review once as a general reader and once as a history, culture, and technical reader.

## Revision Workflow

1. Extract the existing timeline, characters, promises, technical claims, local references, chapter endpoints, intended audience, and cultural assumptions.
2. Flag contradictions, anachronisms, implausible money or production rates, unsupported historical claims, culturally wrong customs, incorrect titles, mismatched dialect or idioms, accidental modern Internet language, repeated imagery, over-ornate prose, excessive slang, unexplained jargon, and scenes with no consequence.
3. Preserve the main plot unless the user asks for a full rewrite. Revise surgically: clarify, condense, relocate a memory reminder, research and replace a false local detail, adjust dialogue register, or add a short consequential scene.
4. Prefer grounded expansions in commerce, workshop management, procurement, apprenticeship, neighborhood relationships, transport, rationing, inspection, translation, cultural tension, and moral pressure.
5. Re-read the revised work against every requirement in this Skill. Do not omit a required historical, cultural, linguistic, technical, safety, or pacing constraint merely to make the prose faster.

## Publishing Package

When requested, provide:

- one primary title and a short cover line;
- chapter names with exact ending points;
- optional video or image cut points tied to changed situations;
- a short factual note separating documented background from fictional characters and events;
- a brief note explaining important local terms, customs, titles, idioms, dialect features, or modern expressions used in the story.

## Project Structure

```text
codex-military-realistic-fiction/
├── SKILL.md
├── README.md
├── README.en.md
├── LICENSE
└── agents/
    └── openai.yaml
```

## License

See the repository's `LICENSE` file.
