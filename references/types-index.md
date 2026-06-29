# Archetype rubric — coverage index

Per-archetype audit checklists. SKILL.md references these.

Schema.org has ~800 types. We don't ship a fixed catalog — the skill
handles arbitrary types by going to schema.org vocabulary directly.
These files are *deepened rubrics* for common archetypes where Google's
Rich Results rules and LLM-signal best practices add specificity beyond
the schema.org vocabulary itself.

## Status

| Archetype | Detailed rubric | Worked example | Notes |
|---|---|---|---|
| AboutPage / Person | ✓ [aboutpage-person.md](types/aboutpage-person.md) | ✓ [about-us-report.md](../examples/about-us-report.md) | Dogfood (jsonld.com) |
| Article / BlogPosting / NewsArticle | ✓ [article-blogposting.md](types/article-blogposting.md) | ✓ [article-report.md](../examples/article-report.md) | Dogfood (jsonld.com); Rich Results eligible |
| Product | ✓ [product.md](types/product.md) | ✓ [product-report.md](../examples/product-report.md) | Google reference; Product Snippet + Merchant Listing eligible |
| Recipe | ✓ [recipe.md](types/recipe.md) | ✓ [recipe-report.md](../examples/recipe-report.md) | Google reference; Recipe + Guided Recipes eligible |
| Event | ✓ [event.md](types/event.md) | ✓ [event-report.md](../examples/event-report.md) | Google reference; Event rich results eligible |
| LocalBusiness | ✓ [localbusiness.md](types/localbusiness.md) | ✓ [localbusiness-report.md](../examples/localbusiness-report.md) | Google reference (Restaurant); primary signal is GBP, JSON-LD supports |
| JobPosting | ✓ [jobposting.md](types/jobposting.md) | ✓ [jobposting-report.md](../examples/jobposting-report.md) | Google reference; Google for Jobs eligible |
| ClaimReview (fact-check) | ✓ [claimreview.md](types/claimreview.md) | ✓ [claimreview-report.md](../examples/claimreview-report.md) | Google reference; STRICT eligibility (fact-checking orgs only) |
| FAQPage | ✓ [faqpage.md](types/faqpage.md) | ✓ [faqpage-report.md](../examples/faqpage-report.md) | Google SERP snippet removed 2026-05-07; schema still consumed by LLMs / AI search / voice / scrapers |
| HowTo | TODO | — | ⚠ Deprecated for desktop (2023); still useful for LLM/voice |
| Course | TODO | — | Rich Results eligible |
| Book | TODO | — | Book Actions eligible |
| VideoObject | TODO | — | Rich Results eligible |
| QAPage | TODO | — | ⚠ Deprecated for general sites (2026); community Q&A only |
| Movie | TODO | — | Rich Results eligible |
| Dataset | TODO | — | Rich Results eligible |
| SoftwareApplication | TODO | — | Rich Results eligible |
| CollectionPage / Blog index | TODO | — | Informational |
| Generic WebPage | TODO | — | Fallback when nothing more specific applies |

## How to read a rubric file

Each `types/<archetype>.md` has:

1. **When to classify as this** — content signals that trigger this archetype
2. **Required schema.org properties** — minimum for validity
3. **Required for Google Rich Results** — additional props Google demands
4. **Recommended** — Google's "we strongly suggest" list
5. **LLM/KG signal extras** — properties that strengthen Knowledge Graph
   and AI-search comprehension beyond Google rich results
6. **Common gaps** — what to look for in gap analysis
7. **Common mistakes** — what to flag if present incorrectly
8. **Accuracy traps** — content-must-exist rules specific to this type
   (e.g., FAQPage requires visible Q&A on the page)
9. **Cross-link recommendations** — how this archetype should link to
   other entities via `@id`
10. **Rich Results eligibility** — which rich result types this archetype
    can produce, and what each requires

## Adding a new archetype

Pick one from the TODO list above. Reference an existing rubric file for
shape. Write the worked example by auditing a real page (dogfood — better
than synthetic examples). Update this index.
