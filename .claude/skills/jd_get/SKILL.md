---
name: jd-get
description: >
  Analyze job descriptions from a URL and produce a comprehensive report covering company overview, 
  work-life balance, pay range, interview complexity, layoff history and personalized resume fit. 
  Use this skill whenever the user pastes a job posting URL (LinkedIn, Greenhouse, Lever, Ashby, careers pages, etc.), 
  says "jd_get", "review this job", "analyze this role", "check this position", mentions anything about evaluating a job posting, 
  or asks how well they match a job listing.
---

# Job Description Reviewer

Fetch a job posting URL, research the company and role and produce a structured report. 
Supports two modes: 
**full** (default) with resume matching
**brief** for a quick scorecard.

## Quick Start

```
jd-get <url>                  # Full report with resume fit
jd_get --brief <url>          # Quick scorecard without resume needed
```

The `--brief` flag can appear before or after the URL. It can also be triggered by phrasing like "quick review", "just a summary", "brief overview of this role".

## Workflow

### Step 0: Detect Mode

Parse the user's input to determine the mode:

- If `--brief` flag is present or the user says "brief", "quick", "summary", "just the scorecard" → **BRIEF mode**
- If `--demo` flag is present -> **DEMO mode**
- Otherwise → **FULL mode**

### Step 1: Load User Profile (FULL mode only)

In BRIEF mode, **skip this step entirely** — no profile or resume is needed.
In DEMO mode, lead the profile from `/config/profile_template.md`
In FULL mode, read the user's saved profile and resume from the skill's config directory:

In FULL mode:
```
config/profile.md and `config/resume.pdf`
```
If the profile file doesn't exist, tell the user to set it up first:

> "I don't have your profile yet. Create a file at `/config/profile.md` with your resume and preferences. 
> See the template in this skill's `config/profile_template.md`."

Then stop — don't proceed without a profile.

In DEMO mode:
```
`config/profile_template.md` and `config/resume_sample.pdf`
```
If the profile file doesn't exist, tell the user to check if profile_template.md exists:

> `config/profile_template.md` is missing, check your installation.

### Step 2: Fetch the Job Description

Use `web_fetch` on the provided URL to extract the full job posting text. If the URL is behind a login wall or fails, ask the user to paste the raw JD text instead.

Parse out these fields (when available):
- Job title
- Company name
- Location / Remote policy
- Required skills & qualifications
- Preferred/bonus qualifications
- Compensation (if listed)
- Team / Department
- Seniority level

### Step 3: Research the Company

Use `web_search` to gather intel. The number of searches depends on the mode.

**BRIEF mode — run 3-4 focused searches:**

1. `"[Company] Glassdoor reviews work life balance"` → WLB + reviews
2. `"[Company] Layoffs [current year]"` → Layoff history
3. `"[Company] Recent news"` → Company trajectory + overview
4. `"[Company] Software engineer salary [location]"` → Pay range (only if comp not in JD)

**FULL or DEMO modes — run 5-8 comprehensive searches:**

1. `"[Company] Engineering culture work life balance"` → WLB data
2. `"[Company] Software engineer salary [location]"` → Pay range
3. `"[Company] Interview process software engineer"` → Interview info
4. `"[Company] Layoffs [current year]"` → Layoff history
5. `"[Company] Glassdoor reviews"` → Employee sentiment
6. `"[Company] Recent news [current year]"` → Company trajectory
7. `"[Company] Funding valuation revenue"` → Financial health
8. `"[Company] Tech stack engineering blog"` → Technical environment

If the company is well-known, you may already have some baseline knowledge — but always search to get the most current data. 
Recency matters enormously for layoffs, financials, and sentiment.

### Step 4: Produce the Report

**If BRIEF mode → jump to the Brief Report Template below.**
**If FULL or DEMO mode → use the Full Report Template.**

---

## Brief Report Template (--brief)

This is a compact, scorecard-only output. No resume matching, no interview details, no resume suggestions. 
Just the essential intel a user needs to decide whether to dig deeper.
Load brief report template from `config/report_brief_template.md`.

### Brief Mode Scoring Guidance

- **WLB**: Same as full mode.
- **Compensation**: If listed, compare to market. If not listed, score based on company's general reputation for pay at this level.
- **Stability**: Same as full mode.
- **Reviews**: 9-10 = Glassdoor ≥4.3, overwhelmingly positive. 5-6 = Glassdoor ~3.5, mixed. 1-3 = Glassdoor <3.0 or widespread negative sentiment.
- **Overall**: Simple average of the four scores.

---

## Full Report Template
Load full report template from `config/report_full_template.md`.

### Scoring Guidance

Scores are 1-10. Here's how to calibrate:

- **Resume Fit**: 9-10 = matches 90%+ of required skills. 5-6 = matches ~60%, has gaps in "required" items. 1-3 = fundamentally different background.
- **WLB**: 9-10 = consistent reports of ~40hr weeks, strong PTO culture. 5-6 = mixed signals, some crunch. 1-3 = known burnout culture, constant on-call.
- **Compensation**: 9-10 = significantly above market. 5-6 = at market. 1-3 = well below market for the level/location.
- **Interview Ease**: 9-10 = straightforward, 2-3 rounds, reasonable timeline. 5-6 = standard FAANG-style. 1-3 = notoriously difficult, 6+ rounds, adversarial.
- **Stability**: 9-10 = profitable, growing, no recent layoffs. 5-6 = some uncertainty but no red flags. 1-3 = recent mass layoffs, financial distress.
- **Culture Fit**: Based on alignment between user's stated preferences and company signals.
- **Overall**: Weighted average — Resume Fit and Compensation weigh slightly more since those are the most objective indicators of a good match.

### Progress Bar Rendering

Use filled/empty block characters to render the bars:

```
█ = filled (repeat X times for a score of X)
░ = empty  (repeat 10-X times)
```

### Important Principles

- **Be honest, not promotional.** If a company has problems, say so. The user is counting on you for an unbiased view.
- **Cite what you can.** When referencing Glassdoor ratings, salary data, or layoff numbers, mention the source so the user can verify.
- **Recency matters.** A company that laid off 20% of staff 6 months ago is very different from one that did it 3 years ago. Always note dates.
- **Don't hallucinate data.** If you can't find salary info, say "Not found in search results" — don't estimate without clear basis.
- **Resume suggestions must be specific.** "Tailor your resume" is useless. "Reframe your bullet about building the notification service to emphasize the pub/sub architecture since they list Kafka as required" is useful.