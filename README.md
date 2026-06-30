# jsonld-audit

A Claude Code skill for auditing JSON-LD structured data on real websites.

This is a work in progress! Super beta as of now, but it works for me. I use it to basically drop in on (mainly smaller) websites 

Reads what's already on your pages. Judges whether the schema matches the content. Walks your sitemap and flags cross-page `@id` issues that no single-page validator catches. Writes a markdown report. Does not edit your files - it's report-only by design.

The companion blog post [here](https://jsonld.com/jsonld-audit-skill/) 

## How to install

```bash
# Grab the latest release
curl -L https://github.com/patrickcoombe/json-ld-claude-skill/releases/latest/download/jsonld-audit.tar.gz \
  -o ~/jsonld-audit.tar.gz

# Install as a Claude Code skill
mkdir -p ~/.claude/skills
cd ~/.claude/skills && tar xzf ~/jsonld-audit.tar.gz
```

Open Claude Code in any project and trigger with phrases like:

- "audit my JSON-LD on https://example.com/about"
- "check my schema markup"
- "review the structured data on this URL"
- "site-wide JSON-LD audit for https://example.com"

The skill creates a `.jsonld/` directory in whatever folder you ran it from for the site-index cache and persistent answers. Add it to `.gitignore` if you don't want it committed.

## What it does

Two phases per audit:

1. **Site-index pass** (deterministic, no LLM judgment). Walks your `sitemap.xml`, extracts every `<script type="application/ld+json">` block on every page, and builds an entity registry: every `@id`, where it's defined, where it's referenced, and where conflicts exist.

2. **Single-page deep audit**. Fetches the target URL. Classifies the page archetype from content (not from user input). Audits the existing schema against three axes: schema.org validity, Google Rich Results eligibility, and LLM / KG signal density. Runs gap analysis. Cross-references against the site-wide registry. Writes a markdown report.

## What the report contains

- Status headline (`STRONG, no required changes` / `STRONG with site-wide note` / `Required changes: [list]`)
- Site-index context table
- Per-block audit with cross-link integrity check
- Rich Results eligibility per declared type, with honest "eligible != displayed" framing
- Optional enrichments, clearly marked as optional (not errors)
- "Notably already present (don't change)" section that preserves your deliberate choices across runs
- Site-wide findings (the cross-page stuff)
- Paste-able JSON-LD block

## Archetypes with detailed rubrics

These have dedicated audit checklists in `references/types/`:

- AboutPage / Person
- Article / BlogPosting / NewsArticle
- Product
- Recipe
- Event
- LocalBusiness
- JobPosting
- ClaimReview (fact-check)
- FAQPage (with current deprecation framing)

Every other schema.org type is handled by a universal meta-rubric in `SKILL.md`. Schema.org has ~800 types - this skill audits against the actual vocabulary, not a fixed list.

## Repo layout

```
SKILL.md                          The skill itself (Claude Code loads this)
references/
  persistence.md                  .jsonld/answers.json + site-index.json schemas
  types-index.md                  Archetype coverage map
  extraction-patterns.md          What to grep from HTML before any questionnaire
  types/                          Per-archetype audit rubrics
examples/                         Worked example audit reports (shape references)
```

## What it doesn't do

- **Not a bulk generator.** If you have a 200-page site with no JSON-LD anywhere, dedicated generators are faster. This skill is audit-first by design.
- **No HTTP integration with the schema.org validator yet.** Validation is by inspection in v0.1.x - real wiring is on the roadmap.
- **Does not edit your repo files.** Report-only. You paste the suggested JSON-LD yourself.
- **Won't explain ranking drops.** Schema is one signal among many. The skill audits schema and only schema.

## What's next

- HTTP integration with schema.org validator
- Standalone CLI sharing the same audit library (for CI use)
- Template clustering for sites with many similar pages (audit one, apply to N)
- More archetype rubrics (currently 9 of the ~30 Google Rich-Result-eligible types)

## Roadmap / contribution

Open an issue if you find a bug, a wrong finding, a missing archetype, or a finding that's right but framed poorly. I dogfood this on jsonld.com regularly so feedback lands fast.

## License

MIT - see `LICENSE`.
