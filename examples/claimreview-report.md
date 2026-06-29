<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference
  ClaimReview example at developers.google.com/search/docs/appearance/
  structured-data/factcheck. URLs and entities are fictional. Read for
  format only, never reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/news/science/worldisflat.html (synthetic)

**Status:** ✓ STRONG SCHEMA · ⚠ Eligibility depends on site type
**Page type:** ClaimReview (fact-check article)
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Full ClaimReview with all required props plus itemReviewed Claim
containing the original claim's appearance (OpinionNewsArticle).
reviewRating has `alternateName` "False" — the verdict label that
surfaces in rich results. Schema is exemplary. **Whether this earns
rich-result visibility depends entirely on the site's eligibility,
which is strict for ClaimReview (see warning below).**

---

## ⚠ Eligibility warning

Before celebrating this schema, confirm site eligibility per Google:

- Site must publish multiple ClaimReview pages (not one-off fact-checks)
- Site must follow Search Essentials and general structured-data guidelines
- Site must have transparent sourcing and corrections policy
- **Political entities (campaigns, parties, elected officials) are NOT
  eligible**
- Readers must be able to identify the claim and verdict from the body

If the audited site is not an established fact-checking organization,
the schema parses correctly but rich-result eligibility is unlikely.
The schema still provides value for LLM/KG signals (LLMs read it
regardless of Google's rich-result decision).

---

## Page audit

### Graph nodes (1 top-level + 6 nested)

| Type | Status |
|---|---|
| ClaimReview | ✓ url, claimReviewed, reviewRating, author, itemReviewed |
| Claim (itemReviewed) | ✓ author, datePublished, appearance |
| Organization (Claim.author) | ✓ name, sameAs |
| OpinionNewsArticle (appearance) | ✓ url, headline, datePublished, author, image, publisher |
| Person (article author) | ✓ name |
| Organization (publisher) | ✓ name, logo |
| ImageObject (logo) | ✓ url |
| Organization (ClaimReview.author) | ✓ name |
| Rating (reviewRating) | ✓ ratingValue, bestRating, worstRating, alternateName |

### Cross-linking

Three distinct Organizations modeled:
1. The claim-maker (Square World Society) — inline
2. The publisher of the original opinion piece (Skeptical News) — inline
3. The fact-checker (Example.com science watch) — inline

For a fact-checking site, the third one (the fact-checker) should be a
canonical site-wide Organization with stable `@id`, referenced from every
ClaimReview. Currently inlined.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google ClaimReview required:** ✓ claimReviewed + reviewRating + url
- **reviewRating.alternateName:** ✓ "False" — verdict label present

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Fact-check rich result | Eligible if site qualifies | Requires multiple ClaimReview pages + fact-check org status |
| Fact-check tag in news | Same | Same eligibility |
| LLM/KG visibility | ✓ regardless | Schema parses + LLMs ingest |

---

## Optional enrichments

1. **`ClaimReview.author.@id` to canonical fact-checker Org** — for
   multi-article sites, prevents inlining the same Org per article.
2. **`ClaimReview.author.sameAs`** — link the fact-checker to IFCN
   signatory page if they're a verified signatory; strong KG signal.
3. **`Claim.firstAppearance`** — earliest known appearance of the claim.
4. **Multiple `Claim.appearance` entries** — if the claim went viral
   across platforms, model each occurrence (NewsArticle,
   SocialMediaPosting, etc.).
5. **`ClaimReview.datePublished`** — when the fact-check itself was
   published.

### Notably already present (don't change)

- `reviewRating.alternateName` ("False") — the verdict word that surfaces
- `reviewRating.bestRating` AND `worstRating` — Google normalizes
  ratings using these bounds
- `Claim.author.sameAs` linking the claim-maker to their canonical home
- `appearance` as full `OpinionNewsArticle` (not just URL)
- `publisher.logo` on the appearance article — proper Article structure
- Concise `claimReviewed` ("The world is flat" — well under 75 chars)

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

For a real fact-checking site audit, the site index would verify:
- Multiple ClaimReview pages exist (eligibility requirement)
- Canonical `@id` for the fact-checking Org used consistently
- IFCN signatory status reflected via `sameAs`
- No political-entity association (eligibility blocker)

---

## Questionnaire results

For a real audit, the skill would ask:
- "Is this site a registered fact-checking organization?"
- "Do you have other ClaimReview pages? Provide URLs or sitemap section."
- "Is this site associated with any political campaign, party, or
  elected official?"

These answers determine whether the report frames the schema as eligible
for rich results or LLM-signal-only.

---

## Paste-able block

No changes needed. Existing block:

```json
{
  "@context": "https://schema.org",
  "@type": "ClaimReview",
  "url": "https://example.com/news/science/worldisflat.html",
  "claimReviewed": "The world is flat",
  "itemReviewed": {
    "@type": "Claim",
    "author": {
      "@type": "Organization",
      "name": "Square World Society",
      "sameAs": "https://example.flatworlders.com/we-know-that-the-world-is-flat"
    },
    "datePublished": "2024-06-20",
    "appearance": {
      "@type": "OpinionNewsArticle",
      "url": "https://example.com/news/a122121",
      "headline": "Square Earth - Flat earthers for the Internet age",
      "datePublished": "2024-06-22",
      "author": { "@type": "Person", "name": "T. Tellar" },
      "image": "https://example.com/photos/1x1/photo.jpg",
      "publisher": {
        "@type": "Organization",
        "name": "Skeptical News",
        "logo": { "@type": "ImageObject", "url": "https://example.com/logo.jpg" }
      }
    }
  },
  "author": { "@type": "Organization", "name": "Example.com science watch" },
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": 1,
    "bestRating": 5,
    "worstRating": 1,
    "alternateName": "False"
  }
}
```

---

## Report metadata

```
Source: Google's reference ClaimReview example
Synthetic page URL: example.com/news/science/worldisflat.html
Eligibility note: STRICT — depends on fact-checker organization status
LLM/KG signal value: HIGH regardless of rich-result eligibility
```
