# Rubric — Event

## When to classify as this

Content signals:
- URL contains `/event/`, `/events/`, `/shows/`, `/concert/`, `/conference/`
- Page has a date/time prominently displayed
- Page has a venue/location
- Ticket purchase or RSVP UI
- "Get tickets" / "Register" CTAs
- Performer or speaker list

Subtypes to consider: `BusinessEvent`, `ChildrensEvent`, `ComedyEvent`,
`CourseInstance`, `DanceEvent`, `DeliveryEvent`, `EducationEvent`,
`ExhibitionEvent`, `Festival`, `FoodEvent`, `Hackathon`, `LiteraryEvent`,
`MusicEvent`, `PublicationEvent`, `SaleEvent`, `ScreeningEvent`,
`SocialEvent`, `SportsEvent`, `TheaterEvent`, `VisualArtsEvent`.

If the page is for a single concrete event, use the most specific subtype.
For event listings (collection of upcoming events), use `ItemList`
containing Event entities.

---

## Required schema.org properties

- `name` — full title of the event
- `startDate` — ISO 8601 with timezone offset
- `location` — `Place` with `address` (or `VirtualLocation` for online)

---

## Required for Google Rich Results (Event)

- `name`
- `startDate` (ISO 8601 with timezone, e.g., `2025-07-21T19:00-05:00`)
- `location.@type` = `Place`
- `location.address` — full PostalAddress

For virtual/hybrid events: `location` as `VirtualLocation` with `url`.

---

## Recommended (Google)

- `description`
- `endDate` (ISO 8601 with timezone)
- `eventStatus` — `https://schema.org/EventScheduled`, `EventCancelled`,
  `EventMovedOnline`, `EventPostponed`, `EventRescheduled`
- `eventAttendanceMode` — `OfflineEventAttendanceMode`,
  `OnlineEventAttendanceMode`, `MixedEventAttendanceMode`
- `image` — array of multiple aspect ratios
- `location.name`
- `offers` (Offer or array of Offer)
  - `offers.availability` — schema.org/InStock, SoldOut, etc.
  - `offers.price`
  - `offers.priceCurrency`
  - `offers.validFrom`
  - `offers.url`
- `organizer` (Organization or Person)
- `performer` (Person, PerformingGroup, or array)
- `previousStartDate` — for rescheduled events

---

## LLM/KG signal extras

- **`performer` with `sameAs`** — links performers to canonical identity
  entities (Wikipedia, official sites, social profiles)
- **`organizer` with `@id` to canonical Org** — not inline
- **`maximumAttendeeCapacity`** — sizing signal
- **`subEvent`** — sessions within a conference, songs in a setlist
- **`workPerformed`** — for music/theater events, link to CreativeWork
  for the work being performed
- **`isAccessibleForFree`** — boolean, useful filter signal
- **`typicalAgeRange`** — audience signal
- **`audience`** with `audienceType` — targeted attendees

---

## Common gaps

- Missing timezone offset in `startDate` (just `2025-07-21T19:00` with
  no zone) — Google requires the offset
- No `endDate` even when known
- No `offers` block on a ticketed event
- `eventStatus` missing during the COVID era was a common gap; still
  worth including
- No `eventAttendanceMode` for virtual/hybrid events
- Performer as a string, not a Person/Org entity
- Organizer inlined when a site-wide canonical Org exists

---

## Common mistakes

- `startDate` without timezone — invalid for Google
- Treating a recurring event as a single event (use multiple Event
  entities with different `startDate`s, or `subEvent` array)
- `location.address` missing required PostalAddress sub-fields
  (`streetAddress`, `addressLocality`, `addressCountry`)
- `offers.url` pointing to homepage instead of the ticket page
- `image` with non-resolvable URLs
- Confusing `Event` page (single concrete event) with `EventSeries`
  (recurring/multi-date)

---

## Accuracy traps

- Don't keep schema for past events as "upcoming" — update `eventStatus`
  to `EventScheduled` only for actual upcoming
- Don't mark sold-out events as `InStock`
- Cancelled events MUST set `eventStatus` to `EventCancelled` — Google
  uses this to inform users
- Don't list performers who aren't actually performing

---

## Cross-link recommendations

```
Event (or subtype)
  ├─ location ──────► Place ──► address ──► PostalAddress
  ├─ organizer ─────► Organization (@id to canonical)
  ├─ performer ─────► Person[] / PerformingGroup[]
  ├─ offers ────────► Offer[] (one per ticket type)
  ├─ image ─────────► ImageObject or URL[]
  ├─ workPerformed ─► CreativeWork[]
  └─ subEvent ──────► Event[] (sessions/songs)
```

Place entity can be cross-referenced across multiple events at the same
venue — give recurring venues a canonical `@id`.

---

## Rich Results eligibility summary

| Result type | Eligible | Requires |
|---|---|---|
| Event rich snippet | ✓ | name + startDate (with timezone) + location.address |
| Event listing carousel | ✓ | All required + image + eventStatus |
| Ticket availability | ✓ | offers with availability + price + priceCurrency |
| Knowledge Panel inclusion | Possible | KG editorial decision, not direct |

---

## Worked example

See [`examples/event-report.md`](../../examples/event-report.md) —
synthetic audit based on Google's canonical Event example (The Adventures
of Kira and Morrison concert).
