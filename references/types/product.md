# Rubric — Product

## When to classify as this

Content signals:
- URL contains `/products/`, `/p/`, `/shop/`, `/item/`
- Page has a clear product name as `<h1>`
- Price displayed (or "from $X")
- "Add to cart" or "Buy" CTA
- Product image gallery
- Reviews, ratings stars, or "X reviews" link
- SKU / model number / part number visible

Distinguish:
- **Product Snippet** (review/rating in search) — standard `Product`
- **Merchant Listing** (price/availability in search, Shopping tab) —
  `Product` with `offers` containing required commerce props
- **Software application** — `SoftwareApplication` (different rubric)

---

## Required schema.org properties

- `name`
- At minimum ONE of: `review`, `aggregateRating`, OR `offers`

Without at least one of those three, the Product entity provides
no rich-result-eligible content.

---

## Required for Google Rich Results

### Product Snippet (review/rating)
- `name`
- `review` OR `aggregateRating`
- `image` (strongly recommended; required in practice for visibility)

### Merchant Listing (Shopping)
- `name`
- `image`
- `offers` with:
  - `offers.availability` (schema.org/InStock, OutOfStock, etc.)
  - `offers.price`
  - `offers.priceCurrency`
- `offers.priceValidUntil` (highly recommended)
- `offers.itemCondition` (NewCondition, UsedCondition, RefurbishedCondition)

For Merchant Listings, additional product identifier strongly preferred:
`gtin`, `gtin13`, `mpn`, or `sku`.

---

## Recommended (Google)

- `aggregateRating` — `ratingValue`, `reviewCount`
- `brand` — `Brand` with `name`
- `description`
- `gtin` / `gtin8` / `gtin12` / `gtin13` / `gtin14` — global trade item
  number (UPC, EAN, ISBN-13, etc.)
- `image` — array of multiple aspect ratios
- `mpn` — manufacturer part number
- `offers` — `Offer` or `AggregateOffer` (price ranges)
- `review` — individual `Review` entries
- `sku` — stock keeping unit

---

## LLM/KG signal extras

- **`brand.@id` to canonical Brand entity** — links the product to a
  KG-resolvable brand
- **`category`** — schema.org product category or Google product taxonomy
- **`color`, `size`, `material`** — variant attributes
- **`audience` with `audienceType`** — target demographic
- **`isRelatedTo`, `isSimilarTo`** — product relationships
- **`hasMerchantReturnPolicy`** — `MerchantReturnPolicy` with return
  window / methods (also a Google requirement for some Shopping features)
- **`shippingDetails`** — `OfferShippingDetails` for shipping costs/times
- **`ProductGroup`** — when the page represents a product family with
  variants

---

## Common gaps

- Product without `image` (effectively no rich result eligibility)
- Single image when multiple aspect ratios would qualify the page for
  more SERP placements
- Missing `gtin`/`mpn`/`sku` (required for Merchant Listings; recommended
  always)
- `aggregateRating` missing when ratings are visible on the page
- No `brand` even when the product is branded
- `offers.priceValidUntil` missing → Google may show "expired" warnings
- No `itemCondition` on used/refurbished products

---

## Common mistakes

- Marking up category pages as `Product` instead of `CollectionPage`
  with `ItemList` of Products
- `aggregateRating.reviewCount` = 0 (don't include if no reviews)
- `offers.price` as string with currency symbol (`"$119.99"`) instead of
  number + separate `priceCurrency`
- `offers.availability` as text ("In Stock") instead of schema.org URL
- `offers.priceValidUntil` in the past (treated as stale)
- Inline `Review.author` as anonymous when the review has an author
- Multiple Product entities for a single product (use `ProductGroup`
  with variants instead)
- Fabricated reviews or ratings (Google explicit penalty)

---

## Accuracy traps

- Don't mark up reviews not actually present on the page
- `aggregateRating.ratingValue` and `reviewCount` must match the visible
  numbers on the page
- `offers.availability` must reflect current inventory
- `offers.price` must match the visible price (no promotional misleading)
- Don't claim `NewCondition` on used items
- Reviews must be honest — Google can detect and penalize fabricated
  review markup

---

## Cross-link recommendations

```
Product
  ├─ brand ──────────► Brand (@id to canonical brand entity)
  ├─ offers ─────────► Offer (or AggregateOffer)
  │     ├─ seller ───► Organization
  │     └─ availability ─► schema.org enum URL
  ├─ aggregateRating ► AggregateRating
  ├─ review ─────────► Review[]
  │     └─ author ───► Person
  ├─ hasMerchantReturnPolicy ─► MerchantReturnPolicy
  ├─ shippingDetails ─► OfferShippingDetails
  └─ image ──────────► ImageObject[] or URL[]
```

For a product family: `ProductGroup` parent with `hasVariant` → Product[]
where each variant has its own `sku`, `color`, `size`, etc.

---

## Rich Results eligibility summary

| Result type | Eligible | Requires |
|---|---|---|
| Product Snippet (stars in SERP) | ✓ | name + aggregateRating OR review + image |
| Merchant Listing (Shopping) | ✓ | name + image + offers (availability + price + priceCurrency) + gtin/mpn/sku |
| Price drop badge | ✓ | offers.priceValidUntil + price history |
| Return policy badge | ✓ | hasMerchantReturnPolicy structured properly |
| Shipping cost badge | ✓ | shippingDetails structured properly |

**Product is one of the highest-payoff archetypes for rich results.**
Strong incentive to populate Merchant Listing required props if the page
is genuinely commerce.

---

## Worked example

See [`examples/product-report.md`](../../examples/product-report.md) —
synthetic audit based on Google's canonical Product example (ACME
Executive Anvil).
