# Green Clawed — AI Immigration Attorney

Skills and knowledge base for immigration petition work. For attorneys and self-petitioning candidates. Covers O-1A, EB-1A, and EB-2 NIW.

## Knowledge Base — READ THIS FIRST

**Before drafting any petition, read the relevant knowledge files.** They contain best practices, evidence hierarchies, and argument patterns distilled from real cases.

```
knowledge/
├── overview-o1a-eb1a.md       # O-1A/EB-1A standard, Kazarian two-step, adjudicator behavior
├── overview-niw.md            # NIW standard, Dhanasar three-prong, letter structure
├── criteria/                  # O-1A/EB-1A criteria (used by o1-petition-narrative)
│   ├── 01-awards.md
│   ├── 02-membership.md
│   ├── 03-published-material.md
│   ├── 04-original-contributions.md
│   ├── 05-scholarly-articles.md
│   ├── 06-critical-employment.md
│   ├── 07-high-remuneration.md
│   └── 08-judging.md
├── prongs/                    # NIW Dhanasar prongs (used by niw-petition-narrative)
│   ├── 01-substantial-merit.md
│   ├── 02-well-positioned.md
│   └── 03-national-interest-balance.md
├── evidence-hierarchy.md      # Universal evidence weighting (Tier 1-4)
├── argument-patterns.md       # Reusable argument structures
└── uscis-policy-alerts.md     # Key policy citations (PA-2022-03, Kazarian, Dhanasar)
```

**When to read what:**
- Drafting O-1A/EB-1A → read `overview-o1a-eb1a.md` + all relevant `criteria/` files + `argument-patterns.md`
- Drafting NIW → read `overview-niw.md` + all `prongs/` files + `argument-patterns.md`
- Any petition → read `evidence-hierarchy.md` + `uscis-policy-alerts.md`

## Getting Started

1. Clone the repo and open in Claude Code (or Obsidian with the terminal plugin)
2. Run `/init-matter` — follow the prompts to set up your case
3. Drop your source documents into `workspace/<matter>/raw/`
4. Run `/wiki-ingest` — Claude reads your documents and builds your case wiki
5. Run `/case-status` — see where your case stands
6. When ready, run the appropriate petition narrative skill to draft your petition

## Wiki Structure

Each matter gets a persistent wiki under `workspace/<matter>/wiki/`:

```
wiki/
├── index.md       — Master index of all pages
├── log.md         — Chronological operation log
├── sources/       — One page per source document
├── entities/      — People, orgs, publications, awards
├── evidence/      — Grouped by criterion (EB1A) or prong (NIW)
├── synthesis/     — Case strength, gaps, narrative threads
└── drafts/        — Generated petitions, letters, audit reports
```

The wiki compounds over time — every document you add and every question you ask makes it richer. Browse it in Obsidian's graph view to see your case structure.

## Skills

| Skill | What It Does |
|-------|-------------|
| `init-matter` | Guided setup for a new case — asks petition type, creates directory structure, copies schema, scaffolds wiki |
| `wiki-ingest` | Reads source documents from raw/, creates/updates wiki pages. Configurable supervised vs autonomous. Replaces document-summary-arrangement |
| `wiki-query` | Answers questions against the wiki with citations. Optionally files answers as synthesis pages |
| `wiki-lint` | Health-checks the wiki — orphan pages, broken links, stale evidence, gaps |
| `case-status` | Quick plain-English summary of where your case stands |
| `case-strength-assessor` | Reads wiki evidence pages, produces frank assessment of criteria/prong strength |
| `o1-petition-narrative` | Drafts O-1A/O-1B petition from wiki evidence and entity pages |
| `eb1a-petition-narrative` | Drafts EB-1A petition — stricter than O-1A, adds sustained acclaim |
| `niw-national-importance-research` | Researches gov sources for NIW national importance argument |
| `niw-petition-narrative` | Drafts EB-2 NIW self-petition from wiki (Dhanasar framework) |
| `expert-letter-drafter` | Drafts expert/reference letters, assigns criteria to experts |
| `petition-audit` | Audits petition drafts against wiki evidence for accuracy |
| `rfe-response-drafter` | Analyzes USCIS RFE, drafts point-by-point response |

## Workflow

```
New matter → /init-matter → workspace/<matter>/ created with schema + wiki scaffold
                                    ↓
Source documents → raw/ → /wiki-ingest → wiki/ (sources, entities, evidence, synthesis)
                                    ↓
         /case-status or /wiki-query → plain-English case overview
                                    ↓
    knowledge/ → /niw-petition-narrative     → wiki/drafts/  ─┐
               → /o1-petition-narrative       → wiki/drafts/  ─┤
               → /eb1a-petition-narrative     → wiki/drafts/  ─┤→ /petition-audit → wiki/synthesis/
               → /expert-letter-drafter       → wiki/drafts/  ─┘
                                    ↓
              /wiki-lint → periodic health check
```

## Key Rules

- **Every claim backed by evidence** — document exhibit or verified web source, no exceptions
- **No fabrication** — if it's not in the documents, don't invent it
- **No client PII in knowledge/** — all case lessons must be anonymized
- **Lawyer decides** — skills produce drafts for attorney review, not legal advice

## workspace/

Gitignored. Client work goes here: `workspace/<matter-name>/`. Never commit client data.
