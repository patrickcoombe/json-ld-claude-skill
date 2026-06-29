<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference
  LocalBusiness example (Restaurant subtype) at developers.google.com/
  search/docs/appearance/structured-data/local-business. URLs and entities
  are fictional. Read for format only, never reuse data when auditing
  real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/restaurant-locations/manhattan (synthetic)

**Status:** ✓ STRONG · Google's reference example
**Page type:** Restaurant (LocalBusiness subtype)
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Restaurant entity with all schema.org required + most Google-recommended
props: full PostalAddress, geo coordinates, four OpeningHoursSpecification
periods, priceRange, servesCuisine, telephone, menu URL, and an inline
review. Uses the specific `Restaurant` subtype rather than generic
`LocalBusiness`. Most of the LocalBusiness-quality gain on this archetype
comes from Google Business Profile, not JSON-LD — see notes.

---

## Page audit

### Graph nodes (1 top-level + 5 nested)

| Type | Status |
|---|---|
| Restaurant | ✓ name, address, all 10 recommended Google props |
| PostalAddress | ✓ all 5 fields |
| Review | ✓ reviewRating, author |
| Rating | ✓ ratingValue, bestRating |
| Person (review author) | ✓ name |
| GeoCoordinates | ✓ latitude, longitude |
| OpeningHoursSpecification[] × 4 | ✓ dayOfWeek, opens, closes |

### Cross-linking

Self-contained Restaurant — no `@id` references. For a chain with
multiple locations, each location page would have its own Restaurant
entity, all with `branchOf` → parent `Organization` `@id`.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google LocalBusiness required:** ✓ name + address (with all
  PostalAddress sub-fields)

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Local Business snippet | ✓ | Required props present |
| Knowledge Panel | Possible | Mostly from Google Business Profile — JSON-LD supports |
| Maps card | Possible | Same as Knowledge Panel |
| Hours in SERP | ✓ | Full OpeningHoursSpecification array |
| Reviews stars | Partial | Single review present; aggregateRating would be stronger |
| Price level in SERP | ✓ | priceRange set |

---

## Optional enrichments

1. **`aggregateRating`** — currently only one inline `review`. Adding
   AggregateRating with ratingValue/reviewCount enables review stars in
   SERP.
2. **`sameAs`** — link to Google Business Profile, Yelp, TripAdvisor,
   OpenTable. Strong KG anchor and the GBP link is critical.
3. **`branchOf` → parent Organization** — if this is a chain location.
4. **`hasMap`** — Google Maps URL for the location.
5. **`paymentAccepted`** — payment methods string.
6. **`acceptsReservations`** — boolean.
7. **`smokingAllowed`** — boolean.
8. **`@id`** on the Restaurant — gives this location a stable canonical
   identifier for cross-page reference (e.g., if other pages reference
   this Restaurant entity).
9. **More reviews** — single review is light; AggregateRating with
   reviewCount of actual reviews is the stronger signal.

### Notably already present (don't change)

- Specific subtype `Restaurant` rather than generic `LocalBusiness` —
  enables food-specific Google signals
- Full `OpeningHoursSpecification` array covering all 7 days
- `geo` coordinates that align with the address
- `priceRange` set
- `servesCuisine` declared
- `menu` URL — strong restaurant signal
- E.164 phone format (`+12122459600`)
- ISO country code in `addressCountry`

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

For a multi-location restaurant chain in a real audit:
- One Restaurant entity per location, each with own URL
- All linked via `branchOf` → parent `Organization` `@id`
- Site index would verify the parent Org is canonically defined on the
  brand homepage
- Each location's `@id` should be unique (the URL with fragment is
  conventional)

---

## Questionnaire results

No questions asked — Google's canonical example, all entities inferable.

---

## Paste-able block

No changes needed. Existing block (OpeningHoursSpecification truncated
to 1 of 4 entries; full example at Google's docs):

```json
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "image": ["https://example.com/photos/1x1/photo.jpg"],
  "name": "Dave's Steak House",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "148 W 51st St",
    "addressLocality": "New York",
    "addressRegion": "NY",
    "postalCode": "10019",
    "addressCountry": "US"
  },
  "review": {
    "@type": "Review",
    "reviewRating": { "@type": "Rating", "ratingValue": 4, "bestRating": 5 },
    "author": { "@type": "Person", "name": "Lillian Ruiz" }
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 40.761293,
    "longitude": -73.982294
  },
  "url": "https://www.example.com/restaurant-locations/manhattan",
  "telephone": "+12122459600",
  "servesCuisine": "American",
  "priceRange": "$$$",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday"],
      "opens": "11:30",
      "closes": "22:00"
    }
  ],
  "menu": "https://www.example.com/menu"
}
```

---

## Report metadata

```
Source: Google's reference LocalBusiness (Restaurant) example
Synthetic page URL: example.com/restaurant-locations/manhattan
Eligibility checked: Local Business, hours, reviews, price level
Honest framing: GBP claim is primary signal; JSON-LD supports
```
