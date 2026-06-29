# Rubric — JobPosting

## When to classify as this

Content signals:
- URL contains `/jobs/`, `/careers/`, `/job-posting/`, `/positions/`
- Page has a job title as `<h1>`
- Page lists requirements, responsibilities, qualifications
- Salary or compensation info
- "Apply" CTA
- Posted date and/or application deadline

For job boards aggregating many postings: one JobPosting per detail page,
not one collection page with all jobs as JobPosting.

---

## Required schema.org properties

- `title` — the job title (NOT the page title)
- `description` — full job description, HTML allowed
- `datePosted` — ISO 8601 date
- `hiringOrganization` (Organization)
- `jobLocation` (Place with PostalAddress) OR `applicantLocationRequirements`
  for fully remote roles

---

## Required for Google Rich Results (JobPosting)

Same as schema.org required. Additional considerations:

- For **fully remote** jobs: `jobLocationType` = "TELECOMMUTE" and
  `applicantLocationRequirements` instead of `jobLocation`
- For **hybrid** jobs: include both `jobLocation` (where the office is)
  and note hybrid status in description

---

## Recommended (Google)

- `applicantLocationRequirements` — geographic eligibility
- `baseSalary` — `MonetaryAmount` with `value` (`QuantitativeValue`)
- `directApply` — boolean, whether Google can use direct-apply integration
- `employmentType` — `FULL_TIME`, `PART_TIME`, `CONTRACTOR`, `TEMPORARY`,
  `INTERN`, `VOLUNTEER`, `PER_DIEM`, `OTHER`
- `identifier` — `PropertyValue` with employer-internal job ID
- `jobLocationType` — `TELECOMMUTE` for fully remote
- `validThrough` — application deadline ISO 8601

---

## LLM/KG signal extras

- **`hiringOrganization.sameAs`** — link to canonical Org identity
  (Wikipedia, Crunchbase, LinkedIn company page)
- **`hiringOrganization.logo`** — required for Google but also a strong
  visual signal
- **`industry`** — high-level industry classification
- **`occupationalCategory`** — O*NET-SOC code for standardized matching
- **`responsibilities`, `qualifications`, `skills`, `educationRequirements`,
  `experienceRequirements`** — granular, machine-readable. AI matching
  loves these.
- **`workHours`** — schedule detail beyond `employmentType`
- **`jobBenefits`** — benefits string
- **`jobImmediateStart`** — boolean, urgency signal
- **`incentiveCompensation`** — bonus/commission detail

---

## Common gaps

- `description` as plain text when HTML is allowed and more useful
- No `baseSalary` (Google strongly prefers this; ranking signal)
- Missing `validThrough` (job stays "live" in Google long past closing)
- `employmentType` missing (filter signal in job results)
- `hiringOrganization.logo` missing (required for some Google placements)
- Generic `jobLocation` with city only, no street address
- No `identifier` for tracking and de-duplication
- Skills/requirements buried in description rather than as separate props

---

## Common mistakes

- **Old / closed jobs left with valid schema** — Google penalizes
  expired postings still claiming `JobPosting`. Either remove the page,
  remove the schema, or update `validThrough` to past + `jobImmediateStart`
  to false.
- `datePosted` matching the page-load date instead of the actual posting
  date — invalid signal
- `hiringOrganization.name` differs from the brand on the page
- `baseSalary` as a single number instead of `MonetaryAmount` →
  `QuantitativeValue` structure
- `validThrough` in the past with no other indicator the job is closed
- Multiple JobPostings on one page (use one per detail page)
- `jobLocation.address` missing `addressCountry` or other required
  PostalAddress fields

---

## Accuracy traps

- Posting MUST be a real, currently-open job to qualify for rich results
- `description` content must match what's visible on the page
- Don't mark up a "we're hiring" landing page with a single JobPosting —
  needs to be a specific role
- Salary must reflect the actual offer range; don't lowball or overstate

---

## Cross-link recommendations

```
JobPosting
  ├─ hiringOrganization ──► Organization (@id to canonical Org)
  ├─ jobLocation ─────────► Place ──► PostalAddress
  ├─ baseSalary ──────────► MonetaryAmount ──► QuantitativeValue
  ├─ identifier ──────────► PropertyValue
  ├─ employerOverview ────► (text)
  └─ applicantLocationRequirements ─► Country / AdministrativeArea
```

For job boards: each JobPosting links to the canonical hiring
Organization, not a fake "JobBoard" Org.

---

## Rich Results eligibility summary

| Result type | Eligible | Requires |
|---|---|---|
| Job listing rich snippet | ✓ | All required props |
| Google for Jobs (vertical search) | ✓ | All required + valid validThrough + accurate location |
| Salary indication | ✓ | baseSalary structured properly |
| Apply with Google | ✓ | directApply=true + proper application URL |

**Google for Jobs is a significant traffic source for hiring pages.**
JobPosting markup is high-payoff for sites actually posting roles.

---

## Worked example

See [`examples/jobposting-report.md`](../../examples/jobposting-report.md)
— synthetic audit based on Google's canonical JobPosting example
(Software Engineer at Google).
