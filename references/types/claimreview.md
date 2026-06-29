# Rubric — ClaimReview (Fact-check)

## When to classify as this

Content signals:
- URL contains `/fact-check/`, `/factcheck/`, `/claims/`
- Page is structured as: "Claim: X" / "Rating: True/False/Mixed" / "Why:"
- A verdict word prominently displayed (True, False, Mostly True,
  Misleading, Pants on Fire, etc.)
- Article body evaluates a specific public claim
- Author byline + organizational sourcing

**Eligibility is strict.** Per Google docs (as of 2026-06):
- Site must publish multiple ClaimReview pages, not a one-off
- Site must follow general structured-data guidelines and Search
  Essentials
- Political-entity sites (campaigns, parties, elected officials) are
  NOT eligible

If the user's site is not an established fact-checking organization,
**flag eligibility concern up front** in the report. They can still use
the schema for LLM/KG signals, but rich results won't surface.

---

## Required schema.org properties

- `claimReviewed` — concise summary of the evaluated claim (Google
  recommends < 75 characters)
- `reviewRating` — `Rating` object with `ratingValue`, `bestRating`,
  `worstRating`, `alternateName` (the verdict label)
- `url` — link to the full fact-check article on your domain

---

## Required for Google Rich Results (ClaimReview)

Same as schema.org required. Plus the eligibility criteria above.

---

## Recommended (Google)

- `author` — `Organization` or `Person` doing the fact-check
- `itemReviewed` — `Claim` object with:
  - `Claim.author` — original claim-maker (Organization or Person)
  - `Claim.datePublished`
  - `Claim.appearance` — where the claim appeared (NewsArticle,
    SocialMediaPosting, etc.)
  - `Claim.firstAppearance` — earliest known appearance

---

## LLM/KG signal extras

- **`Claim.appearance` as full `OpinionNewsArticle` or similar** —
  context for the LLM about WHERE the claim appeared, not just the
  claim text
- **`reviewRating.alternateName`** — the human verdict label ("False",
  "Mostly True"). LLMs surface these directly.
- **`author.sameAs`** — link the fact-checking org to Wikipedia / IFCN
  signatory page
- **Multiple `Claim.appearance` entries** — when the claim went viral
  across multiple platforms

---

## Common gaps

- `reviewRating` missing `alternateName` (verdict label) — without it,
  no verdict word surfaces
- `claimReviewed` longer than 75 characters (Google truncates)
- No `itemReviewed.appearance` to source the claim
- `author` as plain text instead of Organization/Person
- `Claim.appearance.author` missing (who originally made the claim)

---

## Common mistakes

- Treating opinion as fact-check (ClaimReview is for verifiable claims
  about reality, not value judgments)
- `reviewRating.ratingValue` without `bestRating`/`worstRating` — Google
  can't normalize the verdict
- Marking up a roundup ("here are claims people made about X") instead
  of an individual fact-check per page
- `claimReviewed` paraphrased so heavily it no longer represents the
  original claim
- Using ClaimReview on satire, parody, or opinion content

---

## Accuracy traps

- The fact-check article must actually evaluate the claim — don't mark
  up commentary or opinion as ClaimReview
- `reviewRating` must reflect the verdict the article actually delivers
- `claimReviewed` text must be findable in the original source
  (`Claim.appearance.url`)
- Political-entity sites should NOT use this markup (per Google
  eligibility)

---

## Cross-link recommendations

```
ClaimReview
  ├─ author ─────────► Organization (the fact-checker, @id to canonical)
  ├─ itemReviewed ───► Claim
  │     ├─ author ───► Organization / Person (claim-maker)
  │     └─ appearance ─► OpinionNewsArticle / SocialMediaPosting[]
  │           └─ publisher ─► Organization
  └─ reviewRating ───► Rating (with alternateName as verdict)
```

The fact-checking Organization should be a canonical site-wide entity,
not inlined per article.

---

## Rich Results eligibility summary

| Result type | Eligible | Notes |
|---|---|---|
| Fact-check rich result | ✓ if org qualifies | Strict eligibility; not for general sites |
| Fact-check tag in news | ✓ | Same eligibility |
| Knowledge Panel inclusion | Possible | KG/editorial, not direct |

**Most sites are not eligible** for ClaimReview rich results. The skill's
report should flag this up front so users don't expect SERP features
they won't get. The schema still adds value for LLM/KG signals on a
fact-check page even without rich-result eligibility.

---

## Worked example

See [`examples/claimreview-report.md`](../../examples/claimreview-report.md)
— synthetic audit based on Google's canonical ClaimReview example
("The world is flat" claim with "False" verdict).
