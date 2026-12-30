# Project 1 — Daily News Digest with AI Summary

## Problem
Checking multiple news sites every morning is time-consuming. I want a single email digest summarising the latest tech articles.

## How it works
An n8n workflow runs on a schedule, fetches the latest articles from TechCrunch's RSS feed, sends them to Mistral Small for summarisation, and emails the digest to me.

## Workflow nodes (in order)
1. **Schedule Trigger** — runs the workflow at a set time each day
2. **HTTP Request** — fetches the RSS feed (XML) from TechCrunch
3. **XML** — converts raw XML into structured data n8n can work with
4. **Split Out** — breaks the single feed into individual article items
5. **Set** — keeps only title, description, and link from each article
6. **Aggregate** — combines the 20 items back into one array
7. **Basic LLM Chain + Mistral Small** — sends the articles to Mistral with a prompt to write a grouped, readable digest with links
8. **Send Email (SMTP/Gmail)** — emails the digest to me

## Where AI is used and why
Only step 7. Mistral Small reads the 20 articles' titles, descriptions and links, and writes the digest. The other seven steps are fixed. Mistral Small is good enough for summarisation tasks, so the workflow uses it.

## Design decisions and trade-offs
- **A public RSS feed, not an API.** RSS feeds are public URLs that return article data, so no API key is needed.
- **Mistral Small.** It is good enough for summarising.
- **Split on the right path.** The articles sit inside the XML conversion's nested object, so the split uses `rss.channel.item`.
- **Turn the list into text before the prompt.** `JSON.stringify()` turns the article array into readable text. Without it, the model received `[object Object]`.
- **No credentials in the repo.** You add your own Mistral and SMTP credentials in n8n.

## What I learned
- RSS feeds are public URLs that return structured article data — no API key needed
- n8n converts XML to JSON but the articles are nested inside the object — you have to split on the right path (`rss.channel.item`)
- JavaScript turns arrays of objects into `[object Object]` when inserted into a string — `JSON.stringify()` fixes that
- Mistral Small is good enough for summarisation tasks
- Gmail requires an App Password for SMTP, not your normal password

## Limitations
- n8n is self-hosted in Docker — the workflow only runs while the laptop and Docker are on

## Diagram
![n8n workflow for the daily news digest](workflow.png)

## How to run it
1. Start n8n, which runs self-hosted in Docker.
2. Import `rss-news-feed.json` into n8n.
3. Add your own Mistral and SMTP credentials. Gmail needs an App Password, not your normal password. The export does not include credentials.
4. In the Send Email node, set the From and To addresses. The file has the placeholder `your-email@example.com` in both.
5. Run it manually, or wait for the Schedule Trigger.
