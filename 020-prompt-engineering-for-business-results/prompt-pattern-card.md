# Lesson 20 · Prompt pattern card

Use this card whenever you turn a vague business request into a clear, repeatable prompt and review what a foundation model returns.

---

## The five parts of a business prompt

| Part | What it gives the model | What it fixes when missing |
|---|---|---|
| **1. Role** | Who the model writes as (for example, a copywriter for a US home-goods retailer). | Wrong perspective, audience level, or register. |
| **2. Context** | Facts the model cannot guess (product attributes, brand voice rules, background). | Generic fluff, missing product details, or invented facts. |
| **3. Task** | The exact job to do, stated plainly in one sentence. | Unclear output that drifts away from the real request. |
| **4. Constraints** | Explicit rules on what the model must avoid (no unsupported claims, no hype words). | False claims, risky promises, or off-brand exaggeration. |
| **5. Output format** | The exact shape, structure, and length limits your page or channel needs. | Walls of text, missing bullets, or copy that overflows a channel limit. |

> **Other names you may see:** AWS's Amazon Nova prompting guide groups this same ground under *task*, *role*, *response style*, and *instructions*. The labels vary across tools, while the underlying parts stay the same.

---

## The three checks (set before you judge any draft)

1. **True to the facts:** every claim matches the source data you supplied, with zero invented materials, numbers, or promises.
2. **In our voice:** tone, sentence length, and phrasing match your brand guide with zero generic hype.
3. **Fits the page or channel:** headline length, paragraph count, bullets, and character limits match the template.

---

## When an answer fails: fix the part that broke

Do not rewrite a whole prompt when only one check misses. Target the exact part responsible:

| What went wrong in the draft | Which part to tighten |
|---|---|
| Invented facts or unsupported claims | **Context** (supply the missing facts) and **Constraints** (forbid guessing or extra claims). |
| Wrong tone, style, or audience | **Role** (set the perspective) and the **brand voice** line inside **Context**. |
| Too long, wrong layout, or missing bullets | **Output format** (state exact word, character, sentence, or bullet limits). |
| Clear rules still miss the mark | Add one or two approved examples inside the prompt (**few-shot prompting**). |
| Running hundreds of similar requests in a developer tool or API | Move standing rules (role, voice, constraints) into the **system prompt** so every request carries them automatically. |

---

## Exact prompts from this lesson (illustrative oak side table, zero company data)

### 1. Weak prompt (one vague line)

```text
Write a product description for our oak side table.
```

### 2. Strong prompt (five parts; press `Shift+Enter` between lines)

```text
Role: You are a copywriter for Lindmoor Home, a US home-goods retailer.
Context: Product facts: oak veneer top on engineered wood; solid oak legs; 20 x 16 inches, 24 inches high; one drawer; ships flat, assembly required. Brand voice: warm, plain, short sentences, speaks to the customer as "you".
Task: Write a product description for our oak side table.
Constraints: Use only the product facts. No other claims about materials, safety or sustainability. No hype words like "luxurious" or "perfect".
Format: A headline of up to six words, two or three sentences, then three bullets: size, materials, assembly.
```

### 3. Targeted follow-up fix (example when one rule breaks)

If a draft passes every check except one — for example, a seven-word headline that adds an unsupported durability claim — send one short follow-up naming only that rule:

```text
Shorten the headline to six words; drop "Made to Last".
```
