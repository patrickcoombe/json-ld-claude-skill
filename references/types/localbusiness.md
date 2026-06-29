# Rubric — LocalBusiness

## When to classify as this

Content signals:
- Single physical location with address
- "Visit us", "Directions", "Hours" CTAs
- Phone number prominently displayed
- Map embed
- Reviews from customers about the physical business
- URL pattern like `/locations/<city>` or `/<service>/<city>`

Use the most specific subtype available:
- `Restaurant`, `BarOrPub`, `CafeOrCoffeeShop`, `FastFoodRestaurant`,
  `IceCreamShop` — food
- `Store`, `BookStore`, `ClothingStore`, `HardwareStore` — retail
- `MedicalBusiness`, `Dentist`, `Optician`, `Physician` — health
- `AutoBodyShop`, `AutoRepair`, `GasStation` — auto
- `HairSalon`, `BeautySalon`, `DaySpa`, `NailSalon` — beauty
- `LegalService`, `Attorney` — legal
- `RealEstateAgent` — real estate
- `LocalBusiness` — fallback when none more specific fits

For chains with multiple locations: ONE LocalBusiness entity per location,
each with its own canonical URL. Don't aggregate into a single entity.

---

## Required schema.org properties

- `name`
- `address` (`PostalAddress` with at minimum `streetAddress`,
  `addressLocality`, `addressRegion`, `addressCountry`)

---

## Required for Google Rich Results (LocalBusiness)

Same as schema.org. Note: most LocalBusiness rich results (Knowledge
Panel, Maps card) come from Google Business Profile, NOT schema.org
JSON-LD. JSON-LD on the page is supporting evidence, not the primary
signal.

---

## Recommended (Google)

- `aggregateRating` — `ratingValue`, `reviewCount` or `ratingCount`
- `department` — nested LocalBusiness for sub-units (e.g., bakery
  department inside a grocery store)
- `geo` — `GeoCoordinates` with `latitude` + `longitude`
- `menu` — URL for food establishments
- `openingHoursSpecification` — array of `OpeningHoursSpecification`
- `priceRange` — `$`, `$$`, `$$$`, `$$$$`
- `review` — `Review` array (or single)
- `servesCuisine` — restaurants
- `telephone` — primary phone with country code
- `url` — canonical URL for THIS location
- `image` — exterior, interior, food, products
- `sameAs` — social profiles, Yelp, TripAdvisor, etc.

---

## LLM/KG signal extras

- **`sameAs`** with Google Business Profile URL (KG anchor)
- **`hasMap`** — Google Maps URL or KML
- **`paymentAccepted`** — "Cash, Credit Card, Cryptocurrency"
- **`currenciesAccepted`** — for multi-currency businesses
- **`smokingAllowed`** — boolean
- **`isAccessibleForFree`**
- **`publicAccess`** — boolean
- **`acceptedTypeOfPayment`** — payment methods detail
- **`branchOf`** — for chain locations, link to parent Organization `@id`
- **`founder`, `foundingDate`** — story signals
- **`employee`** — for personal-brand local businesses (key staff)
- **`knowsAbout`** — services offered, useful for LLM queries

---

## Common gaps

- LocalBusiness without `openingHoursSpecification` (single biggest gap)
- No `geo` coordinates
- No `priceRange` for restaurants/retail
- `aggregateRating` missing despite visible review stars on the page
- No `sameAs` linking to Google Business Profile / Yelp / industry
  directories
- Single phone string without `+1` country code
- Generic `LocalBusiness` type when a specific subtype exists (Restaurant,
  Dentist, etc.)
- Hours stored as free-text "Mon-Fri 9-5" rather than structured

---

## Common mistakes

- One LocalBusiness entity for multiple physical locations (must be one
  per location, each with own canonical URL)
- `address.addressCountry` missing or as country name instead of ISO
  country code ("US" not "United States")
- `openingHoursSpecification` with `dayOfWeek` as wrong format (must be
  array or `https://schema.org/Monday` URL)
- `telephone` as fragmentary string ("call us") instead of E.164 format
- `aggregateRating.ratingValue` outside `worstRating`/`bestRating` range
- Inline `review` content fabricated or unverified
- `geo` coordinates that don't match the address

---

## Accuracy traps

- Hours marked up MUST match hours on the page and Google Business Profile
- Don't fabricate reviews. If you have real reviews, mark them up; if
  not, omit `review`.
- `aggregateRating` count must match actual review count visible on the
  page or from a verifiable source
- `priceRange` should reflect actual menu/pricing — don't oversell

---

## Cross-link recommendations

```
LocalBusiness (or subtype)
  ├─ address ─────────────► PostalAddress
  ├─ geo ─────────────────► GeoCoordinates
  ├─ openingHoursSpecification ─► OpeningHoursSpecification[]
  ├─ review ──────────────► Review[]
  │     └─ author ────────► Person
  ├─ aggregateRating ─────► AggregateRating
  ├─ branchOf ────────────► Organization (parent chain, @id)
  ├─ department ──────────► LocalBusiness[] (sub-units)
  └─ sameAs ──────────────► [URL array — GBP, Yelp, social]
```

---

## Rich Results eligibility summary

| Result type | Eligible | Notes |
|---|---|---|
| Local Business snippet | ✓ | name + address required |
| Knowledge Panel | Possible | Primarily from Google Business Profile, JSON-LD supports |
| Maps card | Possible | Same as Knowledge Panel |
| Reviews stars | ✓ | aggregateRating + review |
| Hours in SERP | ✓ | openingHoursSpecification |

**JSON-LD is rarely the primary signal for LocalBusiness rich results —
Google Business Profile is.** Report should frame this honestly: schema
supports and verifies GBP data; it doesn't replace claiming the GBP
listing.

---

## Worked example

See [`examples/localbusiness-report.md`](../../examples/localbusiness-report.md)
— synthetic audit based on Google's canonical Restaurant example
(Dave's Steak House).
