<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference Event
  example at developers.google.com/search/docs/appearance/structured-data/
  event. URLs and entities are fictional. Read for format only, never
  reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/events/kira-morrison-snickertown (synthetic)

**Status:** ✓ STRONG · Google's reference example
**Page type:** Event · subtype: MusicEvent (implied)
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Single `Event` block with all schema.org and Google-required props plus
`offers`, `performer`, `organizer`, `eventStatus`, and `image`. Timezone
offsets present on `startDate`/`endDate` — critical Google requirement
often missed. Could be tightened by using a more specific subtype
(`MusicEvent`) and adding `eventAttendanceMode`.

---

## Page audit

### Graph nodes (1 top-level + 5 nested)

| Type | Status |
|---|---|
| Event | ✓ all required + most recommended |
| Place (location) | ✓ name, address |
| PostalAddress | ✓ all 5 fields (streetAddress, locality, postalCode, region, country) |
| Offer | ✓ url, price, priceCurrency, availability, validFrom |
| PerformingGroup (performer) | ✓ name |
| Organization (organizer) | ✓ name, url |

### Cross-linking

Self-contained Event with nested entities. No `@id`s used — acceptable
for a single concrete event page. Multi-event sites should give each
recurring `Place` (venue) a canonical `@id` to consolidate.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google Event required:** ✓ name + startDate (with timezone offset)
  + location.address all present
- **Timezone offset on startDate/endDate:** ✓ (Google requirement; common
  failure)

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Event rich snippet | ✓ | All required props |
| Event listing carousel | ✓ | image + eventStatus present |
| Ticket availability badge | ✓ | offers.availability set |
| Date in SERP | ✓ | startDate with timezone |

---

## Optional enrichments

1. **More specific subtype: `MusicEvent`** — currently `Event`. Using
   `MusicEvent` adds context for music-specific KG/LLM signals.
2. **`eventAttendanceMode`** — declare
   `https://schema.org/OfflineEventAttendanceMode` explicitly (or
   `MixedEventAttendanceMode` if streamed).
3. **`performer.@id` to canonical** — if Kira and Morrison is a
   recurring performer on the site, link to canonical PerformingGroup
   entity.
4. **`organizer.@id` to canonical** — same for organizer if site-wide.
5. **Multiple `offers`** — different tier tickets (general admission,
   VIP, etc.) as Offer array.
6. **`maximumAttendeeCapacity`** on Place — venue capacity signal.
7. **`workPerformed`** — link to MusicComposition / MusicAlbum entities
   for songs being performed (LLM signal).
8. **`isAccessibleForFree`** — boolean.
9. **`previousStartDate`** if this is a rescheduled date.

### Notably already present (don't change)

- Timezone offset (`-05:00`) on `startDate` and `endDate` — Google
  requires this; often missed
- `eventStatus` explicitly set to `EventScheduled` (vs. omitted, which
  is treated as scheduled by default but explicit is better)
- Three image aspect ratios
- `offers.validFrom` set — sale start time
- Full PostalAddress with all 5 fields
- `organizer.url` provides off-event canonical home

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

In a real event-heavy site (concert series, conference site), the site
index would check:
- Same Place (venue) used across events — should have canonical `@id`
- Recurring organizer → canonical Org `@id`
- Performer entities shared across multiple event pages

---

## Questionnaire results

No questions asked — Google's canonical example, all entities inferable.

---

## Paste-able block

No changes needed. Existing block:

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "The Adventures of Kira and Morrison",
  "startDate": "2025-07-21T19:00-05:00",
  "endDate": "2025-07-21T23:00-05:00",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "Place",
    "name": "Snickerpark Stadium",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "100 West Snickerpark Dr",
      "addressLocality": "Snickertown",
      "postalCode": "19019",
      "addressRegion": "PA",
      "addressCountry": "US"
    }
  },
  "image": [
    "https://example.com/photos/1x1/photo.jpg",
    "https://example.com/photos/4x3/photo.jpg",
    "https://example.com/photos/16x9/photo.jpg"
  ],
  "description": "The Adventures of Kira and Morrison is coming to Snickertown in a can't miss performance.",
  "offers": {
    "@type": "Offer",
    "url": "https://www.example.com/event_offer/12345_202403180430",
    "price": 30,
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "validFrom": "2024-05-21T12:00"
  },
  "performer": { "@type": "PerformingGroup", "name": "Kira and Morrison" },
  "organizer": {
    "@type": "Organization",
    "name": "Kira and Morrison Music",
    "url": "https://kiraandmorrisonmusic.com"
  }
}
```

---

## Report metadata

```
Source: Google's reference Event example
Synthetic page URL: example.com/events/kira-morrison-snickertown
Eligibility checked: Event snippet, carousel, ticket badge
```
