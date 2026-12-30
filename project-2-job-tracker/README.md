# Project 2 — Job Tracker with AI Scoring

A pattern for any feed of new items: find the new ones, skip the ones already seen, score them with AI, then filter with a fixed rule. Here the feed is job postings.

## Problem
Checking a job board every day for new postings is slow, and judging each posting by hand is inconsistent. I want a workflow that finds only new postings and scores how well each one fits a profile.

## How it works
An n8n workflow reads the list of items it has already seen, fetches the latest matching postings from Welcome to the Jungle (filtered by role, experience and location), keeps only the new ones, records them as seen, asks Mistral to score each one against a CV, and exports those scoring 7/10 or more as a CSV file.

## Workflow nodes (in order)
1. Start_Workflow (Manual Trigger) — starts the run
2. Get_Seen_Jobs (Data Table, Get, Return All) — reads every job reference already stored, once per run
3. Get_Jobs_WTTJ (HTTP Request, Execute Once) — calls WTTJ's public jobs endpoint, filtered by role, experience and location
4. Split_to_indv_Jobs (Split Out) — turns the response into one item per job
5. If_seen_or_not (If) — keeps a job only if its reference is not in the seen list
6. Add_to_seen_jobs (Data Table, Insert) — stores each new job's reference so it's never processed again
7. Keep_Job_Info (Edit Fields) — keeps reference, title and company
8. Aggregate — combines new jobs into one list, so Mistral is called once instead of once per job
9. Basic LLM Chain (with Mistral Cloud Chat Model and Structured Output Parser) — scores each job 1–10 with a one-line reason, returned as JSON
10. Split_scored_jobs (Split Out) — one item per scored job
11. Filter — keeps jobs scoring 7 or more
12. Convert to File — produces a downloadable CSV shortlist

## Where AI is used and why
Only step 9. Mistral Small reads each new posting's title and company, and scores it from 1 to 10 with a one-line reason. The rest is fixed: the seen-list check, the filter and the CSV export. Judging fit is the part that was inconsistent when done by hand, so it is the step given to the model.

## Design decisions and trade-offs
- **Job source:** WTTJ's public JSON endpoint, found by inspecting the site's network requests in browser DevTools. No scraping of LinkedIn or Google (both block automation and breach their terms).
- **Duplicate check:** the job's `reference` (a permanent unique ID), not the title or slug, which can change when a posting is edited.
- **Read the whole seen list once,** then compare each job against it, instead of looking each job up one by one (see the [failure log](../failure-log.md)).
- **One Mistral call for all new jobs,** to avoid paying for the same instructions once per job.
- **Structured output (JSON),** so the score can be filtered by a normal node.
- The CV in the prompt is an anonymised example under an invented name.

## What I learned
- Many websites load their data from a JSON endpoint you can find in the DevTools Network tab
- n8n forgets everything between runs; Data Tables are how a workflow remembers
- Some nodes run once per item, others run once for the whole batch — check item counts on every connection
- An expression can only use data from nodes that ran earlier on the same path
- Merge by position keeps only as many items as the shorter input
- Structured Output Parser forces the model to answer in a fixed JSON shape

## Limitations
- Only reads the first page of results (10 jobs per run)
- Scores are based on title and company only; the endpoint has no full job description
- Jobs are marked as seen before scoring, so if the Mistral call fails, those jobs are never scored
- Runs manually; self-hosted n8n only runs while my laptop and Docker are on

## Diagram
![Project 2 n8n workflow](architecture-diagram.png)

## How to run it
1. Start n8n, which runs self-hosted in Docker.
2. Import `job-retrieval-scoring-workflow.json` into n8n.
3. Create a Data Table with one text column named `reference`. Point the Get_Seen_Jobs and Add_to_seen_jobs nodes at it. The export's table is named `jobs_scraped`.
4. Add your own Mistral credential to the Mistral Cloud Chat Model node.
5. Click Start_Workflow. When the run finishes, download the CSV from the Convert to File node.
