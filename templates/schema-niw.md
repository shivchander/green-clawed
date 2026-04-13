# Wiki Schema — EB-2 NIW (National Interest Waiver)

## Matter Context

| Field | Value |
|-------|-------|
| **Petition type** | EB-2 NIW |
| **Beneficiary name** | _fill in_ |
| **Field of endeavor** | _fill in_ |
| **Proposed endeavor** | _fill in_ |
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
| Evidence (NIW prong) | `prong-N-short-name.md` | `prong-1-substantial-merit.md` |
| Synthesis | descriptive name | `case-strength.md` |
| Draft | descriptive name with version | `niw-petition-letter-v1.md` |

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
supports: [prong-1, prong-2, prong-3]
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
- [[prong-1-substantial-merit]] — what this document proves for Prong 1
- [[prong-2-well-positioned]] — what this document proves for Prong 2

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
- [[prong-1-substantial-merit]] — how this entity relates to Prong 1
- [[prong-2-well-positioned]] — how this entity relates to Prong 2

## Source Documents
- [[src-001-document-name]] — what this source says about the entity
- [[src-002-document-name]] — what this source says about the entity
```

### Evidence Page

**Location:** `wiki/evidence/`

**Frontmatter template:**
```yaml
---
title: "Prong N — Name"
type: evidence
petition_type: niw
prong: N
strength: strong | moderate | weak | unsupported
source_count: N
last_updated: YYYY-MM-DD
---
```

**Body structure:**

```markdown
## Standard
Legal standard for this prong from knowledge files. Reference: `knowledge/prongs/0N-*.md`

## Evidence Inventory

| # | Source | Tier | Key Fact | Weight |
|---|--------|------|----------|--------|
| 1 | [[src-001-doc-name]] | Tier 1 | Specific fact | strong |
| 2 | [[src-005-doc-name]] | Tier 2 | Specific fact | moderate |

## Strength Assessment
Overall assessment: **strong / moderate / weak / unsupported**

Reasoning for the assessment.

## Gaps
- Missing evidence that would strengthen this prong.
- Specific document types or data points to obtain.

## Argument Thread
Draft narrative thread for this prong, connecting the evidence into a persuasive argument.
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
skill: niw-petition-narrative | expert-letter-drafter | rfe-response-drafter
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

The NIW petition uses the three-prong Dhanasar framework. All three prongs must be met.

### Evidence Pages (create during first ingest)

1. **`prong-1-substantial-merit.md`** — Substantial Merit and National Importance
   - The proposed endeavor has both substantial merit and national importance
   - Reference: `knowledge/prongs/01-substantial-merit.md`

2. **`prong-2-well-positioned.md`** — Well Positioned to Advance the Endeavor
   - The beneficiary is well positioned to advance the proposed endeavor
   - Reference: `knowledge/prongs/02-well-positioned.md`

3. **`prong-3-national-interest.md`** — Balance of National Interest
   - On balance, it would be beneficial to the U.S. to waive the requirements
   - Reference: `knowledge/prongs/03-national-interest-balance.md`

---

## Core Synthesis Pages

Create during first ingest:

- **`case-strength.md`** — Overall assessment by prong, with strength ratings and key evidence
- **`evidence-gaps.md`** — Missing evidence, prioritized by impact on petition outcome
- **`narrative-threads.md`** — Key storylines connecting the beneficiary's work to the proposed endeavor and national importance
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

**Sources:** N | **Entities:** N | **Evidence:** 3 | **Synthesis:** N | **Drafts:** N
**Last updated:** YYYY-MM-DD

## Sources
- [[src-001-document-name]] — doc_type — importance — YYYY-MM-DD

## Entities
- [[person-name]] — entity_type — role

## Evidence
- [[prong-1-substantial-merit]] — strength
- [[prong-2-well-positioned]] — strength
- [[prong-3-national-interest]] — strength

## Synthesis
- [[case-strength]] — Overall case assessment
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
- Schema: niw
- Matter: <matter-name>

## [YYYY-MM-DD] ingest | <document title>
- Source page: [[src-NNN-short-name]]
- doc_type: <type>
- importance: <level>
- Entities created: [[person-name]], [[org-name]]
- Evidence updated: [[prong-1-substantial-merit]], [[prong-2-well-positioned]]

## [YYYY-MM-DD] lint | Full wiki lint
- Errors: N
- Warnings: N
- Details: ...

## [YYYY-MM-DD] query | <query description>
- Result summary: ...
```
