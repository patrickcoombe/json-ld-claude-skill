# Rubric — Article / BlogPosting / NewsArticle

`Article` is the base type. `BlogPosting` is the right pick for blog
posts. `NewsArticle` is for journalism (additional Google requirements).
This rubric covers all three; flag the differences inline.

## When to classify as this

Content signals:
- URL under `/blog/`, `/news/`, `/posts/`, `/articles/`
- Has a publication date in metadata or visible byline
- Has a single author
- Long-form prose with a clear headline
- `<article>` HTML element wrapping main content

Pick subtype:
- Blog under company/personal site → `BlogPosting`
- News publication / journalism → `NewsArticle`
- Other long-form (case studies, whitepapers) → `Article`

---

## Required schema.org properties

- `headline`
- `image`
- `datePublished`
- `author` (Person or Organization)

---

## Required for Google Rich Results

**Article rich results (carousels, Top Stories):**
- All schema.org required props above
- `publisher` (Organization with `name` and `logo.url`)
- `dateModified`
- `image` as ImageObject with `width` + `height` (or absolute URL
  reachable by Googlebot)
- For `NewsArticle`: more demanding — must be journalistic content,
  publisher must be a news organization, additional date precision

---

## Recommended

- `mainEntityOfPage` → WebPage `@id`
- `description`
- `wordCount`
- `articleSection` — category/topic
- `keywords` — array of terms
- `inLanguage`
- `dateModified`
- `image` with multiple aspect ratios (16:9, 4:3, 1:1) for SERP flexibility
- `isPartOf` → Blog or Periodical entity

---

## LLM/KG signal extras

- **`about`** — array of `Thing`/`DefinedTerm` entities the article is
  *about* (topical authority signal). Strong LLM signal.
- **`mentions`** — entities mentioned in the body. Could be `Organization`,
  `Person`, `Product`, `Place`, `CreativeWork`. Link by `@id` where the
  entity is canonical somewhere.
- **`backstory`** — narrative about how the article came together.
  Editorial transparency signal.
- **`speakable`** — `SpeakableSpecification` pointing to summary/intro
  paragraphs. Voice + AI-assistant readability.
- **`citation`** — array of cited works.
- **`author.sameAs`** if the author Person doesn't have a strong canonical
  entity elsewhere.
- **`copyrightYear`, `copyrightHolder`** for licensing clarity.
- **`ImageObject.caption` + `license` + `creator`** on the article image.

---

## Common gaps to look for

- Article without `author` entity (just a string name)
- Article with inline `publisher` Organization instead of `@id` reference
  to a canonical site-wide Org
- Missing `dateModified` (Google specifically wants this for Article RR)
- Image without dimensions (Google requirement for RR)
- No `mainEntityOfPage` cross-link to WebPage
- No `articleSection` or `keywords`
- Article body discusses multiple named entities but no `mentions` array
- No `isPartOf` link to the parent Blog/Periodical

---

## Common mistakes

- Using `Article` when `BlogPosting` is more specific (Google handles
  both; specificity is preferred)
- Using `NewsArticle` for non-journalistic content — risks Google
  treating it as misleading markup
- Multiple Article blocks on the same URL (one per page is the rule)
- `headline` longer than 110 characters (Google truncation guidance)
- `author` as a string `"Jane Doe"` instead of a Person entity
- `publisher` Organization missing `logo.url` (Google RR requirement)
- `image` as a relative URL — must be absolute
- `datePublished` in the future or `dateModified` before `datePublished`

---

## Accuracy traps

- Don't claim `datePublished` doesn't match the visible date on the page
- Don't list `author` who didn't write the article
- Don't include `mentions` for entities not actually discussed
- `articleSection` should match the actual taxonomy of the site
- `keywords` shouldn't be a SEO stuffing list — relate to actual content

---

## Cross-link recommendations

A well-modeled Article looks like this:

```
BlogPosting (or Article / NewsArticle)
  ├─ mainEntityOfPage ─► WebPage (#webpage on this URL)
  ├─ author ──────────► Person (@id to canonical Person entity)
  ├─ publisher ───────► Organization (@id to canonical Org)
  ├─ image ───────────► ImageObject
  ├─ isPartOf ────────► Blog / Periodical
  ├─ about ───────────► Thing[] / DefinedTerm[]   (LLM signal)
  └─ mentions ────────► Thing[]                    (LLM signal)

WebPage
  ├─ isPartOf ────────► WebSite
  ├─ primaryImage ────► ImageObject
  └─ breadcrumb ──────► BreadcrumbList
```

If using a separate sitewide entity block (e.g., Astro layout injection),
the Article's `author` and `publisher` `@id`s should resolve into that
block. Cross-block references are valid; flag them in single-page-strict
mode but accept them as a design choice.

---

## Rich Results eligibility summary

| Result type | Eligible? | Requires |
|---|---|---|
| Article (general carousels) | ✓ | All schema.org required + publisher + dateModified + sized image |
| Top Stories (NewsArticle only) | ✓ if journalism | NewsArticle type + AMP or strict News quality |
| Breadcrumbs in SERP | ✓ | BreadcrumbList alongside |
| Sitelinks search box | n/a | Comes from WebSite, not Article |

**Eligibility ≠ display.** Google decides Article rich result display
algorithmically based on quality, authority, freshness, and topic. Don't
imply schema alone unlocks them.

---

## Subtype notes

### BlogPosting
- Most common pick for blogs
- Same requirements as Article
- Use `isPartOf` → `Blog` entity

### NewsArticle
- Additional Google quality bar: actual journalism, news org publisher
- Better suited for `dateline`, `printSection`, `printPage` if relevant
- `NewsArticle.alternativeHeadline` for editorial subheads

### Article (base)
- Use when neither subtype is a clean fit (case studies, whitepapers,
  long-form essays without a blog wrapper)

---

## Worked example

See [`examples/article-report.md`](../../examples/article-report.md) —
audits `https://jsonld.com/from-wordpress-to-astro/`. Dual-block
architecture (page + sitewide injection), all Google required props
present, surfaced a real cross-page Organization @id inconsistency
through the site-index pass.
