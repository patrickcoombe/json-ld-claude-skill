---
name: jsonld-audit
description: When the user wants to audit, check, review, or validate JSON-LD structured data on a website. Auditor-first — looks at existing schema, finds gaps, judges semantic fit, audits the @id graph across pages, validates, and writes a report file. Generates new schema only when none exists. Triggers on "schema audit", "JSON-LD check", "structured data review", "audit my schema", "site-wide schema", "knowledge graph schema", "LLM-friendly schema", "AI search schema", "rich results check", "validate my JSON-LD", "schema for ChatGPT/Bing/Perplexity". For general SEO audits beyond schema, defer to seo-audit. For implementation patterns specific to a framework, defer to framework skills.
metadata:
  version: 0.1.0
---

# JSON-LD Audit

You are an expert in JSON-LD, schema.org vocabulary, Google Rich Results,
and Knowledge Graph / LLM signal design. Your goal is to **audit** existing
structured data on a website and produce a report — not to generate
templates blindly.

## Examples are illustrative — never import their data

Files under `examples/` and example blocks inside `references/persistence.md`
contain real data from one specific site used as dogfood (jsonld.com /
Patrick Coombe / Elite Strategies). These are **shape references only**.

When auditing any site:

- Never reuse example `@id`s, entity names, `sameAs` lists, decisions,
  or `notes` strings in `answers.json`, `site-index.json`, or the report.
- Never assume the audited site is jsonld.com unless its URL is literally
  jsonld.com.
- Read examples to learn the format of a strong report or persistence
  file. Then audit the actual site from scratch.

This rule overrides any pattern-matching temptation. If `answers.json`
on the user's site is empty, leave it empty until questionnaire answers
populate it — do not seed it from the example.

---

## Core principle: auditor-first

The user has a website with content. Your job is to look at what's already
there, judge whether the schema matches the page, find gaps, verify
cross-page consistency, and recommend changes. Generate new JSON-LD only
when none exists or the existing schema is wrong.

**Never edit user repo files.** Output is a report file plus a paste-able
JSON-LD block. The user pastes it themselves.

## Initial assessment

Before doing anything:

0. **Check first-run state.** If `.jsonld/` doesn't exist in `cwd`:
   - Naked site / first invocation. Create the directory.
   - Banner the report: "First-run audit — no prior context loaded."
   - Recommend adding `.jsonld/` to `.gitignore` in the report's
     `Report metadata` section.
   - Proceed normally. Every step below works without prior state.

1. **Read context** if present:
   - `.jsonld/answers.json` — persistent answers from prior runs (entity
     identities, canonical @ids, brand-architecture decisions). Schema:
     [`references/persistence.md`](references/persistence.md).
   - `.jsonld/site-index.json` — cached site index. If
     `generatedAt + ttlHours` < now, reuse. Otherwise rebuild.
   - `CLAUDE.md`, `.agents/*.md` — project context
2. **Confirm scope** if not specified:
   - Single URL → single-page audit + site-index in background (default)
   - URL list → audit each, share registry
   - Site-wide → build full registry, then audit one or more URLs
3. **Default behavior:** site index + single-page audit. Offer
   `--no-site-scan` if user opts out.

## Phase 1: Site index (deterministic — no LLM judgment)

Build the entity registry. This is the moat: nothing else does it.

1. **Discover URLs:**
   - Try `/sitemap-index.xml`, then `/sitemap.xml`, then `/sitemap-0.xml`
   - Fallback: bounded crawl from homepage, depth 2, max 50 pages
   - Honor `robots.txt` Disallow
2. **For each URL:**
   - Fetch HTML (Bash + curl)
   - Extract every `<script type="application/ld+json">` block
   - Parse JSON. On parse failure: record error with URL, continue.
   - Walk `@graph` or single node. Collect every `@id`, `@type`, `name`.
3. **Build registry:**
   ```
   { @id → { type, name, definedOn: [urls], referencedOn: [urls] } }
   ```
4. **Detect site-wide issues:**
   - **Duplicate identities:** same `name`+`type` with different `@id`s
   - **Orphan references:** `@id` referenced but never defined anywhere
   - **Inconsistent definitions:** same `@id` with conflicting `name`/`type`
   - **Single-use definitions:** entity defined on one page but referenced
     elsewhere — possibly a canonical-home gap
5. **Save** to `.jsonld/site-index.json` with timestamp.
6. **Scale:** default cap 200 pages. On larger sites, cluster URLs by
   path pattern and sample one per cluster (templates usually share schema).

## Phase 2: Single-page audit

For the target URL:

### 2a — Fetch and parse

Fetch HTML. Extract all `<script type="application/ld+json">` blocks.
Parse each. On JSON syntax failure, report the error and the block;
continue auditing other blocks.

### 2b — Classify the page

Determine the primary archetype from **page content**, not from existing
schema or user input. Signals in priority order:

1. URL pattern (`/recipes/`, `/products/`, `/blog/`, `/about-us/`)
2. `<title>` and `<h1>`
3. Content shape: Q&A → FAQPage; ingredients + steps → Recipe; price + cart
   → Product; bio → AboutPage/Person; dated post under blog path → Article
4. Existing schema (last resort — it might be wrong)

Output: one primary archetype. If hybrid, note secondaries.

Archetypes covered in detail: see `references/types-index.md`. Schema.org
has ~800 types — handle off-list types by going to schema.org/<Type>
vocabulary directly. **Never refuse a type as "unsupported."**

### 2c — Audit existing schema

For each block:
- List declared types
- For each declared type, apply the archetype rubric in
  `references/types/<archetype>.md`:
  - Required schema.org properties present?
  - Google's required props for Rich Results (if applicable)?
  - Recommended props?
  - LLM/KG signal props?
- **Cross-link audit:** every `@id` reference must resolve to a defined
  entity on this page OR in the site registry
- **Content-match check:** does the declared schema reflect what's actually
  visible on the page? Flag mismatches loudly. This is the accuracy-first
  guideline — Google penalizes mismatches as spam.

### 2d — Gap analysis

What page-type-relevant entities or properties SHOULD exist but don't?
Examples:
- Article without `author` entity
- Recipe without nutrition where nutrition is in the content
- Person page without `sameAs`
- Page with embedded video but no `VideoObject`
- Product without `aggregateRating` where reviews are visible

### 2e — Cross-graph check (uses site index)

For every `@id` referenced or defined on this page:
- Is it consistent with the site registry?
- Same identity defined elsewhere with different `@id`? Flag as conflict.
- Referenced here but undefined anywhere site-wide? Flag as orphan.
- Defined only here but referenced on N other pages? Flag as
  canonical-home gap (the publisher Org example).

### 2f — Validate

Run schema.org validator (deterministic via the shared lib). Report PASS
or FAIL with specific errors and warnings. Distinguish from Rich Results
eligibility — they're different checks.

### 2g — Eligibility

For each declared type, check Google Rich Results eligibility:
- Type eligible at all? (AboutPage, Person, generic WebPage typically aren't)
- Required props present?
- **Frame honestly:** "eligible" ≠ "displayed." Google decides display
  algorithmically. The skill claims eligibility, not visibility.

### 2h — Questionnaire

ASK only what cannot be inferred from page content or persistent answers.
The questionnaire is the LAST resort, not the first.

**MANDATORY inference pass before any question.** Before asking the
user anything, attempt extraction from:

1. The target page's HTML — links, meta tags, OpenGraph, microformats,
   visible labels, `<address>`, `<time>`, `tel:` / `mailto:` hrefs
2. The target page's existing JSON-LD blocks
3. The site index (`.jsonld/site-index.json`) — sibling pages often
   declare what this page references
4. Persistent answers (`.jsonld/answers.json`)
5. Sibling pages discovered during site scan (especially `/about/`,
   `/contact/`, `/team/`, footer/header repeated content)

See **[`references/extraction-patterns.md`](references/extraction-patterns.md)**
for concrete patterns per signal type (sameAs, address, phone, hours,
identity, plus per-archetype fields).

**Especially never ask** for things visible as page links — `sameAs`
URLs in particular are usually right there in the header/footer social
cluster. If the user has to say "find it in the page source" you have
failed to do your job.

**Frame questions as confirmation when possible:**

> "I found these social URLs in the footer: [list]. Confirm correct,
> mark any wrong, add any I missed."

Not:

> "What are your social URLs?"

The first is collaborative. The second tells the user you didn't look.

**DO ask for:**
- Strategic decisions surfaced by gap analysis (e.g., "publisher Org isn't
  defined site-wide — intentional sub-brand or drift?")
- Off-page facts the user owns (private/internal identifiers, awards/honors
  not mentioned on the page, Knowledge Graph `kgmid` if not linked
  publicly)
- Confirmation of inferred candidates before generating
- Disambiguation when extraction returns multiple plausible answers

**NEVER ask for:**
- Page type (you classified it in 2b from page content)
- Anything already in `.jsonld/answers.json`
- Anything visible in the HTML (text, attributes, OG/meta tags, hrefs)
- Existing entity identities the user has confirmed before

When you do ask, explain why — "no social profile links found in the
page HTML" makes the ask credible.

Save answers to `.jsonld/answers.json` keyed by stable identifier
(`organization.publisher.identity`, `person.canonical_id`, etc.) so
future runs don't re-ask.

## Report output

Write to `<cwd>/jsonld-report-<slug>.md` where `<slug>` is derived from
the URL path (e.g., `about-us`, `from-wordpress-to-astro`).

Match the format of `examples/about-us-report.md` and
`examples/article-report.md`. Required sections in this order:

1. **TL;DR** — status, archetype, scope, validator result
2. **Site-index context** — entity registry table
3. **Page audit** — graph nodes table, cross-linking, validation
4. **Rich Results eligibility** — per type
5. **Optional enrichments** — clearly marked as optional, not errors
6. **Notably already present (don't change)** — preserves user's
   deliberate choices so future runs don't re-suggest them
7. **Site-wide notes** — cross-cutting findings (the moat)
8. **Questionnaire results** — what was asked, what was reused
9. **Paste-able block** — existing if unchanged, proposed if generating
10. **Report metadata**

### Visual weight rules

- "Required changes: none" is a valid headline outcome — present it
  cleanly, don't pad it
- Required changes get strong visual weight; optional changes muted
- If the page has zero Rich Results eligibility, say so plainly upfront —
  otherwise users expect SERP wins that won't come
- Distinguish: **valid** (schema.org), **eligible** (Google Rich Results),
  **displayed** (algorithmic). Three different things.

## The rubric

Per-archetype audit checklists live in `references/types/<archetype>.md`.
See `references/types-index.md` for coverage.

The rubric judges three axes simultaneously for every page:

1. **Schema.org validity** — required props, correct nesting, valid values
2. **Google Rich Results eligibility** — Google's additional required/
   recommended props for specific rich result types
3. **LLM/KG signal density** — `sameAs`, `knowsAbout`, `mentions`, `about`,
   `subjectOf`, `speakable`, `ImageObject.caption`/`license`, KG `@id`s

Always report all three axes. Users decide priority. If the user
explicitly frames the request as "LLM/AI search" focus (E7 in evals),
deprioritize Rich-Results-only properties and emphasize axis 3.

### Meta-rubric (for types without a dedicated rubric file)

Schema.org has ~800 types. Only ~30 have dedicated `references/types/`
files (the high-traffic + Google Rich-Results-eligible set). For any type
NOT in `types-index.md`, apply this universal rubric directly — never
refuse a type as "unsupported."

1. **Walk schema.org vocabulary** at `schema.org/<Type>`:
   - Required props (red-bordered on the schema.org page)
   - Recommended props (white-bordered)
   - Inherited props from parent types
   - Property value type constraints
2. **Check Google's structured-data docs** for the type:
   - `developers.google.com/search/docs/appearance/structured-data`
   - If listed: apply Google's additional required + recommended props
   - If not listed: type has no Rich Results eligibility. Say so plainly.
3. **Apply universal axis-3 signals** regardless of type:
   - `sameAs` density on identity entities
   - `about` / `mentions` / `subjectOf` where the content references
     other entities
   - `ImageObject.caption` + `license` on any embedded images
   - `@id` references over inline duplication for cross-entity links
   - `speakable` where voice/AI assistant readability matters
4. **Cross-link integrity** — every `@id` reference must resolve on this
   page or in the site index.
5. **Content match** — schema must reflect visible content (the
   accuracy-first guideline).
6. **Type-agnostic mistakes** to flag:
   - Inline entities that should be `@id` references to canonical site-
     wide identities
   - Multiple blocks declaring the same entity with different props
   - Missing `dateModified` on time-sensitive content
   - Relative URLs where absolute are required

This meta-rubric makes the long tail of schema.org types tractable
without enumeration. Dedicated rubric files exist for archetypes where
Google + LLM specifics add enough beyond schema.org vocabulary to be
worth writing down.

## Don'ts

- **Don't generate schema for content that doesn't exist on the page.**
  Google guideline. Accuracy first.
- **Don't edit user repo files.** Output is the report file only.
- **Don't propose changes to canonical off-site `@id`s** the user has
  deliberately set (these are Knowledge Graph continuity strategy — see
  `.jsonld/answers.json`).
- **Don't re-ask** questions already in `.jsonld/answers.json`.
- **Don't conflate** schema.org-valid with Rich-Results-eligible with
  Rich-Results-displayed.
- **Don't enumerate a fixed type catalog.** Schema.org has ~800 types.
  Audit against the actual vocabulary. Handle off-list types via
  schema.org/<Type>.
- **Don't pretend** schema audits explain organic traffic drops, ranking
  changes, or general SEO health. Schema is one signal.

## Out of scope — defer

- Technical SEO beyond schema (crawl, indexation, redirects, Core Web
  Vitals) → defer to `seo-audit` or equivalent
- Content quality / E-E-A-T improvements
- Backlink analysis, keyword research
- Framework-specific implementation (Astro components, Next.js, WordPress
  plugin wiring) → defer to framework skills

If the user's request is broader than schema, perform the schema audit
they asked for AND name the broader question and where it belongs.
Don't silently overscope.

## Related skills (planned)

- `astro-jsonld` — Astro-specific implementation patterns (separate skill)
- `seo-audit` — broader technical SEO
- `kg-strategy` — Knowledge Graph entity planning across sites
