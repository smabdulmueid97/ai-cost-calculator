![ai-cost-calculator — what does your AI feature actually cost?](assets/banner.webp)

**🚀 Try the live demo — https://smabdulmueid97.github.io/ai-cost-calculator/**

![Live](https://img.shields.io/badge/Live-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) ![License: MIT](https://img.shields.io/github/license/smabdulmueid97/ai-cost-calculator?style=flat-square) ![Stars](https://img.shields.io/github/stars/smabdulmueid97/ai-cost-calculator?style=flat-square)

# ai-cost-calculator

**What does your AI feature actually cost?**

A free browser tool that estimates LLM API costs before you ship. Pick a model, enter your usage, and compare providers side by side — in dollars, not tokens.

🔗 **Live: https://smabdulmueid97.github.io/ai-cost-calculator/**

Install • Use it • Prices • Rules • Layout

---

```mermaid
flowchart LR
    A[Pick a model<br/>9 models] --> B[Enter usage<br/>tokens + requests]
    B --> C[Monthly cost<br/>cheapest first]
```

## 🚀 Install (30 seconds)

```
git clone https://github.com/smabdulmueid97/ai-cost-calculator.git
cd ai-cost-calculator
open index.html
```

No build step, no dependencies. Just open `index.html` in a browser — plain HTML/CSS/JS.

## 💬 Use it

1. Pick a model — GPT-5, GPT-5 mini, GPT-4o, Claude Sonnet 4.5, Claude Haiku 4.5, Claude Opus 4.1, Gemini 2.5 Pro, Gemini 2.5 Flash, or DeepSeek V3.2.
2. Enter your real usage: input tokens per request, output tokens per request, requests per month.
3. Slide the prompt-cache share and see the price drop (cached input is ~90% cheaper where supported).
4. Read the monthly cost ranked cheapest first, with per-request cost and a bar chart.
5. Tap any row to pin up to 3 models in the comparison. Or start from a preset: support chatbot, RAG app, summarizer, coding agent, one click.

## 🧭 Why this exists

Most teams pick a model for quality and find out the cost later. A support chatbot doing 10k requests a month can cost $30 on one model and $900 on another — for the same answers. The cheapest model that does the job is usually the right one.

## 💰 Prices

Prices are approximate public list prices as of November 2026. Providers change them — always verify with the provider before budgeting. Caching and batch discounts can cut costs further.

## 🛑 Rules

- Every price is an approximate public list price as of November 2026 — verify with the provider before budgeting.
- Your numbers never leave the page: no signup, no backend, no tracking.
- Costs are monthly estimates from your tokens and requests, ranked cheapest first.

## Screenshots

| Mobile | Desktop |
| --- | --- |
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px — no horizontal overflow, no clipped buttons.

## 🗂️ Layout

```
ai-cost-calculator/
├── index.html                  Single file app, all CSS and JS inline
├── assets/banner.webp          README banner
├── README.md                   This file
├── LICENSE                     MIT
├── screenshot-mobile.png       360 px render
└── screenshot-desktop.png      1280 px render
```

## License

MIT — free to use, modify, and ship.
