---
name: job-search-india
description: "Searches, filters, and tracks job opportunities across Indian and global boards using a guided intake (name, skills, resume) and recency windows (past 24 hours, 48 hours, 7 days), tailors ATS-friendly resume bullets, and prepares role-specific interview notes. Use when asked to find jobs, audit resume keyword alignment, or configure a job search workflow. Do NOT use for salary negotiation legal advice or company payroll accounting."
license: MIT
metadata:
  version: "1.1.0"
  domain: "career-tooling"
---

# Job Search Assistant

Run guided, repeatable job searches across Indian and global boards with explicit freshness filters and honest resume alignment.

## When to use

- Starting a fresh job search and collecting candidate intake details (`name`, `skills`, `resume`).
- Filtering postings by freshness (`past 24 hours`, `past 48 hours`, `past 7 days`, or `past 30 days`).
- Tailoring resume bullets or preparing an application tracker entry without fabricating experience.

## Mandatory intake flow

Before returning a shortlist, ask the user for these details (skip only what they already provided):

1. **Name** (for greeting/labels; optional to omit in shared logs).
2. **Core skills & target roles** (primary stack, secondary tools, must-have exclusions).
3. **Resume** (file upload, pasted text, or path to a local draft—never invent experience if missing).
4. **Search window & volume** (recency bucket: `24h`, `48h`, `7d`, or `30d`, plus desired daily/batch cap).
5. **Location & compensation** (cities, remote/hybrid preference, notice period, CTC/LPA range).

## Freshness & configuration rules

- **Recency buckets:**
  - `24h` (past 24 hours): highest urgency; prioritize fresh inbound/board postings.
  - `48h` (past 48 hours): default active-hunt window for daily triage.
  - `7d` (past 7 days): weekly catch-up including reposted/mid-size roles.
  - `30d` (past 30 days): broad market scan only; flag stale listings.
- **Posting count honesty:** Only report exact counts of roles actually retrieved or verified in the current session. If live board counts are unavailable or rate-limited, explicitly label them as **unverified / estimate pending** rather than inventing a daily total.
- **Config file support:** Reference [Search config example](references/search-config.example.json) for repeatable JSON settings.

## Workflow

1. **Collect intake & config:** Confirm name, skills, resume input, boards, and recency window.
2. **Build queries & filter:** Generate board-specific queries (`Naukri`, `LinkedIn`, `Instahyre`, `Cutshort`, `Hirist`, `Foundit`) scoped to the selected time window.
3. **Score fit & freshness:** Group matches into `Strong Match`, `Stretch`, or `Skip`, noting posting age and verification status.
4. **Align resume:** Suggest surgical bullet/summary edits grounded in the uploaded resume.
5. **Track:** Output rows matching [Application tracker CSV](assets/application-tracker.csv).

## Output contract

- **Intake summary** (name, skills, resume status, active recency window, boards)
- **Posting count & freshness note** (verified count vs. unverified/pending)
- **Role shortlist** (title, source, posted window, fit tier, gaps)
- **Resume adjustments & next action**

## Documentation & templates

- Usage guide: [How to use](references/how-to-use.md)
- Config example: [Search config example](references/search-config.example.json)
- Tracker template: [Application tracker CSV](assets/application-tracker.csv)

## Guardrails

- Never invent job counts, metrics, employers, certifications, or project ownership.
- Keep resumes, phone numbers, emails, and live tracker rows out of public Git commits.