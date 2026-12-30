[README.md](https://github.com/user-attachments/files/37032355/README.md)
# Prompt Library

A collection of prompt-engineering techniques with explanations and reusable prompt templates.

## Contents

| Technique | What it does | File |
|---|---|---|
| Iterative prompting | Improve a prompt step by step until the output is right | [prompts/01-iterative-prompting.md](prompts/01-iterative-prompting.md) |
| Summarising | Shorten text, with control over length and focus | [prompts/02-summarising.md](prompts/02-summarising.md) |
| Inferring | Analyse text for sentiment, emotions, topics and facts | [prompts/03-inferring.md](prompts/03-inferring.md) |

## Quick way to remember them

- **Iterative**: *how* you build a good prompt (refine, refine, refine)
- **Summarising**: making text *shorter*
- **Inferring**: *understanding* text (feelings, topics, facts)

## General tips

- Use delimiters (such as triple backticks ```) to mark off the text the model should work on.
- Ask for structured output (JSON, tables, bullet points) when you'll reuse the results.
- Be specific about length, audience and focus.
- Expect to iterate, because the first prompt is rarely the best one.

Related techniques to add later: **Transforming** (translation, tone, format conversion) and **Expanding** (turning short input into longer text).
