<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference Product
  example at developers.google.com/search/docs/appearance/structured-data/
  product-snippet. URLs and entities are fictional. Read for format only,
  never reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/anvil (synthetic)

**Status:** ✓ STRONG · Google's reference example
**Page type:** Product · archetype: Product
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Single `Product` block with all schema.org requirements plus complete
review, aggregateRating, and offers — qualifying for both Product Snippet
and Merchant Listing rich results. Brand modeled as a `Brand` entity.
Three image aspect ratios provided. Strong worked example of "what good
looks like" for an e-commerce product page.

---

## Page audit

### Graph nodes (1 top-level + 5 nested)

| Type | Status |
|---|---|
| Product | ✓ name, image (array), description, sku, mpn, brand, review, aggregateRating, offers |
| Brand | ✓ name |
| Review | ✓ reviewRating, author |
| Rating | ✓ ratingValue, bestRating |
| AggregateRating | ✓ ratingValue, reviewCount |
| Offer | ✓ url, priceCurrency, price, priceValidUntil, itemCondition, availability |

### Cross-linking

Single top-level Product with nested entities. No `@id`s used (acceptable
for self-contained leaf product page; would be required if Brand or
seller Organization were canonical site-wide).

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google Product Snippet:** required (name + aggregateRating + image) ✓
- **Google Merchant Listing:** required (name + image + offers.availability
  + offers.price + offers.priceCurrency) ✓

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Product Snippet (review stars) | ✓ | aggregateRating + review both present |
| Merchant Listing | ✓ | Full offer block with required props |
| Price drop badge | Possible | priceValidUntil set; needs price history signal |
| Return policy badge | ✗ | hasMerchantReturnPolicy not declared |
| Shipping cost badge | ✗ | shippingDetails not declared |

---

## Optional enrichments

1. **`gtin13` or `gtin12`** — currently only `sku` and `mpn` declared.
   For Merchant Listing, global identifiers improve match confidence.
2. **`brand.@id`** to a canonical Brand entity, especially if ACME
   appears on multiple product pages (cross-page brand consistency).
3. **`hasMerchantReturnPolicy`** — unlocks return policy badge.
4. **`shippingDetails`** — unlocks shipping cost badge.
5. **`category`** — Google product taxonomy or schema.org category.
6. **`color`, `size`, `material`, `weight`** — variant attributes for
   richer matching.
7. **`audience.audienceType`** — target demographic (LLM signal).
8. **Multiple `review` entries** — currently one; more = stronger.

### Notably already present (don't change)

- Three image aspect ratios (1:1, 4:3, 16:9) — maximum SERP flexibility
- Both `sku` and `mpn` declared — Merchant Listing identifier coverage
- `aggregateRating.reviewCount` matches visible review count
- `offers.itemCondition` set to `UsedCondition` — accurate framing
- Brand modeled as entity, not string — supports future cross-linking

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

In a real audit, the site index would check Brand `@id` consistency
across all product pages (e.g., every ACME product should reference the
same Brand `@id`).

---

## Questionnaire results

No questions asked — this is Google's canonical example, all entities
inferable from the JSON itself.

---

## Paste-able block

No changes needed. Existing block:

```json
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "Executive Anvil",
  "image": [
    "https://example.com/photos/1x1/photo.jpg",
    "https://example.com/photos/4x3/photo.jpg",
    "https://example.com/photos/16x9/photo.jpg"
  ],
  "description": "Sleeker than ACME's Classic Anvil, the Executive Anvil is perfect for the business traveler looking for something to drop from a height.",
  "sku": "0446310786",
  "mpn": "925872",
  "brand": { "@type": "Brand", "name": "ACME" },
  "review": {
    "@type": "Review",
    "reviewRating": { "@type": "Rating", "ratingValue": 4, "bestRating": 5 },
    "author": { "@type": "Person", "name": "Fred Benson" }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 4.4,
    "reviewCount": 89
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/anvil",
    "priceCurrency": "USD",
    "price": 119.99,
    "priceValidUntil": "2024-11-20",
    "itemCondition": "https://schema.org/UsedCondition",
    "availability": "https://schema.org/InStock"
  }
}
```

---

## Report metadata

```
Source: Google's reference Product Snippet example
Synthetic page URL: example.com/anvil
Eligibility checked: Product Snippet, Merchant Listing
```
