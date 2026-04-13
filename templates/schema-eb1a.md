# Wiki Schema — EB-1A (Extraordinary Ability)

## Matter Context

| Field | Value |
|-------|-------|
| **Petition type** | EB-1A |
| **Beneficiary name** | _fill in_ |
| **Field of endeavor** | _fill in_ |
| **Attorney / preparer** | _fill in_ |
| **Filing target date** | _fill in (YYYY-MM-DD)_ |

---

## Wiki Conventions

### Page Naming

All wiki page filenames use **lowercase**, **hyphens for spaces**, and **no special characters**.

| Page Type | Pattern | Example |
|-----------|---------|---------|
| Source | `src-NNN-short-description.md` | `src-001-offer-letter-google.md` |
| Entity (person) | `person-name.md` | `person-jane-smith.md` |
| Entity (organization) | `org-name.md` | `org-national-institutes-health.md` |
| Entity (publication) | `pub-short-title.md` | `pub-nature-medicine-2024.md` |
| Entity (award) | `award-name.md` | `award-nsf-career.md` |
| Evidence (EB1A criterion) | `criterion-NN-short-name.md` | `criterion-04-original-contributions.md` |
| Synthesis | descriptive name | `case-strength.md` |
| Draft | descriptive name with version | `eb1a-petition-letter-v1.md` |

### Cross-References

Use Obsidian wikilinks throughout the wiki:

- **Basic link:** `[[page-name]]`
- **Display text:** `[[page-name|display text]]`

**Linking rules (mandatory):**
- Every source page MUST link to its evidence pages and entity pages
- Every evidence page MUST link back to its source pages
- Every entity page MUST link to its source pages

### Frontmatter

All wiki pages MUST have YAML frontmatter with at minimum:

```yaml
---
title: "Page Title"
type: source | entity | evidence | synthesis | draft
last_updated: YYYY-MM-DD
---
```

---

## Page Type Definitions

### Source Page

**Location:** `wiki/sources/`

**Frontmatter template:**
```yaml
---
id: src-NNN
title: "Document title"
type: source
doc_type: support-letter | funding-document | uscis-form-rfe | uscis-form | award-certificate | employment-record | identity-document | publication | membership-evidence | judging-evidence | evidence-screenshot | government-source | other
date: YYYY-MM-DD
author: "Author or issuing organization"
importance: key | corroborating | low-value
supports: [criterion-01, criterion-04, criterion-06]
entities: [entity-slug-1, entity-slug-2]
file: "raw/original-filename.pdf"
last_updated: YYYY-MM-DD
---
```

**Body structure:**

```markdown
## Summary
One-paragraph plain-language summary of the document.

## Key Details
- Bullet list of specific facts, figures, dates, and quotes extracted from the document.

## Supports
- [[criterion-04-original-contributions]] — what this document proves for Criterion 4
- [[criterion-06-critical-employment]] — what this document proves for Criterion 6

## Entities
- [[person-name]] — role or relationship
- [[org-name]] — role or relationship

## Flags
- Any issues: missing dates, redacted info, contradictions with other sources.
```

### Entity Page

**Location:** `wiki/entities/`

**Frontmatter template:**
```yaml
---
title: "Entity Name"
type: entity
entity_type: person | organization | publication | award | company
role: petitioner | expert | employer | recommender | other
sources: [src-001, src-002]
last_updated: YYYY-MM-DD
---
```

**Body structure:**

```markdown
## Overview
Brief description of the entity and their relevance to the petition.

## Evidence Connections
- [[criterion-04-original-contributions]] — how this entity relates to Criterion 4
- [[criterion-06-critical-employment]] — how this entity relates to Criterion 6

## Source Documents
- [[src-001-document-name]] — what this source says about the entity
- [[src-002-document-name]] — what this source says about the entity
```

### Evidence Page

**Location:** `wiki/evidence/`

**Frontmatter template:**
```yaml
---
title: "Criterion N — Name"
type: evidence
petition_type: eb1a
criterion: N
strength: strong | moderate | weak | unsupported
source_count: N
last_updated: YYYY-MM-DD
---
```

**Body structure:**

```markdown
## Standard
Legal standard for this criterion from knowledge files. Reference: `knowledge/criteria/0N-*.md`

## Evidence Inventory

| # | Source | Tier | Key Fact | Weight |
|---|--------|------|----------|--------|
| 1 | [[src-001-doc-name]] | Tier 1 | Specific fact | strong |
| 2 | [[src-005-doc-name]] | Tier 2 | Specific fact | moderate |

## Strength Assessment
Overall assessment: **strong / moderate / weak / unsupported**

Reasoning for the assessment.

## Gaps
- Missing evidence that would strengthen this criterion.
- Specific document types or data points to obtain.

## Argument Thread
Draft narrative thread for this criterion, connecting the evidence into a persuasive argument.
```

### Synthesis Page

**Location:** `wiki/synthesis/`

**Frontmatter template:**
```yaml
---
title: "Page title"
type: synthesis
last_updated: YYYY-MM-DD
---
```

### Draft Page

**Location:** `wiki/drafts/`

**Frontmatter template:**
```yaml
---
title: "Draft title"
type: draft
skill: eb1a-petition-narrative | expert-letter-drafter | rfe-response-drafter
version: 1
last_updated: YYYY-MM-DD
---
```

---

## Document Type Taxonomy

| doc_type | Ingest Mode | Examples |
|----------|-------------|----------|
| `support-letter` | **supervised** | Expert letter, employer letter, peer letter |
| `funding-document` | **supervised** | SAFE, term sheet, cap table, 409A valuation |
| `uscis-form-rfe` | **supervised** | RFE notice, NOID |
| `uscis-form` | autonomous | I-129, I-140, I-797, G-28, I-907 |
| `award-certificate` | autonomous | Award, prize, certificate of achievement |
| `employment-record` | autonomous | Offer letter, verification letter, pay stub, W-2 |
| `identity-document` | autonomous | Passport, visa, I-94, I-20, diploma |
| `publication` | autonomous | Journal article, conference paper, media coverage |
| `membership-evidence` | autonomous | Acceptance letter, profile page, welcome email |
| `judging-evidence` | autonomous | Invitation to review, scoresheet, confirmation |
| `evidence-screenshot` | autonomous | Screenshot of email, webpage, social media |
| `government-source` | autonomous | BLS data, NIH report, NSF funding data |
| `other` | **supervised** | Anything not fitting above categories |

**Ingest modes:**
- **supervised** — requires human review before wiki page is finalized; flag for attorney attention
- **autonomous** — can be fully processed without human intervention

---

## Evidence Structure

The EB-1A petition requires meeting at least 3 of 10 criteria, then passing the Kazarian two-step totality analysis. The petition must also demonstrate sustained national or international acclaim, intent to continue work in the field, and that the work will substantially benefit the U.S.

### Evidence Pages (create during first ingest)

1. **`criterion-01-awards.md`** — Awards / Prizes for Excellence
   - Nationally or internationally recognized prizes or awards for excellence in the field
   - Reference: `knowledge/criteria/01-awards.md`

2. **`criterion-02-membership.md`** — Membership in Associations
   - Membership in associations requiring outstanding achievements, judged by recognized experts
   - Reference: `knowledge/criteria/02-membership.md`

3. **`criterion-03-published-material.md`** — Published Material About the Beneficiary
   - Published material in professional or major trade publications or major media about the beneficiary
   - Reference: `knowledge/criteria/03-published-material.md`

4. **`criterion-04-original-contributions.md`** — Original Contributions of Major Significance
   - Original scientific, scholarly, or business-related contributions of major significance
   - Reference: `knowledge/criteria/04-original-contributions.md`

5. **`criterion-05-scholarly-articles.md`** — Authorship of Scholarly Articles
   - Authorship of scholarly articles in professional or major trade publications or other major media
   - Reference: `knowledge/criteria/05-scholarly-articles.md`

6. **`criterion-06-critical-employment.md`** — Critical Employment at Distinguished Organizations
   - Employment in a critical or essential capacity for organizations with distinguished reputations
   - Reference: `knowledge/criteria/06-critical-employment.md`

7. **`criterion-07-high-remuneration.md`** — High Salary / Remuneration
   - High salary or other significantly high remuneration in relation to others in the field
   - Reference: `knowledge/criteria/07-high-remuneration.md`

8. **`criterion-08-judging.md`** — Judging the Work of Others
   - Participation as a judge of the work of others in the same or allied field
   - Reference: `knowledge/criteria/08-judging.md`

9. **`criterion-09-commercial-success.md`** — Commercial Success in the Performing Arts
   - Commercial successes in the performing arts, as shown by box office receipts, record/cassette/CD sales, or other indicators
   - EB-1A only (no O-1A equivalent); no knowledge file

10. **`criterion-10-display-of-work.md`** — Display of Work at Artistic Exhibitions or Showcases
    - Evidence of the display of the beneficiary's work at artistic exhibitions or showcases
    - EB-1A only (no O-1A equivalent); no knowledge file

### Totality / Step 2

After establishing at least 3 criteria at Step 1, the petition must include a **totality argument** demonstrating that the evidence, considered together, shows sustained national or international acclaim and that the beneficiary is one of the small percentage at the very top of the field. This is addressed in `wiki/synthesis/case-strength.md`.

---

## Core Synthesis Pages

Create during first ingest:

- **`case-strength.md`** — Overall assessment by criterion, with strength ratings, key evidence, and totality/Step 2 analysis
- **`evidence-gaps.md`** — Missing evidence, prioritized by impact on petition outcome
- **`narrative-threads.md`** — Key storylines connecting the beneficiary's achievements to sustained acclaim
- **`discrepancies.md`** — Cross-document conflicts (dates, titles, figures that don't match)

---

## Index Format

**Location:** `wiki/index.md`

Flat catalog, one line per page, organized by type. Header includes counts and last-updated date.

```markdown
---
title: "Wiki Index"
type: synthesis
last_updated: YYYY-MM-DD
---

# Wiki Index

**Sources:** N | **Entities:** N | **Evidence:** 10 | **Synthesis:** N | **Drafts:** N
**Last updated:** YYYY-MM-DD

## Sources
- [[src-001-document-name]] — doc_type — importance — YYYY-MM-DD

## Entities
- [[person-name]] — entity_type — role

## Evidence
- [[criterion-01-awards]] — strength
- [[criterion-02-membership]] — strength
- [[criterion-03-published-material]] — strength
- [[criterion-04-original-contributions]] — strength
- [[criterion-05-scholarly-articles]] — strength
- [[criterion-06-critical-employment]] — strength
- [[criterion-07-high-remuneration]] — strength
- [[criterion-08-judging]] — strength
- [[criterion-09-commercial-success]] — strength
- [[criterion-10-display-of-work]] — strength

## Synthesis
- [[case-strength]] — Overall case assessment with totality analysis
- [[evidence-gaps]] — Missing evidence tracker
- [[narrative-threads]] — Key storylines
- [[discrepancies]] — Cross-document conflicts

## Drafts
- [[draft-name]] — skill — version — YYYY-MM-DD
```

---

## Log Format

**Location:** `wiki/log.md`

Append-only log. Each entry records an operation with timestamp and details.

**Operations:** `ingest`, `lint`, `query`, `init`

```markdown
---
title: "Wiki Log"
type: synthesis
last_updated: YYYY-MM-DD
---

# Wiki Log

## [YYYY-MM-DD] init | Wiki initialized
- Schema: eb1a
- Matter: <matter-name>

## [YYYY-MM-DD] ingest | <document title>
- Source page: [[src-NNN-short-name]]
- doc_type: <type>
- importance: <level>
- Entities created: [[person-name]], [[org-name]]
- Evidence updated: [[criterion-04-original-contributions]], [[criterion-06-critical-employment]]

## [YYYY-MM-DD] lint | Full wiki lint
- Errors: N
- Warnings: N
- Details: ...

## [YYYY-MM-DD] query | <query description>
- Result summary: ...
```
