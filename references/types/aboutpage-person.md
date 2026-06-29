# Rubric — AboutPage / Person

## When to classify as this

Content signals:
- URL contains `/about` (`/about-us/`, `/about/`, `/team/<person>`, `/people/<name>`)
- `<h1>` is a person name or "About"
- Page body is biographical (background, role, expertise, contact)
- Author/profile pattern: photo + bio + credentials + social links

If the page is biographical for a single named person, the **primary
entity is `Person`** and the page wraps it in `AboutPage` (or
`ProfilePage` for social-profile-style pages). Distinguish from
`ContactPage` (just contact details) and from `OrganizationPage` (about
the company, not a person).

---

## Required schema.org properties

### AboutPage
- `url`
- `name`
- `inLanguage` (recommended sitewide)

### Person
- `name`
- `givenName`, `familyName` (recommended for KG)
- `url` (canonical URL for the person)
- `image`

---

## Required for Google Rich Results

**Person and AboutPage have no Rich Results eligibility for non-public-
figure use cases.** Knowledge Panel is editorial / KG-derived, not
JSON-LD-triggered. State this plainly in the report — users expect SERP
wins from Person schema and won't get them directly.

---

## Recommended (schema.org + Google)

### Person
- `jobTitle`
- `worksFor` (linked Organization by `@id`)
- `sameAs` (array — see LLM signals)
- `description`
- `disambiguatingDescription` — for people with common names
- `birthPlace`, `address` (where appropriate)
- `nationality`
- `knowsLanguage`
- `gender`
- `alumniOf`
- `hasOccupation` (richer than `jobTitle`; supports O*NET codes)

---

## Signal extraction notes (before questionnaire)

For this archetype, attempt to extract these from the page HTML before
asking the user. See [`extraction-patterns.md`](../extraction-patterns.md)
for full patterns.

- **`sameAs` candidates** — scan all `<a href>` in header, footer,
  contact section, author bio for known social/profile domains
  (twitter.com, linkedin.com, github.com, mastodon, bsky, amazon stores,
  goodreads, etc.). Header/footer social clusters appear sitewide; one
  scan covers all candidates. Cross-check against any existing
  `Person.sameAs` arrays in JSON-LD anywhere in the site index.
  **Never ask the user to list sameAs URLs that are already linked
  from the page.**
- **Person identity (name, role)** — page byline, author bio block,
  `<meta name="author">`, sitewide Person entity in existing JSON-LD,
  page title pattern ("About [Name]")
- **`jobTitle`** — usually visible in bio text or byline
- **`alumniOf`** — sometimes named in bio body
- **`worksFor`** — usually in bio; cross-check against site-wide
  canonical Org from site index
- **`image`** — `<meta property="og:image">`, primary `<img>` in the
  bio block, profile photo

Only ASK the user for things that cannot be extracted:
- KG `kgmid` (rarely linked from public pages)
- Off-page awards, certifications, speaking events
- Less-public sameAs (Wikipedia, Amazon author page, IFCN signatory
  page, etc.) if not linked from the site
- Confirmation of disambiguation when multiple candidates are plausible

---

## LLM/KG signal extras

**This archetype is heavy on the LLM axis.** Person pages are exactly where
Knowledge Graph signals concentrate.

- **`sameAs` density** — every authoritative URL for the entity:
  - Google KG `kgmid` URL (`https://www.google.com/search?kgmid=...`) FIRST
  - LinkedIn, X/Twitter, GitHub, Facebook, Instagram, YouTube, Bluesky,
    Mastodon, Threads
  - Wikipedia/Wikidata if present
  - Amazon author profile if author
  - Personal site + project sites
  - Goodreads / IMDB / academic profiles where relevant
  - Aim for 10+ entries on a strong Person; quality > raw count
- **`knowsAbout`** — array of topics. KG topical authority signal.
- **`memberOf`** — professional associations, military service (link to
  Organization for the service branch)
- **`award`** — recognitions, certifications, honors
- **`subjectOf`** — link to media appearances:
  - `PodcastEpisode`, `NewsArticle`, `VideoObject`, `CreativeWork`
  - Each as its own entity, ideally with `@id`
- **`mentions`** on AboutPage — entities discussed on the page
- **`AboutPage.speakable`** — `SpeakableSpecification` for voice/AI
- **`ImageObject.caption` + `license`** — AI image provenance

---

## Common gaps to look for

- Person without `sameAs` (single biggest gap)
- `sameAs` without Google KG `kgmid` URL (huge KG signal missing)
- `jobTitle` set but no `worksFor` Organization
- No `disambiguatingDescription` on a person with a common name
- Description mentions military service / awards / education but none
  are modeled as entities
- No `knowsAbout` array even though the bio enumerates expertise areas
- Media appearances referenced in bio but not modeled as `subjectOf`

---

## Common mistakes

- Person `@id` defined locally to the AboutPage URL (e.g.,
  `https://example.com/about-us/#person`) when the person has a stronger
  canonical home elsewhere. If a stronger canonical exists (Wikipedia,
  org bio page, personal site), use that URL as the `@id` to consolidate
  KG identity.
- Multiple Person `@id`s for the same human across pages — should be one
  canonical `@id` everywhere.
- `worksFor` as inline Organization rather than `@id` reference to the
  site-wide canonical Org entity.
- `sameAs` with non-authoritative URLs (random blogs that mention the
  person — these dilute the signal).
- `image` as a string URL when an `ImageObject` `@id` reference would be
  more reusable.

---

## Accuracy traps

- Don't list `alumniOf` schools the person didn't attend.
- Don't claim `award` recognitions that can't be verified.
- `sameAs` URLs must actually be the person's profiles, not "people named
  similarly."
- Bio descriptions should match what's visible on the page.

---

## Cross-link recommendations

A strong Person on an AboutPage links out like this:

```
AboutPage
  ├─ about ──────────► Person (mainEntity also)
  ├─ mainEntity ─────► Person
  ├─ isPartOf ───────► WebSite
  ├─ primaryImage ───► ImageObject
  └─ breadcrumb ─────► BreadcrumbList

Person
  ├─ worksFor ───────► Organization (@id to canonical Org)
  ├─ memberOf ───────► Organization[] (associations, service)
  ├─ alumniOf ───────► CollegeOrUniversity[]
  ├─ author ─────────► Book[] / CreativeWork[]
  ├─ subjectOf ──────► CreativeWork[] / PodcastEpisode[]
  └─ sameAs ─────────► [URL array]
```

---

## Rich Results eligibility summary

| Result type | Eligible for AboutPage/Person? |
|---|---|
| Knowledge Panel | Not directly — editorial / KG-derived |
| Article carousel | No |
| Breadcrumbs | Yes (via BreadcrumbList) |
| Sitelinks search box | Yes (via WebSite SearchAction, not Person) |

**Report should state:** Person/AboutPage schema is primarily for
Knowledge Graph identity disambiguation and LLM context — not SERP
enhancements.

---

## Worked example

See [`examples/about-us-report.md`](../../examples/about-us-report.md) —
audits `https://jsonld.com/about-us/` (Patrick Coombe). 7-node `@graph`,
16-entry sameAs led by KG `kgmid`, off-site canonical `@id` strategy
deliberately preserved.
