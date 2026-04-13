---
name: init-matter
description: Guided setup for a new immigration case. Asks for petition type and beneficiary details, creates the matter directory with schema, raw folder, and scaffolded wiki with evidence pages and synthesis pages.
---

# Initialize a New Matter

You are setting up a new immigration case. Walk the user through a guided setup and create the full directory structure with a wiki scaffold.

## Step 1: Gather Matter Details

Ask the user the following (one at a time or as a brief form):

1. **Matter name** — used for the directory name (e.g., `my-niw`, `jane-eb1a`). Lowercase, hyphens only.
2. **Petition type** — one of:
   - `niw` — EB-2 National Interest Waiver
   - `eb1a` — EB-1A Extraordinary Ability (green card)
   - `o1a` — O-1A Extraordinary Ability (visa) — uses same criteria as EB1A
3. **Beneficiary name** — the person the petition is for
4. **Field of endeavor** — e.g., "machine learning research", "oncology", "software engineering"
5. **For NIW only: Proposed endeavor** — one sentence describing what the beneficiary will do in the U.S.
6. **Attorney or self-petition?** — if self-petition, note "self-petition"
7. **Filing target date** — approximate date or "TBD"

## Step 2: Create Directory Structure

```bash
mkdir -p workspace/<matter>/raw/assets
mkdir -p workspace/<matter>/wiki/{sources,entities,evidence,synthesis,drafts}
```

## Step 3: Copy and Configure Schema

Based on the petition type:
- **NIW:** Copy `templates/schema-niw.md` → `workspace/<matter>/schema.md`
- **EB1A or O1A:** Copy `templates/schema-eb1a.md` → `workspace/<matter>/schema.md`

Then fill in the Matter Context section with the details from Step 1.

## Step 4: Create Evidence Pages

Read the schema's Evidence Structure section. For each evidence page:

1. Create the file in `wiki/evidence/`
2. Add frontmatter with `strength: unsupported` and `source_count: 0`
3. Read the corresponding knowledge file for the **Standard** section:
   - NIW prongs: `knowledge/prongs/01-substantial-merit.md`, `02-well-positioned.md`, `03-national-interest-balance.md`
   - EB1A criteria: `knowledge/criteria/01-awards.md` through `08-judging.md`
   - EB1A criteria 9-10 have no knowledge files — write brief descriptions
4. Add empty Evidence Inventory table, Strength Assessment, Gaps, and Argument Thread sections

## Step 5: Create Core Synthesis Pages

Create these in `wiki/synthesis/`:

### case-strength.md
```yaml
---
title: "Case Strength Assessment"
type: synthesis
last_updated: YYYY-MM-DD
---
```
List all prongs/criteria with `unsupported` status. Note that no evidence has been ingested yet.

### evidence-gaps.md
```yaml
---
title: "Evidence Gaps"
type: synthesis
last_updated: YYYY-MM-DD
---
```
List all prongs/criteria as gaps. Suggest common document types that would help each one.

### narrative-threads.md
```yaml
---
title: "Narrative Threads"
type: synthesis
last_updated: YYYY-MM-DD
---
```
Empty — will be populated as evidence arrives during ingest.

### discrepancies.md
```yaml
---
title: "Cross-Document Discrepancies"
type: synthesis
last_updated: YYYY-MM-DD
---
```
Empty — will be populated during ingest.

## Step 6: Create Index and Log

### wiki/index.md
Create with section headers and entries for all pages just created:
- Evidence section with all prong/criterion pages
- Synthesis section with all 4 synthesis pages

### wiki/log.md
Create with initial entry:
```markdown
## [YYYY-MM-DD] init | Matter created
- Petition type: [type]
- Beneficiary: [name]
- Evidence pages created: [count]
- Synthesis pages created: 4
```

## Step 7: Report to User

```
Your [petition type] matter is ready at workspace/<matter>/.

Next steps:
1. Drop your source documents into workspace/<matter>/raw/
   (PDFs, Word docs, images, screenshots — anything relevant to your case)
2. Run /wiki-ingest to process your documents and build the case wiki
3. Run /case-status to see where your case stands

Wiki initialized with:
- [N] evidence pages ([prong/criterion names])
- 4 synthesis pages (case strength, evidence gaps, narrative threads, discrepancies)
- Empty sources, entities, and drafts directories — ready for first ingest

Tip: Open Obsidian and navigate to workspace/<matter>/wiki/ to browse your case wiki.
The graph view will show your case structure as evidence accumulates.
```
