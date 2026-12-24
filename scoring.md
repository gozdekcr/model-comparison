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
- Summary tables: my overall opinion of each output, as a whole number
- Detailed tables: a score for each criterion; Avg = average of C1–C5
- The two can differ, because my overall opinion is not calculated from the criteria
- Blind review: No (model names were visible while scoring)

**Small blind test:** I ranked the four Product P3 outputs again without seeing the model names. Claude was still first. Mistral moved from last to second, and Gemini dropped from second to the bottom two. This suggests that knowing the model names affected some of my scores. I had read the outputs before and tested only one prompt, so this is a hint, not proof. The scores below were not changed.

---

## Coding — Single-page course grade calculator (HTML)

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at / my opinion |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 4/5 | 5/5 | 5/5 | 5/5 | Pro $20/month | 22 s | Understanding the task; detailed, almost complete answers |
| Gemini Hydrogen | 3/5 | 5/5 | 5/5 | 4/5 | AI Plus $4.99/month | 91 s (Helium) | Strong in Coding and Project, weaker with short prompts (P0) |
| ChatGPT | 4/5 | 4/5 | 5/5 | 5/5 | Free with limits | 30 s | Good quality, but behind Claude |
| DeepSeek | 3/5 | 1/5 | 5/5 | 4/5 | Free | 29 s | Sometimes OK, but I did not like its output overall |
| Mistral | 2/5 | 4/5 | 4/5 | 4/5 | Free with limits; Pro $14.99/month | about 130 s | Low-quality output, I did not like it |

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

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at / my opinion |
|---|---|---|---|---|---|---|---|
| ChatGPT | 5/5 | 5/5 | 4/5 | 5/5 | Free with limits | not measured | Image generation, my favourite |
| Gemini Nano Banana 3 | 3/5 | 3/5 | 4/5 | 3/5 | Free with limits; AI Plus $4.99/month | not measured | I liked its images less than ChatGPT's |
| Ideogram 4.5 | 1/5 | N/A | N/A | N/A | Free credits, ran out | not measured | Only one image because of the limit; I did not like it much |
| Leonardo AI | 4/5 | 5/5 | 4/5 | 4/5 | Free, 150 tokens/day | not measured | High-quality images, almost as good as ChatGPT |
| Krea 3 | 2/5 | 3/5 | 3/5 | 3/5 | Free, 100 units/day | not measured | Average image generation |
| Microsoft Designer | 4/5 | 2/5 | 3/5 | 3/5 | Free, about 15 credits/month | not measured | Good images, but it cuts long prompts |

### Detailed scores

| Model | Prompt | C1 | C2 | C3 | C4 | C5 | Avg | Notes |
|---|---|---|---|---|---|---|---|---|
| ChatGPT | P0 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P1 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| ChatGPT | P2 | 5 | 5 | 4 | 4 | 4 | 4.4 |  |
| ChatGPT | P3 | 5 | 5 | 5 | 5 | 5 | 5.0 |  |
| Gemini Nano Banana 3 | P0 | 5 | 5 | 1 | 5 | 2 | 3.6 |  |
| Gemini Nano Banana 3 | P1 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Gemini Nano Banana 3 | P2 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| Gemini Nano Banana 3 | P3 | 5 | 5 | 3 | 5 | 4 | 4.4 |  |
| Ideogram 4.5 | P0 | 4 | 3 | 1 | 3 | 2 | 2.6 |  |
| Ideogram 4.5 | P1 | N/A | N/A | N/A | N/A | N/A | N/A | No free generations left |
| Ideogram 4.5 | P2 | N/A | N/A | N/A | N/A | N/A | N/A | No free generations left |
| Ideogram 4.5 | P3 | N/A | N/A | N/A | N/A | N/A | N/A | No free generations left |
| Leonardo AI | P0 | 5 | 5 | 3 | 5 | 3 | 4.2 |  |
| Leonardo AI | P1 | 5 | 3 | 5 | 5 | 5 | 4.6 | Square output; prompt asked for 3:4 |
| Leonardo AI | P2 | 5 | 3 | 4 | 4 | 4 | 4.0 | Square output; prompt asked for 16:9 |
| Leonardo AI | P3 | 5 | 3 | 5 | 5 | 5 | 4.6 | Square output; prompt asked for 3:4 |
| Krea 3 | P0 | 2 | 3 | 2 | 5 | 2 | 2.8 |  |
| Krea 3 | P1 | 3 | 5 | 3 | 5 | 3 | 3.8 |  |
| Krea 3 | P2 | 3 | 5 | 3 | 5 | 3 | 3.8 |  |
| Krea 3 | P3 | 3 | 5 | 3 | 5 | 3 | 3.8 |  |
| Microsoft Designer | P0 | 5 | 4 | 4 | 4 | 4 | 4.2 |  |
| Microsoft Designer | P1 | 3 | 2 | 4 | 2 | 3 | 2.8 | Prompt was cut by the tool's text limit |
| Microsoft Designer | P2 | 3 | 3 | 4 | 2 | 3 | 3.0 | Prompt was cut by the tool's text limit |
| Microsoft Designer | P3 | 3 | 3 | 4 | 2 | 3 | 3.0 | Prompt was cut by the tool's text limit |

---

## Product — Money management app landing page copy

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at / my opinion |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 5/5 | 4/5 | 5/5 | 5/5 | Pro $20/month | not measured | Understanding the task; detailed, almost complete answers |
| Gemini Helium | 3/5 | 3/5 | 4/5 | 4/5 | AI Plus $4.99/month | not measured | Strong in Coding and Project, weaker with short prompts (P0) |
| ChatGPT | 4/5 | 4/5 | 4/5 | 5/5 | Free with limits | not measured | Good quality, but behind Claude |
| DeepSeek | 1/5 | 2/5 | 3/5 | 3/5 | Free | not measured | Sometimes OK, but I did not like its output overall |
| Mistral | 1/5 | 2/5 | 3/5 | 2/5 | Free with limits; Pro $14.99/month | not measured | Low-quality output, I did not like it |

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
| ChatGPT | P1 | 4 | 5 | 3 | 5 | 4 | 4.2 |  |
| ChatGPT | P2 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| ChatGPT | P3 | 5 | 5 | 4 | 5 | 4 | 4.6 |  |
| DeepSeek | P0 | 4 | 5 | 1 | 4 | 2 | 3.2 |  |
| DeepSeek | P1 | 3 | 4 | 2 | 5 | 2 | 3.2 |  |
| DeepSeek | P2 | 5 | 5 | 3 | 5 | 2 | 4.0 |  |
| DeepSeek | P3 | 5 | 5 | 3 | 5 | 2 | 4.0 |  |
| Mistral | P0 | 3 | 3 | 1 | 3 | 1 | 2.2 |  |
| Mistral | P1 | 2 | 4 | 2 | 5 | 1 | 2.8 |  |
| Mistral | P2 | 3 | 4 | 2 | 4 | 1 | 2.8 |  |
| Mistral | P3 | 4 | 4 | 2 | 3 | 1 | 2.8 |  |

---

## Project — 4-week plan for a 24-hour mini hackathon

### Summary

| Model | P0 | P1 | P2 | P3 | Cost | Time | Best at / my opinion |
|---|---|---|---|---|---|---|---|
| Claude Sonnet 5.5 | 5/5 | 5/5 | 5/5 | 5/5 | Pro $20/month | not measured | Understanding the task; detailed, almost complete answers |
| Gemini Helium | 4/5 | 5/5 | 4/5 | 5/5 | AI Plus $4.99/month | not measured | Strong in Coding and Project, weaker with short prompts (P0) |
| ChatGPT | 5/5 | 5/5 | 4/5 | 5/5 | Free with limits | not measured | Good quality, but behind Claude |
| DeepSeek | 2/5 | 5/5 | 4/5 | 4/5 | Free | not measured | Sometimes OK, but I did not like its output overall |
| Mistral | 3/5 | 4/5 | 2/5 | 3/5 | Free with limits; Pro $14.99/month | not measured | Low-quality output, I did not like it |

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
| ChatGPT | P0 | 5 | 5 | 5 | 5 | 5 | 5.0 | File limit reached; output pasted from chat |
| ChatGPT | P1 | 5 | 5 | 5 | 5 | 5 | 5.0 | File limit reached; output pasted from chat |
| ChatGPT | P2 | 5 | 5 | 4 | 5 | 5 | 4.8 | File limit reached; output pasted from chat |
| ChatGPT | P3 | 5 | 5 | 5 | 5 | 5 | 5.0 | File limit reached; output pasted from chat |
| DeepSeek | P0 | 2 | 1 | 5 | 3 | 3 | 2.8 | File ends at the "Master Timeline" heading; the 4-week plan is missing |
| DeepSeek | P1 | 5 | 5 | 4 | 5 | 5 | 4.8 |  |
| DeepSeek | P2 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
| DeepSeek | P3 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
| Mistral | P0 | 4 | 5 | 3 | 5 | 3 | 4.0 |  |
| Mistral | P1 | 5 | 5 | 4 | 3 | 5 | 4.4 | Run-of-show table breaks at the demo math; badges printed before final headcount |
| Mistral | P2 | 5 | 3 | 2 | 5 | 5 | 4.0 | Weekly tasks are not checkboxes and have no day windows |
| Mistral | P3 | 5 | 5 | 3 | 5 | 5 | 4.6 |  |
