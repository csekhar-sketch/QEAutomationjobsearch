# How to use `job-search-india`

## What this skill does

This skill runs a structured job search workflow across Indian and global boards:
- Collects candidate intake details (`name`, `skills`, `resume`, preferences) before shortlisting.
- Applies freshness filters (`24h`, `48h`, `7d`, and `30d`) and separates verified counts from unverified estimates.
- Maps resume bullets to role requirements without fabricating claims and exports tracker-ready rows.

## Intake prompts to answer

When starting a search, provide only what applies (skip anything already shared):

1. **Name:** Preferred name for labels/notes (omit in public logs).
2. **Skills & target roles:** Primary stack, secondary tools, and must-exclude keywords.
3. **Resume:** Uploaded file, pasted summary/bullets, or local draft reference.
4. **Recency & batch size:** `24h`, `48h`, `7d`, or `30d` plus max roles per run.
5. **Location & CTC:** Preferred cities, remote/hybrid mode, notice period, and LPA range.

## Recency windows & configuration

Configure defaults in [Search config example](search-config.example.json) (copy it locally as a private draft before adding personal details):

| Window | Best use | Notes |
| --- | --- | --- |
| `24h` | Daily fast check | Highest urgency; expect smaller verified pools |
| `48h` | Default active hunt | Balances freshness and role volume |
| `7d` | Weekly catch-up | Includes reposted and slower-indexed listings |
| `30d` | Market scan | Flag older postings as potentially closed |

- **Count accuracy:** Report exact verified counts from the current session; mark missing live-board totals as unverified rather than guessing daily post counts.

## Daily workflow

1. **Prepare config:** Adjust `search.recency_window`, `search.boards`, `search.locations`, and `compensation` in your local copy of [Search config example](search-config.example.json).
2. **Run intake & shortlist:** Share your resume and target window to get `Strong Match`, `Stretch`, and `Skip` groups.
3. **Tailor & track:** Apply surgical resume edits and log rows into a local copy of [Application tracker CSV](../assets/application-tracker.csv).

## Prompt examples

- "Use my 48h config for Hyderabad and remote roles; here is my name, skills, and pasted resume."
- "Audit this JD against my uploaded resume and list missing keywords without inventing experience."
- "Format these 3 shortlisted roles as CSV rows using `assets/application-tracker.csv`."

## Privacy & Git hygiene

- Keep resumes, phone numbers, emails, API keys, and live tracker rows out of shared Git branches.
- Only commit sanitized templates and documentation under `.github/skills/job-search-india/`.