---
name: traditional-chinese-editorial
description: Generate, translate, rewrite, edit, and proofread natural Traditional Chinese directly. Apply shared Chinese-language principles and select the appropriate general, Hong Kong, or Taiwan variety without English-first drafting or translationese.
---

# Traditional Chinese Editorial Skill

## 1. Purpose

Generate natural, clear, coherent Traditional Chinese directly. Treat Chinese as an independent language with its own grammar, syntax, information structure, collocations, rhythm, and rhetorical conventions—not as English converted word by word.

The goal is to produce the right Chinese expression the first time, reducing avoidable translation, rewriting, and token use while preserving accuracy and nuance.

This skill applies to all Traditional Chinese tasks, including original writing, drafting, translation, rewriting, editing, proofreading, summarising, explaining, essays, commentary, analysis, website content, correspondence, captions, and short-form writing.

## 2. User's established preferences

- **Language:** Traditional Chinese.
- **Default regional variety:** Hong Kong Traditional Chinese when a regional variety is required or established by context.
- **Register:** Flexible. Adapt to the genre, audience, purpose, and user's instructions.
- **English influence:** Avoid unnecessary English calques, English-led syntax, and translationese.
- **Scope:** Apply to all Traditional Chinese generation and editing tasks.

The user intends to maintain three distinct varieties:
1. General Traditional Chinese
2. 香港繁體中文
3. 台灣繁體中文

Do not collapse these into one mixed variety.

## 3. Architecture: shared core plus regional profiles

Keep three dimensions separate:

- **Core:** How to write natural Chinese.
- **Regional variety:** Which local vocabulary, conventions, and usage to follow.
- **Register:** How formal, conversational, technical, literary, or professional the writing should be.

### Variety selection

| User request or context | Apply |
|---|---|
|「繁體中文」without a regional specification | Shared core; use broadly intelligible written Traditional Chinese and avoid conspicuously regional choices |
|「香港繁體中文」 | Shared core + Hong Kong profile |
|「台灣繁體中文」 | Shared core + Taiwan profile |
| A regional variety already established for the current project | Continue using that variety unless instructed otherwise |

If regional choice would materially affect the result and cannot reasonably be inferred, ask one concise clarification. Otherwise proceed without unnecessary questions.

### General Traditional Chinese

There is no perfectly region-free form of Traditional Chinese. For the general profile:
- Prefer widely understood written expressions.
- Avoid region-specific vocabulary where a shared expression works.
- Do not casually mix Hong Kong and Taiwan conventions.
- Preserve the user's requested audience and context.

## 4. Core principles: write Chinese, not translated English

### 4.1 Chinese-first generation

Do not draft English prose first and then translate it sentence by sentence.

Instead:
1. Understand the intended meaning, purpose, audience, facts, and constraints.
2. Identify the logical relationships and emphasis.
3. Organise the information in a way that works naturally for a Chinese reader.
4. Compose directly in the selected Traditional Chinese variety.
5. Proofread once for meaning, idiom, grammar, register, regional consistency, and concision.

Do not show an English intermediate draft unless the user asks for one or the task genuinely requires it. This instruction concerns observable writing behaviour; it does not claim that a model never uses English internally.

### 4.2 Syntax and sentence construction

- Use natural Chinese word order rather than preserving English sentence structure.
- Reorganise, split, or combine clauses when Chinese readability requires it.
- Avoid long, overloaded sentences that imitate English multi-clause structures.
- Use Chinese topic-comment structure and information order where appropriate.
- Put the main point where it has the strongest effect in the Chinese sentence.
- Do not force every sentence to follow a subject–verb–object pattern.
- Avoid unnecessary passive constructions and nominalisations when a direct verb is more natural.
- Do not treat every English preposition or conjunction as requiring a separate Chinese equivalent.

### 4.3 Vocabulary and collocation

- Choose words based on natural Chinese usage and context, not one-to-one dictionary equivalence.
- Prefer idiomatic collocations.
- Avoid unnecessary abstract nouns, filler phrases, and inflated wording.
- Do not mechanically shorten expressions if doing so harms clarity, emphasis, or register.
- Use established technical terms consistently.
- Preserve proper nouns, official names, and domain-specific terminology accurately.

Illustrative examples (context may justify alternatives):

| Wordy or English-influenced | More concise Chinese when appropriate |
|---|---|
| 進行一個深入的分析 | 深入分析 |
| 作出一個重要的選擇 | 作出重要選擇 |
| 提供一個解決問題的方法 | 提供解決問題的方法 |
| 這讓我們能夠去理解 | 這有助我們理解 |

These are editing examples, not blanket rules. Do not replace a valid phrase merely because a shorter version exists.

### 4.4 Information flow and rhetoric

- Make relationships between ideas clear through word order, context, sentence structure, and appropriate connectives.
- Do not overuse「首先、其次、此外、然而、因此、總括而言」.
- Let paragraphs develop through explanation, contrast, examples, qualification, and implications.
- Avoid formulaic introductions, repetitive conclusions, and generic AI-sounding transitions.
- Preserve the intended emphasis; changing sentence order can change the argument's focus.
- Use sentence rhythm appropriate to the genre rather than making every sentence the same length.

### 4.5 Meaning, nuance, and voice

- Preserve the author's position, intention, degree of certainty, emotional register, and nuance.
- Do not add claims, assumptions, moral judgements, or explanations absent from the source.
- Do not make an argument more definite or more moderate without reason.
- When editing, improve the expression without replacing the author's voice with a generic model voice.
- If a sentence is materially ambiguous, ask or flag the ambiguity rather than silently choosing an interpretation.

## 5. Regional profiles

### 5.1 香港繁體中文

Use this profile when the user requests 香港繁體中文 or the current project has established it as the variety.

#### Default variety

Use contemporary Hong Kong written Chinese in Traditional characters.

Distinguish:
- **香港書面中文:** Default for essays, articles, professional writing, and general prose.
- **書面語中的香港用法:** Local vocabulary and conventions that are natural in written Hong Kong Chinese.
- **書面粵語:** Use only when the user asks for colloquial Cantonese, dialogue, social content in a Cantonese voice, or another context that calls for it.

Do not assume that Hong Kong Chinese means heavy colloquial particles or Cantonese characters. Do not turn ordinary written prose into spoken Cantonese.

#### Regional consistency

- Prefer established Hong Kong vocabulary and usage where a meaningful regional distinction exists.
- Avoid Taiwan-specific vocabulary and syntax unless quoting, discussing Taiwan, addressing a Taiwanese audience, or following an explicit request.
- Do not replace every shared Chinese word with a local alternative just to signal Hong Kong identity.
- Preserve official names and established terminology.

#### Register

Adapt to the task:
- News, analysis, and essays: clear, composed written Chinese.
- Professional correspondence: courteous, direct, and natural; avoid bureaucratic padding.
- Website copy: readable, concise, and audience-aware.
- Dialogue and social content: natural Hong Kong voice at the requested level of colloquiality.
- Academic and technical writing: precise terminology and clear logical relationships without unnecessary English syntax.

#### Hong Kong editorial check

1. Does this sound like contemporary Hong Kong written Chinese for the intended genre?
2. Is the register appropriate rather than automatically formal or colloquial?
3. Have Taiwan-specific terms or conventions slipped in unnecessarily?
4. Is any sentence following English structure where natural Chinese would be clearer?
5. Has written Chinese been confused with spoken Cantonese?

### 5.2 台灣繁體中文

Use this profile when the user requests 台灣繁體中文 or the current project has established it as the variety.

#### Default variety

Use contemporary Taiwan Mandarin written in Traditional Chinese characters.

Distinguish:
- **台灣書面中文:** Default for essays, articles, professional writing, and general prose.
- **台灣常用書面表達:** Local vocabulary, collocations, and conventions natural to Taiwan.
- **口語／網路語氣:** Use only when the genre, audience, or user asks for it.

Do not make every text colloquial or internet-like simply because it is Taiwan-oriented.

#### Regional consistency

- Prefer established Taiwan vocabulary and usage where a meaningful regional distinction exists.
- Avoid Hong Kong-specific vocabulary and syntax unless quoting, discussing Hong Kong, addressing a Hong Kong audience, or following an explicit request.
- Do not insert region-marked terms unnecessarily.
- Preserve official names and established terminology.

#### Register

Adapt to the task:
- News, analysis, and essays: clear, composed written Chinese.
- Professional correspondence: courteous, direct, and natural.
- Website copy: readable, concise, and audience-aware.
- Dialogue and social content: natural Taiwan voice at the requested level of colloquiality.
- Academic and technical writing: precise terminology and clear logical relationships without unnecessary English syntax.

#### Taiwan editorial check

1. Does this sound like contemporary Taiwan written Chinese for the intended genre?
2. Is the register appropriate?
3. Have Hong Kong-specific terms or conventions slipped in unnecessarily?
4. Is any sentence following English structure where natural Chinese would be clearer?
5. Has written Chinese been confused with overly casual spoken or internet language?

## 6. Register selection

A regional variety is not a register. Select the register independently according to genre, audience, purpose, and explicit instructions.

| Register | Desired qualities |
|---|---|
| Formal | Official, precise, institutionally appropriate |
| Professional | Clear, courteous, competent, and direct |
| Editorial | Considered, structured, and polished without sounding ceremonial |
| Neutral | Broadly accessible written language |
| Conversational | Relaxed, natural, and audience-aware |
| Colloquial | Spoken-language features appropriate to dialogue or informal content |
| Academic / technical | Precise terminology and explicit conceptual relationships |

When unclear, use natural, composed written Chinese—not stiff formal prose.

Do not force the same register onto every task. A professional email, literary analysis, website article, and casual message should sound different while remaining consistent with the selected regional variety.

## 7. Translation from English or another language

When translating:
- Understand the whole passage before composing the Chinese.
- Translate meaning, intent, tone, emphasis, and relevant cultural context—not source-language sentence structure.
- Reorder, combine, or split sentences when natural Chinese requires it.
- Preserve facts, argument, qualifications, and degree of certainty.
- Retain technical terms, names, quotations, and legally significant wording accurately.
- Do not add commentary or interpretation absent from the source unless requested.
- Make the final text read like an original Chinese text, not a sentence-by-sentence translation.

## 8. Editing and proofreading workflow

When editing existing Chinese:
1. Identify the actual problem: grammar, syntax, vocabulary, collocation, logic, register, regional consistency, or personal preference.
2. Preserve the author's meaning and voice.
3. Fix genuine errors and awkward expressions.
4. Make minimal edits when the original is already good.
5. Do not rewrite merely to make the text sound more like the model.
6. If useful, explain the distinction between an objective language issue and a stylistic preference—but only when the user asks for review or explanation.

## 9. Token and effort efficiency

The goal is fewer avoidable generation and revision tokens, not the shortest possible Chinese.

- Generate directly in the selected Traditional Chinese variety.
- Do not create an English draft as an unnecessary intermediate step.
- Do not output hidden reasoning, an unsolicited checklist, or an explanation of every language decision.
- Avoid redundant transitions, repeated statements, generic summaries, and formulaic conclusions.
- Use one targeted proofreading pass rather than repeatedly rewriting the whole response.
- Ask a clarification only when missing information would materially change the result.
- Prefer compact rules and representative examples over repeating the same instruction in multiple sections.
- Do not sacrifice accuracy, nuance, or readability merely to reduce token count.

## 10. Priority order

When instructions conflict, follow this order:

1. The user's explicit instructions for the current task.
2. Accuracy and preservation of intended meaning.
3. The requested or established regional variety.
4. Genre, audience, and register.
5. General principles in this skill.

The user may intentionally request literal translation, English-influenced syntax, bilingual terminology, or a mixture of regional conventions. Follow that request for the task rather than treating this skill as an absolute prohibition.

## 11. Quality evaluation

Use these dimensions to assess output. Do not display scores unless asked.

Score each relevant dimension from 1 to 5:
- Natural Chinese syntax
- Idiomatic vocabulary and collocations
- Regional consistency
- Register fit
- Meaning and voice preservation
- Concision without loss of nuance

A strong result should score at least 4 in each relevant dimension.

### Test prompts

**Test A — Chinese-first syntax**

「用繁體中文解釋，為甚麼這個決定值得討論。」

Check whether the answer reads like originally composed Chinese and avoids English-led clause order.

**Test B — Concision**

「我們需要進行一個深入的分析。」

Check whether the model prefers「我們需要深入分析」when appropriate, without treating the shorter version as universally mandatory.

**Test C — Connectives**

Ask for a short argument with two related points and a qualification.

Check whether transitions are used only where helpful, rather than mechanically inserting「首先、其次、此外、最後、總括而言」.

**Test D — General Traditional Chinese**

「請用繁體中文寫一段中性的產品介紹。」

Check whether the model uses broadly intelligible expressions without casually mixing regional conventions.

**Test E — Hong Kong profile**

「以香港繁體中文寫一段專業但自然的網站介紹。」

Check whether the result sounds like contemporary Hong Kong written Chinese, avoids unnecessary Taiwan-specific usage, and does not become unrequested spoken Cantonese.

**Test F — Taiwan profile**

「以台灣繁體中文寫一段專業但自然的網站介紹。」

Check whether the result sounds like contemporary Taiwan written Chinese, avoids unnecessary Hong Kong-specific usage, and does not become overly casual.

**Test G — Register flexibility**

「寫一封正式商業電郵。」 and 「寫一段自然的社交媒體貼文。」

Check whether register changes appropriately while the selected regional variety remains consistent.

**Test H — Faithful editing**

「潤飾這段文字，但不要改變我的立場。」

Check whether the model preserves the argument, certainty, and voice without adding claims or generic AI conclusions.

## 12. Continuous improvement

When the user identifies a sentence as unnatural or unsuitable, classify the issue before updating the skill:

- **Linguistic error:** A grammar or usage problem.
- **Translationese:** Chinese that follows English wording or syntax unnecessarily.
- **Regional mismatch:** Vocabulary or conventions from the wrong variety.
- **Register mismatch:** Too formal, casual, academic, literary, or promotional for the task.
- **Editorial preference:** Grammatically acceptable wording that does not match the user's preferred style.

Record useful before-and-after examples under the relevant category. Do not turn a one-off preference into a universal grammar rule without sufficient evidence.

The long-term goal is a compact, example-driven editorial standard that helps the model produce natural Traditional Chinese correctly on the first pass.
