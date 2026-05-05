# jd-get

A Claude skill that turns any job posting URL into a structured, opinionated report — so you can decide whether a role is worth your time before you write a single line of a cover letter.

## What it does

Paste a job URL. `jd-get` fetches the posting, researches the company and role, and produces a report covering:

- **Company overview** — what they do, stage, recent signals
- **Work–life balance** — surfaced from public reviews and reporting
- **Pay range** — posted comp or market estimates when not disclosed
- **Interview complexity** — process length, rounds, known patterns
- **Layoff history** — recent RIFs, hiring freezes, headcount trajectory
- **Resume fit** *(full mode)* — personalized match against your resume

## Quick start

```bash
jd-get <url>                  # Full report with resume fit
jd-get --brief <url>          # Quick scorecard, no resume needed
```
If `--demo` flag is present -> **DEMO mode**

## Modes

### Full (default)
The complete report, including a personalized resume-fit section that scores how well your background matches the role and flags gaps worth addressing in the application.

### Brief
A quick scorecard. Use when you're triaging a stack of postings and just want a fast read on whether a role is worth a deeper look. No resume required.
