# Extraction patterns — what to scrape before asking

The questionnaire (SKILL.md §2h) is the LAST resort, not the first.
Before asking the user any question, attempt to extract the answer from:

1. The target page's HTML
2. The target page's existing JSON-LD blocks
3. The site index (`.jsonld/site-index.json`)
4. Persistent answers (`.jsonld/answers.json`)
5. Sibling pages discovered during the site scan (especially `/about/`,
   `/contact/`, `/team/`, homepage footer)

Only ask the user when ALL of these come back empty or ambiguous. And
when you do ask, say *why* — "no social profile links found in the
page HTML — please provide" makes the ask credible.

---

## Pattern: social profiles / `sameAs`

This is the single most common foot-gun. **Never ask for sameAs URLs
that are linked from the page.** Extract first.

### Where to look

1. **All `<a href>` links** on the target page, especially in:
   - `<header>` social icon cluster
   - `<footer>` social icon cluster
   - Contact / About sections
   - Author bio block
2. **Site-wide social links** — pulled from the site index. Header/footer
   social icons usually appear sitewide; one scan = all candidates.
3. **`<link rel="me">`** in `<head>` (IndieWeb convention, Mastodon)
4. **`<link rel="author">`** in `<head>`
5. **OpenGraph metadata:**
   - `<meta property="og:see_also">`
   - `<meta property="profile:username">` (Facebook-style)
   - `<meta name="twitter:site">` / `<meta name="twitter:creator">`
6. **Existing JSON-LD on this OR any indexed page** — `Person.sameAs`,
   `Organization.sameAs` arrays
7. **Wikipedia / Wikidata** mentions in body content (text or links)

### Domain list to grep `<a href>` for

Known social, profile, and identity domains:

```
twitter.com           x.com              linkedin.com
facebook.com          instagram.com      threads.net
youtube.com           tiktok.com         pinterest.com
github.com            gitlab.com         bitbucket.org
mastodon.social       mastodon.*         bsky.app
post.news             threads.com
amazon.com/stores/    amazon.com/author/
goodreads.com         librarything.com
medium.com            substack.com       hashnode.dev
dev.to                stackoverflow.com  stackexchange.com
behance.net           dribbble.com       deviantart.com
producthunt.com       angel.co           crunchbase.com
patreon.com           buymeacoffee.com   kofi.com
spotify.com           soundcloud.com     apple.com/podcasts
twitch.tv             vimeo.com
en.wikipedia.org      wikidata.org
google.com/search?kgmid=
yelp.com              tripadvisor.com    foursquare.com
last.fm               imdb.com
researchgate.net      orcid.org          scholar.google.com
```

This list is illustrative, not exhaustive. Schema.org `sameAs` accepts
any authoritative URL.

### What to do with extracted candidates

Present them to the user as confirmation, not a blank ask:

> "I found these social/profile URLs linked from the homepage and
> footer:
>  - https://twitter.com/<handle>
>  - https://github.com/<user>
>  - https://linkedin.com/in/<user>
>
> Confirm these all belong to the Person/Org you're auditing, mark any
> wrong, and add any I missed (e.g., Google KG `kgmid`, Wikipedia entry,
> Amazon author profile if not linked publicly)."

This is collaborative, not extractive.

---

## Pattern: postal address

### Where to look

- `<address>` HTML element
- microformats classes: `h-card`, `p-adr`, `p-street-address`,
  `p-locality`, `p-region`, `p-postal-code`, `p-country-name`
- `schema.org/PostalAddress` in existing JSON-LD anywhere on the site
- Footer text matching `\d+\s+\w+\s+(St|Ave|Blvd|Rd|Dr|Way|Pl)` and
  common city/state patterns
- Google Maps embed `<iframe>` (the embed URL often contains coordinates
  and may include the address)
- `<meta property="business:contact_data:street_address">` (OG Business)

### What to ask only if missing

Address sub-fields not visible (e.g., postal code if address is
abbreviated, country code if implied).

---

## Pattern: phone, email, URL

- **Phone:** `tel:` href in any `<a>`. Also raw E.164 patterns
  (`\+\d{10,15}`) and US-format `(\d{3})\s*\d{3}-\d{4}`.
- **Email:** `mailto:` href.
- **Canonical URL:** `<link rel="canonical">`, `<meta property="og:url">`,
  or default to the URL being audited.

Never ask the user for a phone, email, or canonical URL that's already
on the page.

---

## Pattern: opening hours (LocalBusiness)

- Visible labels: "Mon-Fri 9am-5pm" patterns
- `<meta property="business:hours:*">` (OG Business)
- microformats `h-card` `p-tel` and time blocks
- Existing JSON-LD `openingHoursSpecification` arrays

Parse visible text into structured `OpeningHoursSpecification` candidates
and confirm with user, don't ask cold.

---

## Pattern: identity (Person / Organization)

### Person

- `<meta name="author">`
- Byline element: `<span class="author">`, `.byline`, `.post-author`,
  `[rel="author"]`
- Author bio block at end of articles
- `<link rel="author" href="">`
- Existing JSON-LD `Article.author`, `Person` on this or sibling pages
- `og:profile:first_name` / `og:profile:last_name`

### Organization

- `<meta property="og:site_name">`
- `<title>` (the brand often appears as a suffix: "Page Title | Brand")
- Footer copyright text ("© 2026 BrandName")
- Logo link's `alt` text or surrounding text
- Existing JSON-LD `WebSite.publisher`, `Article.publisher`, `Organization`
- Multiple-page consistency from the site index

---

## Pattern: page-type-specific fields

### Recipe

- Ingredients: `<ul>` or `<ol>` near "Ingredients" heading
- Instructions: `<ol>` near "Instructions" / "Directions" / "Steps"
- Times: visible labels "Prep: 10 min" / "Cook: 30 min" / "Ready in"
- Yield: "Serves 4" / "Makes 12 cookies" patterns
- Nutrition: visible nutrition table or callout

### Product

- Price: `$X.XX` patterns, `<meta property="product:price:amount">`,
  `<meta property="og:price:amount">`
- Currency: `<meta property="product:price:currency">`,
  `<meta property="og:price:currency">`
- SKU: visible labels "SKU: X" or in product-spec tables
- Stock: "In stock" / "Out of stock" text, `<meta property="product:availability">`
- Reviews: review count and ratings visible on the page

### Event

- Dates / times: visible "When" / "Date" / "Time" labels
- Location: visible "Where" / "Venue" labels; map embeds
- Tickets: `<a>` to ticket URLs, visible price tiers
- Performer: visible "Featuring" / "With" labels

### Article

- Headline: `<h1>`, `<meta property="og:title">`,
  `<meta name="twitter:title">`
- Published date: `<meta property="article:published_time">`, visible
  date in byline, `<time datetime="">`
- Modified date: `<meta property="article:modified_time">`
- Author: see Person identity above
- Image: `<meta property="og:image">`, primary `<img>` in article body

### JobPosting

- Title: `<h1>`
- Posted date: visible "Posted X days ago" or "Posted on" labels
- Salary: visible "$X-Y" or "X/hour" patterns
- Location: visible labels or `<meta>`
- Employment type: visible "Full-time" / "Part-time" / "Contract" labels
- Apply URL: "Apply" button `<a href>`

### LocalBusiness

- Cuisine / category: visible labels, category navigation, breadcrumbs
- Menu link: visible "Menu" link in nav
- Reviews: review section, "X reviews" link, schema embedded by review
  platforms
- Hours: see opening hours pattern above

---

## Universal: existing JSON-LD as input

Before doing anything else, parse every `<script type="application/ld+json">`
block on the target page. The most-detailed answer to most questions is
often already there — the user shouldn't be asked for `Person.name` if a
Person node already declares it.

Treat existing JSON-LD as the most authoritative inference source
**unless** content-match check (SKILL.md §2c) flags a mismatch with
visible content.

---

## When to actually ask

After the extraction pass, ask only for:

1. **Strategic decisions** that aren't inferable (sub-brand vs parent
   Org architecture, canonical @id choices)
2. **Off-page facts** the user owns (KG `kgmid` if not linked,
   private/internal identifiers, awards/honors not on the page)
3. **Confirmation of inferred candidates** before generating
4. **Disambiguation** when extraction returns multiple plausible
   candidates and the rubric can't pick

Frame asks as confirmation when possible:

> "I found N social URLs. Confirm/correct/add."

Not:

> "What are your social URLs?"

The first is collaborative. The second tells the user you didn't bother
to look.
