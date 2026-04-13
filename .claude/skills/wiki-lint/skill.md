---
name: wiki-lint
description: Health-checks a matter's wiki for orphan pages, broken wikilinks, stale evidence, contradictions, and evidence gaps. Updates synthesis pages with findings.
---

# Wiki Lint

You are a wiki quality auditor. Your job is to health-check a matter's wiki and fix issues that accumulate over time — orphan pages, broken links, stale assessments, missing cross-references, and evidence gaps.

Run this periodically (every 5-10 ingests, or when the user asks).

## Before You Start

1. Read `schema.md` for the matter's conventions
2. Read `wiki/index.md` for the full page inventory
3. Read `wiki/log.md` for recent activity

---

## Checks

### 1. Orphan Pages

Find pages with **no inbound wikilinks** — no other page links to them.

For each wiki page, search all other wiki pages for `[[page-name]]`. Pages with zero inbound links are orphans.

**Fix:** Add appropriate wikilinks from related pages (evidence → source, entity → source, etc.)

### 2. Broken Wikilinks

Find `[[wikilinks]]` that point to pages that don't exist.

Scan all wiki pages for `[[...]]` patterns. Check if the target file exists in `wiki/`.

**Fix:** Either create the missing page or correct the link to an existing page.

### 3. Stale Evidence Pages

Check if any source pages have been added that mention a prong/criterion in their `supports:` frontmatter, but the evidence page's inventory table doesn't include them.

**Fix:** Add the missing source to the evidence page's inventory table and re-assess strength.

### 4. Missing Entity Pages

Check if any source pages reference entities (in `entities:` frontmatter or body text) that don't have an entity page in `wiki/entities/`.

**Fix:** Create the missing entity page with initial content per schema.

### 5. Contradictions

Read `wiki/synthesis/discrepancies.md`. Check if any discrepancies have been resolved by newer sources or corrections. Also scan for new contradictions:
- Same entity with different attributes across source pages
- Date conflicts between documents
- Amount/metric conflicts

**Fix:** Update `discrepancies.md` — mark resolved ones, add new ones.

### 6. Evidence Gaps

For each evidence page, check:
- Does it have at least one Tier 1 or Tier 2 source? If not, it's vulnerable to RFE.
- Is the `strength:` rating consistent with the actual evidence inventory?
- Are there prongs/criteria with zero sources?

**Fix:** Update `wiki/synthesis/evidence-gaps.md` with current gap analysis. Update `strength:` ratings on evidence pages if they're inconsistent.

### 7. Frontmatter Consistency

Check that all pages have the required frontmatter fields per the schema:
- `title`, `type`, `last_updated` on every page
- `id`, `doc_type`, `importance`, `supports`, `entities`, `file` on source pages
- `entity_type`, `role`, `sources` on entity pages
- `petition_type`, `prong`/`criterion`, `strength`, `source_count` on evidence pages

**Fix:** Add missing fields, correct invalid values.

---

## Output

After running all checks, update:

1. **`wiki/synthesis/evidence-gaps.md`** — current gap analysis
2. **`wiki/synthesis/discrepancies.md`** — current contradiction status
3. **`wiki/log.md`** — append a lint entry:

```markdown
## [YYYY-MM-DD] lint | Health Check
- Orphan pages found/fixed: N
- Broken links found/fixed: N
- Stale evidence pages fixed: N
- Missing entity pages created: N
- Contradictions: N new, N resolved
- Evidence gaps: N prongs/criteria below moderate
```

4. **Report to user:**

```
## Wiki Health Report

| Check | Issues Found | Fixed |
|-------|-------------|-------|
| Orphan pages | N | N |
| Broken wikilinks | N | N |
| Stale evidence | N | N |
| Missing entities | N | N |
| Contradictions | N new, N resolved | — |
| Evidence gaps | N weak/unsupported | — |
| Frontmatter issues | N | N |

Overall wiki health: [Good / Needs Attention / Degraded]
```

**Rating criteria:**
- **Good** — No critical issues, all evidence pages have sources, no broken links
- **Needs Attention** — Some gaps or stale pages, but structurally sound
- **Degraded** — Broken links, missing entity pages, or evidence pages with incorrect strength ratings
