<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference
  JobPosting example at developers.google.com/search/docs/appearance/
  structured-data/job-posting. URLs and entities are fictional. Read for
  format only, never reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/careers/software-engineer (synthetic)

**Status:** ✓ STRONG · Google's reference example
**Page type:** JobPosting
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Complete JobPosting with all 5 Google-required props plus identifier,
baseSalary (MonetaryAmount → QuantitativeValue), validThrough,
employmentType, and hiringOrganization with sameAs + logo. Strong
candidate for Google for Jobs vertical search and salary indication.
Description uses HTML (Google preference). Job description here is
generic — real audits should verify hiringOrganization matches the page.

---

## Page audit

### Graph nodes (1 top-level + 5 nested)

| Type | Status |
|---|---|
| JobPosting | ✓ all 5 Google-required + 4 recommended |
| Organization (hiringOrganization) | ✓ name, sameAs, logo |
| Place (jobLocation) | ✓ address |
| PostalAddress | ✓ all 5 fields |
| MonetaryAmount (baseSalary) | ✓ currency, value |
| QuantitativeValue | ✓ value, unitText |
| PropertyValue (identifier) | ✓ name, value |

### Cross-linking

No `@id` references. For a careers site posting multiple roles, all
JobPostings should reference the same `hiringOrganization.@id` for
graph consistency.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google JobPosting required:** ✓ title + description + datePosted +
  hiringOrganization + jobLocation all present
- **Google for Jobs eligibility:** ✓ + validThrough set

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Job listing rich snippet | ✓ | All required props |
| Google for Jobs (vertical) | ✓ | Required + validThrough |
| Salary indication | ✓ | baseSalary as MonetaryAmount → QuantitativeValue |
| Apply with Google | ✗ | `directApply` not set |

---

## Optional enrichments

1. **`directApply: true`** — if the apply flow is single-page on this
   URL, unlocks Apply with Google integration.
2. **`applicantLocationRequirements`** — for hybrid/remote roles or
   geographic eligibility constraints.
3. **`jobLocationType: "TELECOMMUTE"`** — if fully remote (would replace
   or augment `jobLocation`).
4. **`occupationalCategory`** — O*NET-SOC code for standardized job
   matching across boards.
5. **`industry`** — high-level classification.
6. **`skills`, `qualifications`, `responsibilities`, `educationRequirements`,
   `experienceRequirements`** — granular machine-readable instead of
   buried in description.
7. **`jobBenefits`** — benefits string.
8. **`workHours`** — schedule detail beyond `employmentType`.
9. **`@id`** on the JobPosting using the canonical job URL + `#posting`
   — useful if other pages reference this job.

### Notably already present (don't change)

- `validThrough` set — Google won't show expired listings
- `baseSalary` structured properly as MonetaryAmount → QuantitativeValue
  (not a single number)
- `identifier` as PropertyValue with employer-internal ID
- `hiringOrganization.sameAs` linking to canonical company URL
- `hiringOrganization.logo` (required for some Google placements)
- ISO 8601 dates
- `employmentType` set to a valid enum value
- HTML in `description` — Google preference

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

In a real careers site audit:
- Every JobPosting should share the same `hiringOrganization.@id`
- Org should be canonically defined on `/about/` or `/careers/`
- Watch for stale postings: jobs with `validThrough` in the past still
  declaring `JobPosting` schema. Google penalizes these. Real audits
  should sweep for expired postings.
- `identifier.value` should be unique per posting

---

## Questionnaire results

No questions asked — Google's canonical example, all entities inferable.

In a real audit, the questionnaire would likely surface:
- Is this position currently open?
- Confirm the `hiringOrganization.@id` matches your canonical Org

---

## Paste-able block

No changes needed. Existing block:

```json
{
  "@context": "https://schema.org/",
  "@type": "JobPosting",
  "title": "Software Engineer",
  "description": "<p>Google aspires to be an organization that reflects the globally diverse audience that our products and technology serve. We believe that in addition to hiring the best talent, a diversity of perspectives, ideas and cultures leads to the creation of better products and services.</p>",
  "identifier": {
    "@type": "PropertyValue",
    "name": "Google",
    "value": "1234567"
  },
  "datePosted": "2024-01-18",
  "validThrough": "2024-03-18T00:00",
  "employmentType": "CONTRACTOR",
  "hiringOrganization": {
    "@type": "Organization",
    "name": "Google",
    "sameAs": "https://www.google.com",
    "logo": "https://www.example.com/images/logo.png"
  },
  "jobLocation": {
    "@type": "Place",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "1600 Amphitheatre Pkwy",
      "addressLocality": "Mountain View",
      "addressRegion": "CA",
      "postalCode": "94043",
      "addressCountry": "US"
    }
  },
  "baseSalary": {
    "@type": "MonetaryAmount",
    "currency": "USD",
    "value": {
      "@type": "QuantitativeValue",
      "value": 40.00,
      "unitText": "HOUR"
    }
  }
}
```

---

## Report metadata

```
Source: Google's reference JobPosting example
Synthetic page URL: example.com/careers/software-engineer
Eligibility checked: Job snippet, Google for Jobs, salary indication
```
