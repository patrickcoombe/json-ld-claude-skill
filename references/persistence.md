# Persistence — file formats

The skill writes two JSON files to `.jsonld/` in the user's project root:

- `answers.json` — user-supplied facts and decisions, accumulates over time
- `site-index.json` — deterministic output of the site-scan phase, cached

Both are versioned. The skill MUST read both before any audit. SKILL.md §
"Initial assessment" describes the loading order.

---

## `.jsonld/answers.json`

User-supplied context. Persisted across runs. Updated on every
questionnaire response. The skill reads this BEFORE asking any
questions and skips anything already answered.

### Schema

```jsonc
{
  "version": "0.1.0",
  "lastModified": "ISO-8601 timestamp",

  "preferences": {
    "mode": "both" | "google" | "llm",
    "reportPath": "./" | "./reports/" | "<custom>"
  },

  "entities": {
    "<stable-key>": {
      "type": "<schema.org type>",
      "@id": "<canonical URL>",
      "name": "<human name>",
      "canonical": true | false,
      "isOffSite": true | false,
      "parentEntity": "<stable-key of parent>" | null,
      "notes": "<free text — surfaced in reports as 'don't change' context>"
    }
  },

  "decisions": {
    "<decision-key>": {
      "decision": "<one-line decision>",
      "rationale": "<why — surfaced in reports>",
      "decidedOn": "YYYY-MM-DD",
      "scope": "site" | "page:<url>" | "type:<schema.org type>"
    }
  },

  "facts": {
    "<entity-key>.<fact-key>": {
      "value": <any JSON>,
      "source": "user-confirmed" | "inferred" | "external"
    }
  }
}
```

### Stable-key conventions

Keys are dot-separated, lowercase, stable across runs:

- `person.canonical` — primary Person entity for the site
- `person.<role>` — additional Persons (e.g., `person.cofounder`)
- `organization.parent` — top-level Organization
- `organization.subbrand` — sub-brand under parent
- `organization.publisher` — publisher of Articles, may equal parent or subbrand
- `book.primary` / `book.<slug>` — Book entities
- `website.canonical` — WebSite entity for the domain

Don't generate new keys when an existing one applies. Prefer extending
the existing entity with more `facts` over creating a new key.

### Example — jsonld.com

> **SHAPE REFERENCE ONLY.** This is real data from one specific site
> (jsonld.com) for illustration. Never import these `@id`s, names,
> `sameAs` URLs, decisions, or `notes` into `answers.json` for any
> other site. See SKILL.md "Examples are illustrative — never import
> their data."

```json
{
  "version": "0.1.0",
  "lastModified": "2026-06-29T12:00:00Z",

  "preferences": {
    "mode": "both"
  },

  "entities": {
    "person.canonical": {
      "type": "Person",
      "@id": "https://elite-strategies.com/people/patrick-coombe/#person",
      "name": "Patrick Coombe",
      "canonical": true,
      "isOffSite": true,
      "parentEntity": null,
      "notes": "Canonical lives on elite-strategies.com for KG continuity. Do not propose moving the @id to jsonld.com."
    },
    "organization.parent": {
      "type": "Organization",
      "@id": "https://elite-strategies.com/#organization",
      "name": "Elite Strategies",
      "canonical": true,
      "isOffSite": true,
      "parentEntity": null
    },
    "organization.subbrand": {
      "type": "Organization",
      "@id": "https://jsonld.com/#organization",
      "name": "JSONLD.COM",
      "canonical": true,
      "isOffSite": false,
      "parentEntity": "organization.parent",
      "notes": "Sub-brand under Elite Strategies. Used as publisher of articles on jsonld.com."
    },
    "book.primary": {
      "type": "Book",
      "@id": "https://elite-strategies.com/people/patrick-coombe/#book",
      "name": "Learn SEO: An On-Page SEO Tutorial",
      "canonical": true,
      "isOffSite": true,
      "parentEntity": null
    }
  },

  "decisions": {
    "person-id-off-site": {
      "decision": "Person @id lives on elite-strategies.com, not jsonld.com",
      "rationale": "Knowledge Graph continuity — KG already associates Patrick with the elite-strategies URL pattern from years of inbound signals",
      "decidedOn": "2026-04-24",
      "scope": "site"
    },
    "publisher-subbrand-intentional": {
      "decision": "JSONLD.COM Organization is the publisher of articles on jsonld.com; Elite Strategies is the parent",
      "rationale": "Two-tier brand architecture. Sub-brand publishes; parent owns the sub-brand.",
      "decidedOn": "2026-06-29",
      "scope": "site"
    }
  },

  "facts": {
    "person.canonical.sameAs": {
      "value": [
        "https://www.google.com/search?kgmid=/g/11x1sjjc3l",
        "https://www.linkedin.com/in/patrickcoombe/",
        "https://elite-strategies.com/people/patrick-coombe/"
      ],
      "source": "user-confirmed"
    }
  }
}
```

### Read/write rules

- **Read** at start of every audit. Apply BEFORE classifying or questionnaire.
- **Write** when the user answers a questionnaire question. Always update
  `lastModified`.
- **Never overwrite silently.** If a field already exists and a new value
  conflicts, ask the user which is correct.
- **Versioning:** if `version` is older than current skill version, run
  migration step (write new fields, preserve old ones, bump version).

---

## `.jsonld/site-index.json`

Deterministic output of the site-scan phase. No LLM judgment. Cached
across runs with a TTL.

### Schema

```jsonc
{
  "version": "0.1.0",
  "generatedAt": "ISO-8601 timestamp",
  "ttlHours": 24,
  "sourceSite": "https://example.com",

  "discovery": {
    "method": "sitemap" | "crawl" | "user-list",
    "sitemapUrls": ["<url>"],
    "pagesDiscovered": <int>,
    "pagesScanned": <int>,
    "samplingStrategy": "all" | "cluster-sample" | "user-list",
    "robotsTxtRespected": true
  },

  "registry": {
    "<@id>": {
      "type": "<schema.org type>",
      "name": "<from JSON-LD>",
      "definedOn": ["<url>"],
      "referencedOn": ["<url>"],
      "consistent": true | false,
      "conflicts": [
        {
          "url": "<url>",
          "issue": "<description of inconsistency>"
        }
      ]
    }
  },

  "issues": [
    {
      "kind": "duplicate-identity" | "orphan-reference" | "inconsistent-definition" | "single-use-definition" | "parse-error",
      "severity": "error" | "warning" | "info",
      "@id": "<affected @id or null>",
      "urls": ["<url>"],
      "description": "<human readable>"
    }
  ],

  "perPageSummary": {
    "<url>": {
      "blocks": <int>,
      "topLevelTypes": ["<type>"],
      "@ids": ["<@id>"],
      "parseErrors": []
    }
  }
}
```

### Example — jsonld.com (truncated)

> **SHAPE REFERENCE ONLY.** Real data from jsonld.com for illustration.
> Never copy these `@id`s, URLs, or entity names into a `site-index.json`
> for another site.

```json
{
  "version": "0.1.0",
  "generatedAt": "2026-06-29T12:00:00Z",
  "ttlHours": 24,
  "sourceSite": "https://jsonld.com",

  "discovery": {
    "method": "sitemap",
    "sitemapUrls": [
      "https://jsonld.com/sitemap-index.xml",
      "https://jsonld.com/sitemap-0.xml"
    ],
    "pagesDiscovered": 56,
    "pagesScanned": 5,
    "samplingStrategy": "all",
    "robotsTxtRespected": true
  },

  "registry": {
    "https://elite-strategies.com/people/patrick-coombe/#person": {
      "type": "Person",
      "name": "Patrick Coombe",
      "definedOn": [
        "https://jsonld.com/",
        "https://jsonld.com/about-us/",
        "https://jsonld.com/blog/",
        "https://jsonld.com/book/",
        "https://jsonld.com/from-wordpress-to-astro/"
      ],
      "referencedOn": [
        "https://jsonld.com/about-us/",
        "https://jsonld.com/from-wordpress-to-astro/"
      ],
      "consistent": true,
      "conflicts": []
    },
    "https://jsonld.com/#organization": {
      "type": "Organization",
      "name": "JSONLD.COM",
      "definedOn": ["https://jsonld.com/from-wordpress-to-astro/"],
      "referencedOn": ["https://jsonld.com/from-wordpress-to-astro/"],
      "consistent": true,
      "conflicts": []
    }
  },

  "issues": [
    {
      "kind": "single-use-definition",
      "severity": "warning",
      "@id": "https://jsonld.com/#organization",
      "urls": ["https://jsonld.com/from-wordpress-to-astro/"],
      "description": "Organization 'JSONLD.COM' defined only on article pages but used as publisher. No canonical definition page (/, /about-us/ would be expected homes)."
    }
  ],

  "perPageSummary": {
    "https://jsonld.com/about-us/": {
      "blocks": 1,
      "topLevelTypes": ["AboutPage", "ImageObject", "BreadcrumbList", "WebSite", "Person", "Organization", "Book"],
      "@ids": [
        "https://jsonld.com/about-us/#webpage",
        "https://jsonld.com/about-us/#primaryimage",
        "https://jsonld.com/about-us/#breadcrumb",
        "https://jsonld.com/#website",
        "https://elite-strategies.com/people/patrick-coombe/#person",
        "https://elite-strategies.com/#organization",
        "https://elite-strategies.com/people/patrick-coombe/#book"
      ],
      "parseErrors": []
    }
  }
}
```

### Read/write rules

- **Read** at start of every audit. Check `generatedAt + ttlHours` — if
  expired, rebuild.
- **Write** at end of site-scan phase. Overwrites previous index.
- **Forced refresh:** user can pass `--refresh-index` to bypass TTL.
- **Cap size:** if registry exceeds 5MB, switch to summary mode (drop
  `referencedOn` details, keep counts).

---

## File location

Default: `<cwd>/.jsonld/` where `<cwd>` is the directory the skill was
invoked from (typically the user's project root).

Override: respect `JSONLD_DIR` environment variable if set.

Create the directory if it doesn't exist. Add `.jsonld/` to `.gitignore`
suggestions in the first-run output — these files contain user-specific
context and shouldn't necessarily be committed (though some users will
want to; it's their call).

---

## Migration / versioning

When SKILL.md version bumps and file `version` is older:

1. Read with old schema
2. Apply migrations (additive only — never drop fields)
3. Write back with new `version` and updated `lastModified`
4. Surface migration outcome in the report

Never break user data. If migration is uncertain, ask before mutating.
