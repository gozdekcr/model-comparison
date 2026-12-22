# Benchmarks

Public benchmarks that are close to my four topics, compared with my own scores in [scoring.md](scoring.md).

Checked on 22 December 2026. Leaderboards change often, so the numbers may be different later.

## 1. Arena: Code Arena WebDev (Coding)

- **What it measures:** which model builds better web pages and apps
- **How it scores:** people compare two results and vote; votes become a rating
- **Fit with my task:** high, since my coding task is also a web page
- **Weak side:** it measures preference, so a nicer looking page can win even if it has bugs. A 2025 paper, [The Leaderboard Illusion](https://arxiv.org/abs/2504.20879), also showed that some companies could privately test many versions on Arena before release.

| Model on the leaderboard | Rating | My model | My average |
|---|---|---|---|
| Claude Sonnet 5.5 (xHigh) | 1771 | Claude Sonnet 5.5 (Medium) | 4.8 |
| Claude Sonnet 5.5 (High) | 1710 | same | same |
| DeepSeek V4.1 Flash 1214 (Max) | 1710 | DeepSeek (free tier) | 3.8 |
| Gemini 4 Hydrogen (xHigh) | 1699 | Gemini Hydrogen (High) | 4.6 |
| Mistral | not found | Mistral (free tier) | 4.2 |
| ChatGPT free tier | not listed by that name | ChatGPT (free tier) | 4.6 |

Sources: [Arena WebDev](https://arena.ai/leaderboard/code/webdev), [BenchLeader copy of the full table](https://www.benchleader.com/benchmarks/lmarena_webdev)

**My comment:** I used the free version of ChatGPT and the Medium setting of Claude, while the leaderboard mostly lists stronger settings. So it is normal that my results are different.

## 2. Artificial Analysis: Text to Image (Visual)

- **What it measures:** which model makes the better image from the same prompt
- **How it scores:** selected human evaluators compare two images without seeing the model names
- **Fit with my task:** high
- **Weak side:** one overall rating does not show if the text on a sign is correct, if every requested object is there, or if the model knows local details like kokina flowers

| Model on the leaderboard | Rank | Elo | My model | My average |
|---|---|---|---|---|
| GPT Image 2.5 Sunburst (max) | 3 | 1227 | Leonardo AI (Auto)* | 4.35 |
| Nano Banana 3 | 5 | 1213 | Gemini Nano Banana 3 | 4.25 |
| Ideogram 4.5 (High) | 51 | 1017 | Ideogram 4.5 | 2.6 (P0 only) |
| ChatGPT free tier | not listed by that name | | ChatGPT (free tier) | 4.8 (P0–P2) |

\* Leonardo is not on the leaderboard. Its exported file names start with `gpt-image-2.5-sunburst`, so it probably used that model.

Source: [Artificial Analysis text to image leaderboard](https://artificialanalysis.ai/image/leaderboard/text-to-image)

**My comment:** I also scored by which design I like more. I don't like Gemini's drawing style: the colors look off to me and the images look too much like animation. GPT's images are nicer to look at. The benchmark also puts GPT Image 2.5 above Nano Banana 3, but the gap there is much smaller than mine.

## 3. Artificial Analysis: AA-Briefcase (Product and Project)

- **What it measures:** office work such as spreadsheets, presentations and memos, in 91 tasks
- **How it scores:** pass or fail checks, plus comparisons of analysis and presentation quality
- **Fit with my tasks:** medium. Both ask for a finished document, but these tasks use many source files and mine use one short prompt.
- **Weak side:** the tasks are private, so nobody outside can check them. It does not test marketing copy directly.

| Model on the leaderboard | Elo | My model | My product average | My project average |
|---|---|---|---|---|
| Mistral 5 Flash (Max) | 1673 | Mistral (free tier) | 2.6 (3 outputs) | 4.25 |
| Gemini Helium (High) | 1653 | Gemini Helium (High) | 4.3 | 4.95 |
| DeepSeek V4.1 Flash 1214 (High) | 1621 | DeepSeek (free tier) | 3.6 | 4.2 |
| Claude Sonnet 5.5 (Medium) | 1433 | Claude Sonnet 5.5 (Medium) | 4.6 | 5.0 |
| Claude Sonnet 5.5 (Max) | 1804 | not tested | | |

Source: [AA-Briefcase](https://artificialanalysis.ai/evaluations/aa-briefcase)

**My comment:** Claude was my favorite in both topics. Its plans were more detailed, and its writing looked less like AI slop than the others. The benchmark gives the same Claude setting a lower score than Gemini Helium, so this is where my results differ the most.

## Where my results agree and disagree

**Agree:** GPT images rank above Gemini, and Ideogram is the lowest, both in my scores and in the benchmark. I only have one Ideogram image so far.

**Disagree:** I put Claude first in Product and Project, but AA-Briefcase puts Claude Medium below Gemini Helium High.

**Possible reasons:** I used free versions for some models, my tasks were much simpler, and I am one person scoring with my own taste. I could also see which model made each output, so I may have been biased and given Claude higher scores.

## Limits of this comparison

- The free versions of ChatGPT, DeepSeek and Mistral do not have to be the same models or settings as the ones on the leaderboards.
- The benchmarks use many tasks and many votes. I used one task per topic, four prompts and one reviewer.
- My scale is 1–5 and most of my scores are above 4, so small differences do not mean much.
