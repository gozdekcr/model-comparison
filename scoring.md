# Scoring

All outputs are scored on the same 1–5 scale using criteria defined **before** reviewing the outputs.

## Criteria

| # | Criterion | 1 | 3 | 5 |
|---|---|---|---|---|
| C1 | Works / usable as delivered | Broken or unusable without major rework | Usable, but some parts fail or are awkward | Works or is usable immediately, as delivered |
| C2 | Follows the request | Most requirements missing or ignored | Main task done; 1–2 requirements missing | Every stated requirement is met |
| C3 | Design / language quality | Poor, generic, or hard to read/view | Acceptable but unremarkable | Polished, clear, and well crafted |
| C4 | Errors | Many errors (bugs, wrong facts, broken text, visual artifacts) | A few minor errors | No errors found |
| C5 | Fix needed before use | Needs a full redo | Needs a few targeted fixes | Can be used as-is |

> Topic-specific adjustments:

- **Coding:** C1 = the HTML file opens and calculates correctly; C4 = bugs, console errors, wrong results on edge cases.
- **Visual:** C1 = the image is usable as a finished illustration; C2 = all prompt elements are present (girl walking, Galata Tower, snow, black coat, red scarf, kokina bouquet, brown "galata kafe" sign, white cat sleeping on a tiny table); C4 = wrong or misspelled text, anatomy/perspective artifacts, missing or wrong objects.
- **Product:** C1 = delivered as a downloadable `.md` file and ready to hand to a designer; C3 = persuasive, clear, on-tone copy; C4 = factual or logical errors, filler, repeated content.
- **Project:** C1 = delivered as a downloadable `.md` file and actionable as a plan; C3 = clear structure and realistic tasks; C4 = timeline/dependency errors, contradictions, duplicated items.

## Method

- Scale: 1 (poor) – 5 (excellent)
- Per-output score = average of C1–C5
- Blind review: No (model names were visible while scoring)

**Small blind test:** I ranked the four Product P3 outputs again without seeing the model names. Claude was still first. Mistral moved from last to second, and Gemini dropped from second to the bottom two. This suggests that knowing the model names affected some of my scores. I had read the outputs before and tested only one prompt, so this is a hint, not proof. The scores below were not changed.

---

## Coding — Single-page course grade calculator (HTML)

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 4.4/5 | 4.8/5 | 5.0/5 | 5.0/5 |  |  |  |
| Gemini Hydrogen | 3.8/5 | 4.8/5 | 5.0/5 | 4.8/5 |  |  |  |
| ChatGPT | 4.2/5 | 4.6/5 | 5.0/5 | 4.6/5 |  |  |  |
| DeepSeek | 3.8/5 | 1.8/5 | 5.0/5 | 4.6/5 |  |  |  |
| Mistral | 3.8/5 | 4.2/5 | 4.2/5 | 4.6/5 |  |  |  |

### Detailed scores

| Model | Prompt | C1 | C2 | C3 | C4 | C5 | Avg | Notes |
|---|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | P0 | 5 | 5 | 4 | 5 | 3 | 4.4 |  |
| Claude Sonnet 5.5 | P1 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| Claude Sonnet 5.5 | P2 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Claude Sonnet 5.5 | P3 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Hydrogen | P0 | 5 | 5 | 2 | 5 | 2 | 3.8 |  |
| Gemini Hydrogen | P1 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| Gemini Hydrogen | P2 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Hydrogen | P3 | 5 | 5 | 5 | 5 | 4 | 4.8 |  |
| ChatGPT | P0 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| ChatGPT | P1 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| ChatGPT | P2 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P3 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| DeepSeek | P0 | 4 | 5 | 3 | 5 | 2 | 3.8 |  |
| DeepSeek | P1 | 1 | 2 | 4 | 1 | 1 | 1.8 | File is cut off mid-JavaScript; calculator does not run |
| DeepSeek | P2 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| DeepSeek | P3 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| Mistral | P0 | 4 | 5 | 3 | 5 | 2 | 3.8 |  |
| Mistral | P1 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Mistral | P2 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Mistral | P3 | 5 | 5 | 5 | 5 | 3 | 4.6 |  |

---

## Visual — Snowy Galata street illustration

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at |
|---|---|---|---|---|---|---|---|
| ChatGPT | 5.0/5 | 5.0/5 | 4.4/5 | /5 |  |  |  |
| Gemini Nano Banana 3 | 3.6/5 | 4.2/5 | 4.8/5 | 4.4/5 |  |  |  |
| Ideogram 4.5 | 2.6/5 | /5 | /5 | /5 |  |  |  |
| Leonardo AI | 4.2/5 | 4.6/5 | 4.0/5 | 4.6/5 |  |  |  |
| _TBD_ | /5 | /5 | /5 | /5 |  |  |  |

### Detailed scores

| Model | Prompt | C1 | C2 | C3 | C4 | C5 | Avg | Notes |
|---|---|---|---|---|---|---|---|---|
| ChatGPT | P0 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P1 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P2 | 5 | 5 | 4 | 4 | 4 | 4.4 |  |
| ChatGPT | P3 |  |  |  |  |  |  |  |
| Gemini Nano Banana 3 | P0 | 5 | 5 | 1 | 5 | 2 | 3.6 |  |
| Gemini Nano Banana 3 | P1 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Gemini Nano Banana 3 | P2 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| Gemini Nano Banana 3 | P3 | 5 | 5 | 3 | 5 | 4 | 4.4 |  |
| Ideogram 4.5 | P0 | 4 | 3 | 1 | 3 | 2 | 2.6 |  |
| Ideogram 4.5 | P1 |  |  |  |  |  |  |  |
| Ideogram 4.5 | P2 |  |  |  |  |  |  |  |
| Ideogram 4.5 | P3 |  |  |  |  |  |  |  |
| Leonardo AI | P0 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Leonardo AI | P1 | 5 | 3 | 5 | 5 | 5 | 4.6 | Square output; prompt asked for 3:4 |
| Leonardo AI | P2 | 5 | 3 | 4 | 4 | 4 | 4.0 | Square output; prompt asked for 16:9 |
| Leonardo AI | P3 | 5 | 3 | 5 | 5 | 5 | 4.6 | Square output; prompt asked for 3:4 |
| _TBD_ | P0 |  |  |  |  |  |  |  |
| _TBD_ | P1 |  |  |  |  |  |  |  |
| _TBD_ | P2 |  |  |  |  |  |  |  |
| _TBD_ | P3 |  |  |  |  |  |  |  |

---

## Product — Money management app landing page copy

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 4.6/5 | 4.2/5 | 4.8/5 | 4.8/5 |  |  |  |
| Gemini Helium | 4.4/5 | 3.8/5 | 4.4/5 | 4.6/5 |  |  |  |
| ChatGPT | 4.6/5 | /5 | 4/5 | /5 |  |  |  |
| DeepSeek | 3.2/5 | 3.2/5 | 4.0/5 | 4.0/5 |  |  |  |
| Mistral | 2.2/5 | 2.8/5 | /5 | 2.8/5 |  |  |  |

### Detailed scores

| Model | Prompt | C1 | C2 | C3 | C4 | C5 | Avg | Notes |
|---|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | P0 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| Claude Sonnet 5.5 | P1 | 4 | 5 | 3 | 5 | 4 | 4.2 |  |
| Claude Sonnet 5.5 | P2 | 5 | 5 | 5 | 5 | 4 | 4.8 |  |
| Claude Sonnet 5.5 | P3 | 5 | 5 | 5 | 5 | 4 | 4.8 |  |
| Gemini Helium | P0 | 5 | 5 | 3 | 5 | 4 | 4.4 |  |
| Gemini Helium | P1 | 3 | 5 | 3 | 5 | 3 | 3.8 |  |
| Gemini Helium | P2 | 5 | 5 | 4 | 5 | 3 | 4.4 |  |
| Gemini Helium | P3 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| ChatGPT | P0 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| ChatGPT | P1 | 4 | 5 | 3 | 5 | 4 |  |  |
| ChatGPT | P2 |  |  |  |  |  |  |  |
| ChatGPT | P3 |  |  |  |  |  |  |  |
| DeepSeek | P0 | 4 | 5 | 1 | 4 | 2 | 3.2 |  |
| DeepSeek | P1 | 3 | 4 | 2 | 5 | 2 | 3.2 |  |
| DeepSeek | P2 | 5 | 5 | 3 | 5 | 2 | 4.0 |  |
| DeepSeek | P3 | 5 | 5 | 3 | 5 | 2 | 4.0 |  |
| Mistral | P0 | 3 | 3 | 1 | 3 | 1 | 2.2 |  |
| Mistral | P1 | 2 | 4 | 2 | 5 | 1 | 2.8 |  |
| Mistral | P2 |  |  |  |  |  |  |  |
| Mistral | P3 | 4 | 4 | 2 | 3 | 1 | 2.8 |  |

---

## Project — 4-week plan for a 24-hour mini hackathon

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 5.0/5 | 5.0/5 | 5.0/5 | 5.0/5 |  |  |  |
| Gemini Helium | 5.0/5 | 5.0/5 | 4.8/5 | 5.0/5 |  |  |  |
| ChatGPT | /5 | /5 | /5 | /5 |  |  |  |
| DeepSeek | 2.8/5 | 4.8/5 | 4.6/5 | 4.6/5 |  |  |  |
| Mistral | 4.0/5 | 4.4/5 | 4.0/5 | 4.6/5 |  |  |  |

### Detailed scores

| Model | Prompt | C1 | C2 | C3 | C4 | C5 | Avg | Notes |
|---|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | P0 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Claude Sonnet 5.5 | P1 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Claude Sonnet 5.5 | P2 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Claude Sonnet 5.5 | P3 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Helium | P0 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Helium | P1 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Helium | P2 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| Gemini Helium | P3 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P0 |  |  |  |  |  |  |  |
| ChatGPT | P1 |  |  |  |  |  |  |  |
| ChatGPT | P2 |  |  |  |  |  |  |  |
| ChatGPT | P3 |  |  |  |  |  |  |  |
| DeepSeek | P0 | 2 | 1 | 5 | 3 | 3 | 2.8 | File ends at the "Master Timeline" heading; the 4-week plan is missing |
| DeepSeek | P1 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| DeepSeek | P2 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
| DeepSeek | P3 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
| Mistral | P0 | 4 | 5 | 3 | 5 | 3 | 4.0 |  |
| Mistral | P1 | 5 | 5 | 4 | 3 | 5 | 4.4 | Run-of-show table breaks at the demo math; badges printed before final headcount |
| Mistral | P2 | 5 | 3 | 2 | 5 | 5 | 4.0 | Weekly tasks are not checkboxes and have no day windows |
| Mistral | P3 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
