<!--
  SHAPE REFERENCE ONLY. Real audit of jsonld.com/about-us/ used as dogfood
  to illustrate report format. When auditing any OTHER site, never reuse
  these entity @ids, names, sameAs URLs, or specific findings. Read for
  format, generate fresh content. See SKILL.md "Examples are illustrative".
-->

# JSON-LD Audit — https://jsonld.com/about-us/

**Status:** ✓ STRONG · no required changes
**Page type:** AboutPage · subject: Person (Patrick Coombe)
**Generated:** 2026-06-28
**Scope:** single-page audit with site-index context (4 URLs scanned)
**Validator:** schema.org/validator — PASS · 0 errors · 0 warnings

---

## TL;DR

This page is in excellent shape. The 7-node `@graph` is fully cross-linked,
all @ids match the site-wide canonical registry, and the Person entity has
strong LLM/KG signals (16 sameAs, knowsAbout, alumniOf, hasOccupation,
address, birthPlace). No Rich Results eligibility applies to AboutPage or
Person, so this schema serves Knowledge Graph and LLM signals — not search
result enhancements. 8 optional enrichments listed below, all LLM-mode.

---

## Site-index context

Sampled 4 URLs from `sitemap-0.xml`: `/`, `/about-us/`, `/blog/`, `/book/`.

### Entity registry

| Entity | Canonical @id | Appears on | Conflicts |
|---|---|---|---|
| Person (Patrick Coombe) | `https://elite-strategies.com/people/patrick-coombe/#person` | 4/4 | none |
| Organization (Elite Strategies) | `https://elite-strategies.com/#organization` | 4/4 | none |
| Book (Learn SEO) | `https://elite-strategies.com/people/patrick-coombe/#book` | 4/4 | none |
| WebSite (JSONLD.COM) | `https://jsonld.com/#website` | 4/4 | none |

**Graph health: clean.** No duplicate identities, no orphan @id references,
no cross-page drift. Person and Organization @ids point off-site to
`elite-strategies.com` — deliberate KG continuity strategy, not an error.

---

## Page audit

### Graph nodes (7)

| # | Type | @id | Status |
|---|---|---|---|
| 1 | AboutPage | `#webpage` | ✓ complete |
| 2 | ImageObject | `#primaryimage` | ✓ dimensions specified (3044×4566) |
| 3 | BreadcrumbList | `#breadcrumb` | ✓ 2 items |
| 4 | WebSite | `jsonld.com/#website` | ✓ includes SearchAction |
| 5 | Person | `elite-strategies.com/.../#person` | ✓ strong |
| 6 | Organization | `elite-strategies.com/#organization` | ✓ stub (canonical lives off-site) |
| 7 | Book | `elite-strategies.com/.../#book` | ✓ ISBN, formats, dates |

### Cross-linking (9 internal references)

```
AboutPage ──about──────────► Person
AboutPage ──mainEntity─────► Person
AboutPage ──isPartOf───────► WebSite
AboutPage ──breadcrumb─────► BreadcrumbList
AboutPage ──primaryImage───► ImageObject
WebSite ───creator─────────► Person
Person ────worksFor────────► Organization
Person ────author──────────► Book
Person ────owns────────────► WebSite
Organization ──founder─────► Person
Book ──────author──────────► Person
```

No orphan references. No dangling @ids. Every linked entity is defined.

### Validation

- **schema.org validator:** PASS
- **JSON syntax:** valid
- **Required schema.org properties per type:** all present

### Rich Results eligibility

| Type | Eligible | Notes |
|---|---|---|
| AboutPage | No | Informational schema; not a rich result type |
| Person | No (in this context) | Person isn't a standalone rich result for non-public-figure use cases |
| Book | Partial | Book Actions eligible — would need `workExample` with edition details |

**Honest framing:** the value of schema on this page is for Knowledge Graph
disambiguation and LLM context, not Google rich results. Don't expect
SERP-visible changes from this markup.

---

## Optional enrichments (LLM/KG-mode only)

All optional. Required changes: none. These are LLM and Knowledge Graph
signal additions worth considering, not problems to fix.

1. **`Person.memberOf`** — Navy veteran status is in `description` text but
   not modeled as an entity. Linking to `Organization` for U.S. Navy would
   make the affiliation machine-readable. Strong KG signal.

2. **`Person.award`** — recognitions, certifications, speaking honors. KG
   loves these.

3. **`Person.subjectOf`** — media appearances, podcast episodes, news
   articles. Each can be a `CreativeWork` / `NewsArticle` / `PodcastEpisode`
   entity linked back to Person. Builds out the topical web around the
   identity.

4. **`Person.alumniOf` as array** — currently just McCann School of Business.
   If there are additional credentials (Navy training, technical
   certifications), an array adds depth.

5. **`AboutPage.speakable`** — `SpeakableSpecification` for voice/AI-assistant
   readability. Cheap to add, LLM-relevant.

6. **`ImageObject.caption` + `license`** — AI provenance signals. With
   image-attribution becoming a thing in AI Overviews, these matter.

7. **`Organization` enrichment** — currently a stub. Acceptable since the
   canonical Organization is on elite-strategies.com, but adding
   `description`, `logo`, `address`, `contactPoint` here wouldn't hurt
   (denormalization, but consistent if the off-site definition matches).

8. **`Book.workExample`** with edition-specific `BookEdition` nodes (paperback
   ISBN vs ebook ISBN) — would qualify this page for Book Actions rich
   results if you wanted them on this page (though `/book/` is the obvious
   home for that).

### Notably already present (don't change)

- 16-entry `sameAs` array with Google KG `kgmid` first — exactly right
- `disambiguatingDescription` — rare, smart for disambiguation against
  other "Patrick Coombe" entities
- `knowsLanguage` set — small but cumulative
- `hasOccupation` with O*NET `occupationalCategory` — specific, machine-friendly
- `birthPlace` + `address` both modeled — KG-readable
- Person/Org/Book `@id`s point to canonical off-site authority (elite-strategies.com)
  — this is the *correct* strategy for KG continuity; do not change

---

## Questionnaire results

No questions asked. Persistent answers at `.jsonld/answers.json` covered all
entity identities; nothing on this page required user input.

---

## Site-wide notes

- **Person canonical strategy:** the Person `@id` lives on
  `elite-strategies.com`, not jsonld.com. This is intentional — see KG
  continuity strategy in project docs. Don't try to "fix" by moving it
  to jsonld.com.
- **Organization is a stub:** same reason. Authority on elite-strategies.com.
- **Book lives under person path:** `.../people/patrick-coombe/#book`
  rather than under `/books/` or Amazon-canonical. Consistent across all 4
  scanned pages. Acceptable; would only flag if inconsistent.

---

## Paste-able block

No changes. Existing block is below verbatim for reference.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "AboutPage",
      "@id": "https://jsonld.com/about-us/#webpage",
      "url": "https://jsonld.com/about-us/",
      "name": "About Us - JSONLD.COM",
      "isPartOf": { "@id": "https://jsonld.com/#website" },
      "about": { "@id": "https://elite-strategies.com/people/patrick-coombe/#person" },
      "mainEntity": { "@id": "https://elite-strategies.com/people/patrick-coombe/#person" },
      "primaryImageOfPage": { "@id": "https://jsonld.com/about-us/#primaryimage" },
      "image": { "@id": "https://jsonld.com/about-us/#primaryimage" },
      "thumbnailUrl": "https://jsonld.com/img/patrickHeadShotJsonLD.jpg",
      "datePublished": "2016-01-10T07:22:49+00:00",
      "dateModified": "2026-05-01T16:00:00+00:00",
      "breadcrumb": { "@id": "https://jsonld.com/about-us/#breadcrumb" },
      "inLanguage": "en-US",
      "potentialAction": [{ "@type": "ReadAction", "target": ["https://jsonld.com/about-us/"] }]
    },
    {
      "@type": "ImageObject",
      "@id": "https://jsonld.com/about-us/#primaryimage",
      "inLanguage": "en-US",
      "url": "https://jsonld.com/img/patrickHeadShotJsonLD.jpg",
      "contentUrl": "https://jsonld.com/img/patrickHeadShotJsonLD.jpg",
      "width": 3044,
      "height": 4566
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://jsonld.com/about-us/#breadcrumb",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://jsonld.com/" },
        { "@type": "ListItem", "position": 2, "name": "About Us" }
      ]
    }
    // ... WebSite, Person, Organization, Book nodes — see live page for full block
  ]
}
```

---

## Report metadata

```
Skill version: design-phase (not yet built)
Audit duration: simulated
Pages scanned: 4 (/, /about-us/, /blog/, /book/)
Cached site index: would persist at .jsonld/site-index.json
Answers file: would persist at .jsonld/answers.json
```

*This is a worked example, not a real skill run. Generated from the actual
`/about-us/` page on 2026-06-28 as design dogfood. Demonstrates report
shape and rubric application; the live skill should produce reports of
this form.*
