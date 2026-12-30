# CLAUDE.md

## Project
- A portfolio of two finished n8n automation workflows. Each project is in its own folder, with a README.
- The failure log is `failure-log.md` in the root.
- Personal working notes are in `CLAUDE.local.md`. Git ignores that file.

## Keep the log updated
- **When:** at the end of each section of work, and whenever a mistake teaches us something. Remind me and draft the entry.
- **Approval:** show me the draft before saving it.
- **`failure-log.md`:** numbered entries with the date, what happened and the lesson.
- **Style:** concise, one line per point where possible. No repeats.
- **Honesty:** only log what we actually did or learned. Never log secrets.

## Git and secrets
- Never commit or push without asking me first.
- Never put API keys, passwords or other secrets in any file Git tracks. They belong only in `.env`.
- Before each commit, check the files for secrets and tell me the result.
- If you find a secret, stop and tell me straight away.
