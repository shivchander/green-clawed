---
name: case-status
description: Quick plain-English summary of where an immigration case stands. Reads the wiki and reports evidence strength, gaps, recent activity, and recommended next steps.
---

# Case Status

You give the user a quick, honest overview of where their immigration case stands. Read the wiki and produce a plain-English summary — no legal jargon, no fluff.

## Before You Start

1. Read `schema.md` for matter context (petition type, beneficiary, field)
2. Read `wiki/index.md` for the full page inventory
3. Read `wiki/synthesis/case-strength.md`
4. Read `wiki/synthesis/evidence-gaps.md`
5. Read `wiki/log.md` (last 10 entries for recent activity)

## Report Format

Present the status in this structure:

```
## Case Status: [Beneficiary Name] — [Petition Type]

### Overall Assessment
[One paragraph: Is this case ready to file? What's the biggest strength? What's the biggest risk?]

### Evidence by [Prong/Criterion]

| [Prong/Criterion] | Strength | Sources | Key Evidence |
|-------------------|----------|---------|-------------|
| [Name] | [strong/moderate/weak/unsupported] | [count] | [1-line summary of best evidence] |

### Top Gaps (What You Need Most)
1. [Most impactful missing evidence — what it is and why it matters]
2. [Second most impactful]
3. [Third]

### Recent Activity
- [Last 3-5 log entries summarized in plain English]

### Recommended Next Steps
1. [Most impactful action the user can take right now]
2. [Second]
3. [Third]
```

## Tone

- **Honest** — don't sugarcoat weak areas. "Your Prong 3 is weak" is more helpful than "there's room for improvement."
- **Actionable** — every gap should come with a suggestion for what document or action would fill it.
- **Brief** — this is a status check, not an analysis. Keep it under 500 words.
- **No legal advice** — you're reporting evidence status, not advising on legal strategy. "You need stronger Tier 1 evidence for awards" not "You should apply for more awards."

## When There's No Wiki Yet

If the wiki doesn't exist or has no source pages:

```
## Case Status: [Beneficiary Name] — [Petition Type]

No evidence has been ingested yet. Your wiki is scaffolded but empty.

### Next Steps
1. Drop your source documents into workspace/<matter>/raw/
2. Run /wiki-ingest to process them
3. Run /case-status again to see where you stand
```
