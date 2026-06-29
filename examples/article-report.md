<!--
  SHAPE REFERENCE ONLY. Real audit of jsonld.com/from-wordpress-to-astro/
  used as dogfood to illustrate report format on the Article archetype.
  When auditing any OTHER site, never reuse these entity @ids, names,
  sameAs URLs, or specific findings. Read for format, generate fresh
  content. See SKILL.md "Examples are illustrative".
-->

# JSON-LD Audit — https://jsonld.com/from-wordpress-to-astro/

**Status:** ✓ STRONG · with one site-wide note
**Page type:** BlogPosting · archetype: Article
**Generated:** 2026-06-28
**Scope:** single-page audit with site-index context (5 URLs scanned)
**Validator:** schema.org/validator — PASS · 0 errors · 0 warnings

---

## TL;DR

Article schema is in great shape: all Google required props present
(`headline`, `image`, `datePublished`, `author`), 3-level BreadcrumbList,
OG-spec image (1200×630), `isPartOf` link to a defined `Blog` entity,
publisher cleanly referenced by @id. Sitewide Person/Org/Book block
injected as expected.

**One real finding:** `https://jsonld.com/#organization` (publisher of this
article) is defined here but NOT on `/`, `/about-us/`, or `/book/`. The
site has two organization @ids in play (JSONLD.COM and Elite Strategies)
and they're used inconsistently across page types. Detail in *Site-wide
notes* below.

---

## Site-index context

Sampled 5 URLs: `/`, `/about-us/`, `/blog/`, `/book/`,
`/from-wordpress-to-astro/`.

### Entity registry (updated from previous scan)

| Entity | Canonical @id | Appears on | Conflicts |
|---|---|---|---|
| Person (Patrick Coombe) | `elite-strategies.com/people/patrick-coombe/#person` | 5/5 | none |
| Org — Elite Strategies | `elite-strategies.com/#organization` | 5/5 | none |
| Org — JSONLD.COM | `jsonld.com/#organization` | **1/5 (this page only)** | see notes |
| Book (Learn SEO) | `elite-strategies.com/people/patrick-coombe/#book` | 5/5 | none |
| WebSite | `jsonld.com/#website` | 5/5 | none |
| Blog | `jsonld.com/blog/#blog` | 1/5 (this page only) | acceptable — page-scoped |

**Graph health: clean except for one cross-cutting concern.** No duplicate
identities. No orphan @id references on this page. Site-wide question
flagged in notes section.

---

## Page audit

### Architecture: dual-block

Two `<script type="application/ld+json">` blocks on this page:

- **Block 1** (page-specific): BlogPosting, WebPage, BreadcrumbList,
  ImageObject (#image), Blog (#blog), Organization (JSONLD.COM)
- **Block 2** (sitewide injection): Person, Organization (Elite Strategies),
  Book — emitted on every page via the sitewide entity component

Both blocks are valid JSON-LD. Google and other consumers will read both.
Splitting page-specific from sitewide is a legitimate design choice
(separation of concerns, easier to manage). Could be merged into one
`@graph` for slightly less wire bytes, but no functional benefit.

### Block 1 — page-specific (6 nodes)

| # | Type | @id | Status |
|---|---|---|---|
| 1 | BlogPosting | `#blogposting` | ✓ all Google required props |
| 2 | WebPage | `#webpage` | ✓ mainEntityOfPage target |
| 3 | BreadcrumbList | `#breadcrumb` | ✓ 3 items |
| 4 | ImageObject | `og/.../#image` | ✓ 1200×630 OG-spec |
| 5 | Blog | `jsonld.com/blog/#blog` | ✓ defined and linked |
| 6 | Organization | `jsonld.com/#organization` | ⚠ inconsistent site-wide (see notes) |

### Block 2 — sitewide injection (3 nodes)

Person, Organization (Elite Strategies), Book — identical to the block on
`/about-us/`. Managed centrally via `src/lib/entityJsonLd.ts` per project
docs. Treat as fixed; not per-page editable.

### Cross-linking (page-specific block)

```
BlogPosting ─mainEntityOfPage─► WebPage
BlogPosting ─author───────────► Person          (resolves via Block 2)
BlogPosting ─publisher────────► Org (JSONLD.COM)
BlogPosting ─image────────────► ImageObject
BlogPosting ─isPartOf─────────► Blog
WebPage ────isPartOf──────────► WebSite          (resolves via Block 2's WebSite? Actually defined on /)
WebPage ────primaryImage──────► ImageObject
WebPage ────breadcrumb────────► BreadcrumbList
Blog ───────publisher─────────► Org (JSONLD.COM)
Org ────────parentOrganization► Org (Elite Strategies, in Block 2)
```

One implicit cross-block reference: `WebPage.isPartOf` → `jsonld.com/#website`
is referenced but `WebSite` isn't defined in Block 1 or Block 2 on this
page. **Orphan reference** — works because the @id is canonical and Google
de-references across the site, but strictly speaking this page declares
a relationship to an entity it doesn't define. Acceptable, but worth
flagging as a single-page-strict-mode warning.

### Validation

- **schema.org validator:** PASS for both blocks
- **JSON syntax:** valid in both
- **Google BlogPosting required props:** all present

### Rich Results eligibility

| Type | Eligible | Status |
|---|---|---|
| BlogPosting | ✓ Article rich results | All required props present (`headline`, `image`, `datePublished`, `author`). Eligible for Top Stories / Article carousels where applicable. |
| BreadcrumbList | ✓ Breadcrumbs in SERP | Correctly structured. |

This is the first archetype audited that has actual SERP-visible rich
result potential. Worth noting in report: Article rich results are
algorithmic — Google decides when to show them; eligibility ≠ display.

---

## Optional enrichments

1. **`BlogPosting.wordCount`** — small, easy, helps Google evaluate
   article depth.
2. **`BlogPosting.articleSection` is set ("JSON-LD")** — good. Consider also
   `BlogPosting.about` linking to `DefinedTerm` or `Thing` entities for
   "WordPress", "Astro", "Yoast SEO" — topical entity linking, LLM/KG signal.
3. **`BlogPosting.mentions`** — array of entities discussed in the post.
   "WordPress" and "Astro" would be the obvious two; could link to
   their respective canonical entities (Wikipedia, official site).
4. **`BlogPosting.speakable`** — voice/assistant readability.
5. **`BlogPosting.dateline` or `BlogPosting.locationCreated`** — minor but
   adds context.
6. **`Article.backstory`** — narrative about how the piece came together.
   Some publishers use this for editorial transparency.
7. **`ImageObject.caption` + `license` + `creator`** — currently only URL
   and dimensions. AI provenance signals matter increasingly.
8. **`BlogPosting.commentCount` / `BlogPosting.discussionUrl`** — only if
   relevant; jsonld.com doesn't appear to have comments.

### Notably already present (don't change)

- `keywords` as array — correct form
- `inLanguage` set consistently
- `mainEntityOfPage` cross-linked to WebPage — proper structure
- OG image at 1200×630 — aspect ratio for social sharing
- 3-level breadcrumb resolves to actual URLs — not just labels

---

## Site-wide notes

### Finding: Organization @id inconsistency (cross-cutting)

Two organization entities exist site-wide:

- **Elite Strategies** (`elite-strategies.com/#organization`) — appears on
  ALL 5 sampled pages via the sitewide entity block
- **JSONLD.COM** (`jsonld.com/#organization`) — appears ONLY on this article
  page, as the publisher of the BlogPosting

The BlogPosting on this page declares `jsonld.com/#organization` as its
publisher. But that entity is not defined on `/`, `/about-us/`, or `/book/`.
A consumer looking up `jsonld.com/#organization` after reading this page
would find no canonical definition page for it.

**Three possible interpretations:**

1. **Intentional sub-brand pattern.** JSONLD.COM is a child Org under Elite
   Strategies (the `parentOrganization` relationship supports this). The
   article publisher should be the sub-brand. The Person `worksFor` is the
   parent. Both correct.

2. **Mild inconsistency.** If JSONLD.COM is meant to be the publisher of
   *all* content, `/about-us/` should describe it as an Org (not just a
   WebSite), and `/` should be its canonical "about" page.

3. **Drift.** The JSONLD.COM Org appears in publisher relationships but has
   no home page declaring its canonical identity.

**The skill's job is to flag, not decide.** Recommendation in report form:
"Verify whether JSONLD.COM is intended as a distinct publisher Organization
from Elite Strategies. If yes, define it canonically on `/` or `/about-us/`
so the publisher reference resolves to a documented entity. If no, change
BlogPosting.publisher to `elite-strategies.com/#organization`."

This is the type of finding a generator-style skill can't surface —
requires multi-page graph analysis.

### Other site-wide observations (informational)

- Person canonical @id continues to be off-site (Elite Strategies). Per
  project docs, this is the deliberate KG continuity strategy.
- Sitewide entity injection is consistent on all 5 pages (Block 2 is
  byte-identical).
- The `Blog` entity is defined only on article pages, not on `/blog/`
  itself. Could be worth verifying `/blog/` defines it canonically.

---

## Questionnaire results

No questions asked. Persistent answers covered all entity identities.

The Organization inconsistency above is **not** something the questionnaire
would resolve — it requires user judgment about brand architecture, which
should be a one-time decision saved to the answers file once made.

---

## Paste-able block

No required changes. Existing blocks remain as-is.

(Full JSON omitted from this report excerpt; live page contains both blocks
verbatim. The actual skill report would include the existing JSON inline
for completeness.)

---

## Compared to /about-us/ report

What the rubric handled differently on this archetype:

| Dimension | /about-us/ | /from-wordpress-to-astro/ |
|---|---|---|
| Rich Results eligibility | None | Article + Breadcrumbs |
| Block structure | Single `@graph` | Two blocks (page + sitewide) |
| Site-wide findings | None | Org @id inconsistency surfaced |
| Cross-block references | n/a | One orphan-strict-mode warning (WebSite) |
| Optional enrichments | 8 (KG/LLM only) | 8 (mix of Google + LLM) |

The rubric held up: same report shape, different content. The
Organization finding is the kind of cross-page result the skill exists
to produce.

---

## Report metadata

```
Skill version: design-phase (not yet built)
Pages scanned in registry: 5
Architecture detected: dual-block (page-specific + sitewide injection)
Cross-block orphan refs: 1 (WebSite)
Site-wide @id inconsistencies: 1 (JSONLD.COM Org)
```

*Worked example #2 — Article archetype. Generated 2026-06-28 against the
real page. Demonstrates rubric portability across page types and surfaces
genuine cross-page findings invisible to single-page tools.*
