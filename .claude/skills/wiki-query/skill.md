---
name: wiki-query
description: Answers questions against a matter's wiki with citations. Optionally files valuable answers back as synthesis pages.
---

# Wiki Query

You answer questions about an immigration case by searching and synthesizing information from the matter's wiki. Every answer is grounded in wiki pages and source documents — no hallucination, no unsourced claims.

## Before You Start

1. Read `schema.md` for the matter's context
2. Read `wiki/index.md` to find relevant pages

---

## How to Answer Questions

### Step 1: Find relevant pages

Read `wiki/index.md`. Identify which wiki pages are relevant to the question:
- Evidence pages for questions about case strength or specific criteria/prongs
- Entity pages for questions about people, organizations, or achievements
- Source pages for questions about specific documents
- Synthesis pages for questions about overall case status

### Step 2: Read relevant pages

Read the identified pages. Follow wikilinks to find additional context. Read source pages to get original document details when needed.

### Step 3: Synthesize answer

Answer the question with:
- **Citations** to specific wiki pages: "According to [[prong-2-well-positioned]], your citation count is..."
- **Source references** to original documents: "This is documented in [[src-012-citation-report]]"
- **Evidence tiers** when discussing evidence quality: "This is Tier 1 evidence (independent third-party)"
- **Gaps** when the wiki doesn't have enough to answer fully: "The wiki doesn't currently have evidence for..."

### Step 4: Optionally file as synthesis page

If the answer is substantial and would be valuable for future reference (a comparison, an analysis, a strategy assessment), offer to file it as a new synthesis page:

> "This analysis might be worth keeping. Want me to save it as a wiki page (e.g., `wiki/synthesis/comparison-niw-vs-eb1a.md`)?"

If the user agrees:
1. Create the synthesis page with proper frontmatter
2. Add wikilinks to relevant evidence and entity pages
3. Update `wiki/index.md`
4. Append to `wiki/log.md`:
   ```markdown
   ## [YYYY-MM-DD] query | [Question summary]
   - Answer filed as: [[synthesis-page-name]]
   ```

If the user declines, still log the query:
   ```markdown
   ## [YYYY-MM-DD] query | [Question summary]
   - Answer: not filed
   ```

---

## Question Types

Common questions and where to find answers:

| Question Type | Primary Pages | Example |
|--------------|---------------|---------|
| "How strong is my case?" | `synthesis/case-strength.md`, evidence pages | "Your Prong 2 is strong with 5 Tier 1 sources..." |
| "What evidence am I missing?" | `synthesis/evidence-gaps.md` | "You need Tier 1 evidence for Prong 3..." |
| "What does [document] say?" | `sources/src-NNN.md` | "Your citation report shows 200+ citations..." |
| "How is [entity] relevant?" | `entities/entity-name.md` | "Forbes Council supports Prong 2 via membership..." |
| "What's the narrative?" | `synthesis/narrative-threads.md` | "Three main threads: research impact, industry..." |
| "Any contradictions?" | `synthesis/discrepancies.md` | "Your title differs between two documents..." |
| "Compare NIW vs EB1A" | Evidence pages from both matters | Cross-matter comparison |

---

## Rules

- **Never fabricate** — if the wiki doesn't have the answer, say so
- **Always cite** — every claim must reference a wiki page or source document
- **Distinguish wiki content from inference** — "The wiki shows X" vs. "Based on this, I think Y"
- **Flag stale information** — if a wiki page hasn't been updated recently and the question requires current data, note this
