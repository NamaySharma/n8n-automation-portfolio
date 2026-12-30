# n8n Automation Portfolio

This repo holds two finished automation workflows, built in n8n, a tool that connects apps and steps without writing a full program. Each workflow uses an AI model for one step, where text has to be read or judged, and fixed steps for everything else.

**Part of one portfolio, in three steps**
1. [Mistral LLM Portfolio](https://github.com/NamaySharma/mistral-llm-portfolio): what a single model can do, and what it costs
2. **n8n Automation (this repo):** AI as one step inside a fixed workflow
3. [Agentic Architecture](https://github.com/NamaySharma/agentic-architecture-portfolio): an agent with tools, rules and tests

The same approach runs through all three: use AI only where something has to be read or judged, keep the rest in fixed steps, and say what doesn't work.

## Projects

| Project | Problem | What the workflow does | Where AI is used | What is fixed logic |
|---|---|---|---|---|
| [1. Daily news digest with AI summary](project-1-news-digest/README.md) | Checking several news sites every morning takes time | Reads the latest tech articles from an RSS feed and emails one digest | Mistral Small writes a grouped summary with links | Daily schedule, feed fetch, splitting the articles, keeping three fields, combining them, sending the email |
| [2. Job tracker with AI scoring](project-2-job-tracker/README.md) | Checking a job board every day for new postings is slow, and judging each one by hand is inconsistent | Finds new postings, skips ones already seen, scores the new ones, and exports those scoring 7/10 or more as a CSV | Mistral Small scores each new posting from 1 to 10, with a one-line reason | Seen-list check, one batch call, the 7-or-more filter, CSV export |

## Design choices across both projects

- **One AI step per workflow.** Everything else is a fixed node, so the same input follows the same path every time.
- **One AI call for all new items.** Project 2 combines the new postings first, so Mistral is called once, not once per posting.
- **Structured output.** Project 2's scores come back as JSON, so a normal Filter node can use them.
- **A small model, which was enough for this summary.** Project 1 uses Mistral Small.
- **Public sources only.** Project 1 reads a public RSS feed with no API key. Project 2 reads a public JSON endpoint and doesn't scrape LinkedIn or Google.
- **Stable IDs and full lists.** Project 2 checks each posting's permanent `reference` ID, and reads the whole seen list once.
- **Check item counts on every connection.** Several bugs came from items lost between nodes. See the [failure log](failure-log.md).
- **Keys stay out of the repo.** Credentials are added in n8n. The workflow files contain no API keys.

## Tools

- n8n (self-hosted, Docker)
- Mistral API
- Claude Code
- Git + GitHub

## What broke

What broke, why, and the lesson: [failure-log.md](failure-log.md)
