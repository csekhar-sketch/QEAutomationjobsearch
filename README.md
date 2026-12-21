# Repository Skills

Reusable agent skills for GitHub Copilot, Copilot CLI, and compatible agents live under `.github/skills/<skill-name>/`.

## Available skills

| Skill | Purpose | Key files |
| --- | --- | --- |
| `job-search-india` | Guided job intake, freshness windows (`24h`–`30d`), resume alignment, and application tracking | `job-search-india/SKILL.md`, `job-search-india/references/`, `job-search-india/assets/` |

## Install in another repository

Copy the skill folder into your target repository's `.github/skills/` directory:

```bash
mkdir -p .github/skills
cp -R path/to/repo/.github/skills/job-search-india .github/skills/
