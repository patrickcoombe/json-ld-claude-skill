# Rubric — FAQPage

## Status: Google rich result deprecated (May 2026); schema itself unchanged

Per Google's documentation:

> "The FAQ rich result feature is no longer shown in Google Search
> results, as announced in the changelog entry in May 2026."

Effective date: **2026-05-07**.

**What changed:** Google no longer displays FAQ snippets in search
results. That's a Google SERP feature decision, not a schema deprecation.

**What did NOT change:**
- `FAQPage` remains a valid schema.org type
- The JSON-LD still parses and is still consumed broadly
- LLMs (ChatGPT, Claude, Gemini), AI search (Bing AI, Perplexity, Brave,
  You.com), voice assistants, scrapers, internal site search,
  accessibility tooling, and many CMS/automation tools still read it
- Knowledge Graph entity context still benefits

**The skill should flag the Google-SERP change in any FAQPage audit so
users aren't surprised by missing snippets**, but should NOT treat
FAQPage as a dead schema. It remains a legitimate, useful markup
choice. The decision to mark up FAQs is now a non-Google-SERP decision
— there's still plenty of consumer ecosystem.

---

## When to classify as this

Content signals:
- Visible Q&A pattern on the page (heading = question, body = answer)
- URL contains `/faq/`, `/help/`, `/support/`
- Page has expandable accordions of Q&A
- Repeated "Q: ... A: ..." pattern

**Critical accuracy rule:** the questions and answers in JSON-LD must
match visible content on the page. Don't mark up FAQs that aren't
visible. Google guidance against this remains in effect even with
deprecation.

---

## Required schema.org properties

- `mainEntity` — array of `Question` items

For each `Question`:
- `name` — the question text
- `acceptedAnswer` — `Answer` with `text`

---

## Required for Google Rich Results

**Not applicable as of 2026-05-07** — Google removed FAQ rich results
from SERP display. The schema still parses; Google just doesn't render
the snippet. If the user is on a major news/health/government site,
some authoritative sites may still see editorial treatment, but it's
not automatic from the markup.

Other consumers (LLMs, AI search, voice, scrapers) read the schema
regardless of Google's display choice.

---

## Recommended

For LLM/KG signal density (since rich results are gone):

- `Question.answerCount` — number of answers (usually 1 for FAQPage)
- `Question.upvoteCount` if the FAQ has voting
- `Answer.upvoteCount`
- `Answer.url` — anchor link to the answer on the page
- `Answer.dateCreated` — when the answer was authored
- `Answer.author` — who answered (Organization or Person)

---

## LLM/KG signal extras

- **`Question.text` matching exact visible heading** — LLMs cross-check
- **`Answer.text` as plain prose** — strip HTML for cleanest LLM parsing
- **`mentions` on the FAQPage** — entities discussed in the answers
- **`about` on the FAQPage** — primary topic
- **`Answer.citation`** — sources cited in the answer (CreativeWork[])

---

## Common gaps

- Q&A visible on page but no FAQPage schema
- FAQPage schema present but `mainEntity` is empty or has only 1 question
  (FAQPage with one question may not be the right shape — consider
  `QAPage` instead)

---

## Common mistakes

- **Marking up FAQs not visible on the page** — Google guideline; even
  with deprecation this is still an integrity issue for LLMs
- Using `FAQPage` for promotional/sales FAQs that don't address user
  questions
- Multiple FAQPage blocks on one page
- `Answer.text` with HTML when plain text is cleaner
- Confusing `FAQPage` (one-to-one Q-A, single accepted answer) with
  `QAPage` (community Q&A with multiple answers, upvoting)

---

## Accuracy traps

- Same rule as pre-deprecation: don't mark up Q&A that doesn't exist on
  the page
- Don't fabricate questions to add keywords
- `Answer.text` must reflect the actual answer shown to users

---

## Cross-link recommendations

```
FAQPage
  ├─ mainEntity ──► Question[]
  │     └─ acceptedAnswer ──► Answer
  │           └─ author ────► Organization / Person (optional)
  ├─ about ───────► Thing / DefinedTerm (topic)
  └─ mentions ────► Thing[] (entities discussed)
```

---

## Visibility / consumption summary

| Consumer | Status | Notes |
|---|---|---|
| Google SERP FAQ snippet | ✗ removed 2026-05-07 | No SERP rendering |
| Google Knowledge Graph | ✓ | Still useful for entity context |
| Bing AI / Perplexity / Brave / You.com | ✓ | Ingest schema.org broadly |
| LLM training & retrieval (ChatGPT, Claude, Gemini) | ✓ | Parse structured data |
| Voice assistants | ✓ | Q&A is voice-natural |
| Scrapers, CMS automation, third-party tools | ✓ | Standard schema.org parsing |
| Internal site search / accessibility | ✓ | Same |

---

## Recommendation for users asking about FAQPage in 2026+

Honest report framing:

> "FAQPage is a valid schema.org type and is still parsed broadly — by
> LLMs, AI search engines (Bing/Perplexity/Brave/etc.), voice assistants,
> and scraping/automation tools. Google removed the FAQ rich result
> from its own SERP in May 2026, so you won't see a Q&A snippet in
> Google search from this markup, but that's one consumer, not the
> whole ecosystem. If the broader visibility matters to you, the
> markup is still worthwhile."

Don't tell users to add FAQPage specifically for "Google rich results"
— that's misleading post-2026-05-07. Frame it accurately: schema is
valid and consumed widely, Google's specific SERP feature is gone.

---

## Related — QAPage (different from FAQPage)

If the page is a community Q&A with multiple answers per question
(Stack Overflow, Quora-style), use `QAPage` with `mainEntity` =
single `Question` having multiple `suggestedAnswer` entries plus
optionally one `acceptedAnswer`. Different rich result, different
eligibility (also deprecated for general sites in 2026).

---

## Worked example

See [`examples/faqpage-report.md`](../../examples/faqpage-report.md) —
synthetic audit demonstrating the deprecated-rich-result framing.
