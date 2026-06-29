<!--
  SHAPE REFERENCE ONLY. Synthetic audit demonstrating how the skill
  handles a DEPRECATED rich-result type (FAQPage, removed from Google
  Search 2026-05-07). URLs and content are fictional. Read for format
  only, never reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/help/billing-faq (synthetic)

**Status:** ✓ VALID & WIDELY CONSUMED · Google SERP snippet removed 2026-05-07
**Page type:** FAQPage
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## Framing note: Google SERP change ≠ schema deprecation

**Google removed the FAQ rich result from its SERP on 2026-05-07.** That
is a Google display decision affecting one consumer.

The schema.org `FAQPage` type itself is unchanged and still parsed by
many other consumers: LLMs (ChatGPT, Claude, Gemini), AI search engines
(Bing AI, Perplexity, Brave, You.com), voice assistants, scrapers,
automation tools, internal site search, and accessibility tooling.

So: no SERP-visible Q&A snippet in Google from this markup, but
plenty of other places still benefit. Implementing FAQPage in 2026+
remains a reasonable choice if the non-Google ecosystem matters to you.

---

## TL;DR

Schema is well-structured: FAQPage with mainEntity containing three
Question/Answer pairs. Questions match visible page headings, answers
match visible body text — accuracy-first guideline satisfied. However,
post-deprecation, this markup buys LLM/AI-search visibility only, not
Google rich results.

---

## Page audit

### Graph nodes (1 top-level + 6 nested)

| Type | Status |
|---|---|
| FAQPage | ✓ mainEntity (Question array) |
| Question[] × 3 | ✓ name, acceptedAnswer |
| Answer[] × 3 | ✓ text |

### Cross-linking

Standard FAQPage shape. Could be enriched with `about` / `mentions` /
`Answer.author` / `Answer.citation` for LLM signals, but the basic
nested structure is correct.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Content-match check:** PASS — assuming page actually shows these
  Q&As. If schema includes questions not visible on page, that remains a
  violation even post-deprecation.

### Visibility / consumption

| Consumer | Status | Notes |
|---|---|---|
| Google SERP FAQ snippet | ✗ | Removed 2026-05-07 |
| LLMs (ChatGPT, Claude, Gemini, etc.) | ✓ | Parse FAQPage broadly |
| AI search (Bing AI, Perplexity, Brave, You.com) | ✓ | Same |
| Voice assistants | ✓ | Q&A is voice-natural |
| Scrapers, CMS automation, third-party tools | ✓ | Standard schema.org |
| Internal site search / accessibility | ✓ | Independent of any SERP |
| Knowledge Graph entity context | ✓ | Still useful |

---

## Optional enrichments (LLM/comprehension only)

Since rich results are gone, these are pure LLM/comprehension plays:

1. **`Answer.author`** — who authored each answer (Person or
   Organization). Establishes E-E-A-T even outside of rich results.
2. **`Answer.dateCreated`** — when the answer was last updated.
3. **`Answer.upvoteCount`** — if the FAQ has voting.
4. **`Answer.citation`** — sources cited in each answer.
5. **`Answer.url`** — anchor link to the answer on the page (deep
   linkability).
6. **`FAQPage.about`** — primary topic as Thing/DefinedTerm.
7. **`FAQPage.mentions`** — entities discussed in the answers.
8. **Plain-text `Answer.text`** (no HTML) — cleaner for LLM parsing.

### Notably already present (don't change)

- Q&A structure correctly nested
- Question text matches page headings
- Answer text matches visible page content
- Single `acceptedAnswer` per Question (correct for FAQPage; QAPage
  would allow multiple `suggestedAnswer`)

---

## Recommendation

Honest framing for this report's recipient:

> "Your FAQPage schema is correct and widely consumed. Google removed
> the FAQ rich result from its SERP on 2026-05-07, so you won't see a
> Q&A snippet in Google search from this markup — but Google is one
> consumer. LLMs (ChatGPT, Claude, Gemini), AI search engines (Bing AI,
> Perplexity, Brave, You.com), voice assistants, scrapers, and many
> automation tools still parse and use FAQPage. If you care about that
> visibility, keep the schema. If Google SERP rich results were the
> only reason you implemented it, you can weigh the cost of maintaining
> it against the remaining consumer base. Either choice is defensible
> in 2026+."

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

In a real audit of a help-center site, the site index would identify
all FAQPage occurrences and surface the deprecation finding once at the
site level rather than per page.

---

## Questionnaire results

For a real audit, the skill would ask:
- "Are you implementing this for Google rich results, or for LLM/AI
  search visibility?" — answers determine the recommendation framing
- "Is the visible Q&A on the page authoritatively answered, or
  community-sourced?" — determines whether FAQPage or QAPage is correct

---

## Paste-able block

No changes needed if keeping for LLM/comprehension purposes.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How do I update my billing email?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to Account Settings → Billing → Email and enter the new address. A verification link will be sent to confirm."
      }
    },
    {
      "@type": "Question",
      "name": "Can I get a refund?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Refunds are available within 30 days of purchase for unused subscription time. Contact support@example.com to request one."
      }
    },
    {
      "@type": "Question",
      "name": "What payment methods do you accept?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We accept all major credit cards, PayPal, and bank transfers in USD, EUR, and GBP."
      }
    }
  ]
}
```

---

## Report metadata

```
Source: Synthetic example (Google removed FAQPage example post-deprecation)
Synthetic page URL: example.com/help/billing-faq
Eligibility framing: DEPRECATED for Google rich results; valid for LLM
Recommendation: Keep schema only if LLM/comprehension is the goal
```
