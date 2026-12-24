# model-comparison

The same task, written as a prompt in four different ways and given to different AI models. The goal is to see how much the **prompt** changes the result, how much the **model** does, and which model is good at what.

**4 topics × 4 prompts × 5 models = 80 outputs**

## Example: same prompt, two models

Both images come from the same prompt ([visual P1](visual/prompts/prompts.md)).

| ChatGPT (free tier) | Gemini Nano Banana 3 |
|:---:|:---:|
| <img src="visual/outputs/P1/chatgpt/galata-kafe.png" alt="ChatGPT: girl with a kokina bouquet in front of the Galata Tower, close-up" width="380"> | <img src="visual/outputs/P1/gemini/galata-kafe.jpg" alt="Gemini: girl with a kokina bouquet on a snowy street below the Galata Tower" width="380"> |

## Topics

I picked four topics from my own life, each with a different kind of output. Each task is small enough to fit in a single file or image.

| Topic | Task | Output | Why I picked it |
|---|---|---|---|
| [Coding](coding/prompts/prompts.md) | Course grade calculator | Single HTML file | I'm a university student, so I calculate this myself |
| [Visual](visual/prompts/prompts.md) | Snowy street scene with the Galata Tower | Image | I imagined myself in the scene and described it |
| [Product](product/prompts/prompts.md) | Landing page copy for a money tracking app | Markdown file | I built a budget app called [pocky-app](https://github.com/gozdekcr/pocky-app) |
| [Project](project/prompts/prompts.md) | 4-week plan for a 24-hour mini hackathon | Markdown file | I want to join a lot of hackathons |

## Prompt techniques

| ID | Technique |
|---|---|
| P0 | My own short prompt |
| P1 | Asked an AI to "write the best prompt" |
| P2 | Asked an AI to ask me 5 questions first, then write the prompt |
| P3 | Asked an AI for a prompt with a role, context, constraints, output format and checklist |

P1–P3 were written by Gemini. What I asked Gemini and the prompt it returned are both saved in each topic's `prompts.md`.

## Models

| Coding, Product, Project | Visual |
|---|---|
| Claude Sonnet 5.5 (Medium) | ChatGPT (free tier) |
| Gemini Hydrogen (High) for Coding, Gemini Helium (High) for Product and Project | Gemini Nano Banana 3 |
| ChatGPT (free tier) | Krea 3 (free tier) |
| DeepSeek (free tier) | Leonardo AI (free tier) |
| Mistral (free tier) | Microsoft Designer (free account) |

Visual also has one extra image from Ideogram 4.5 (P0 only). It is not part of the five models.

## Scoring

Each output gets an overall score out of 5, plus 1–5 points on five criteria:

1. Works or is usable as delivered
2. Follows the request
3. Design or language quality
4. Errors
5. Fixes needed before use

All scores and notes are in [scoring.md](scoring.md). How they compare with public benchmarks is in [benchmark.md](benchmark.md). Prices, free limits and answer times are in [cost.md](cost.md). My overall conclusion is in [CONCLUSION.md](CONCLUSION.md).

## Repository structure

```text
model-comparison/
├── coding/
│   ├── prompts/prompts.md
│   └── outputs/
│       └── P0 … P3/
│           └── claude, gemini, chatgpt, deepseek, mistral
├── visual/      same layout, with image models
├── product/     same layout
├── project/     same layout
├── scoring.md
├── benchmark.md
├── cost.md
└── CONCLUSION.md
```

To try a coding output, download its HTML file and open it in a browser.

## Limitations

- Gemini wrote the P1–P3 prompts and was also one of the tested models, which may give it an advantage.
- Model names were visible during scoring, so it was not a blind review.
- Each prompt was run once per model.
- The plans were not equal: Claude was on the paid Pro plan and Gemini on a student AI Plus plan, while the other models were on free tiers.
- Microsoft Designer has a text limit and cut the long visual prompts, so its P1–P3 results are not fully comparable.

## License

See [LICENSE](LICENSE).
