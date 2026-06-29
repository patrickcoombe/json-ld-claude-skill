<!--
  SHAPE REFERENCE ONLY. Synthetic audit based on Google's reference Recipe
  example at developers.google.com/search/docs/appearance/structured-data/
  recipe. URLs and entities are fictional. Read for format only, never
  reuse data when auditing real sites. See SKILL.md.
-->

# JSON-LD Audit — https://example.com/non-alcoholic-pina-colada (synthetic)

**Status:** ✓ EXEMPLARY · Google's reference example
**Page type:** Recipe
**Generated:** 2026-06-29
**Scope:** single-page synthetic audit (no site context)
**Validator:** schema.org/validator — PASS (inspected)

---

## TL;DR

Comprehensive Recipe markup with every Google-recommended property
present except `recipeIngredient` quantities-as-structured. Instructions
modeled as `HowToStep` array (qualifies for Guided Recipes), embedded
video with interaction statistics, aggregateRating, nutrition info, and
multiple image aspect ratios. This is the gold standard for Recipe
schema.

---

## Page audit

### Graph nodes (1 top-level + 6 nested)

| Type | Status |
|---|---|
| Recipe | ✓ all required + nearly all recommended |
| Person (author) | ✓ name |
| NutritionInformation | ✓ calories |
| AggregateRating | ✓ ratingValue, ratingCount |
| HowToStep[] × 3 | ✓ name, text, url, image per step |
| VideoObject | ✓ name, description, thumbnailUrl, contentUrl, embedUrl, uploadDate, duration, interactionStatistic, expires |
| InteractionCounter | ✓ interactionType, userInteractionCount |
| WatchAction | ✓ |

### Cross-linking

Self-contained Recipe with nested entities. No `@id` references — fine
for a leaf recipe page. Would benefit from `author.@id` to canonical
Person if Mary Stone publishes multiple recipes site-wide.

### Validation

- **schema.org:** PASS
- **JSON syntax:** valid
- **Google Recipe required (name + image):** ✓
- **Google Guided Recipes required:** ✓ — recipeIngredient + recipeInstructions
  as HowToStep array + totalTime all present

### Rich Results eligibility

| Result type | Status | Notes |
|---|---|---|
| Recipe rich snippet | ✓ | All required + recommended props |
| Recipe carousel | ✓ | aggregateRating present |
| Guided Recipes (Assistant) | ✓ | HowToStep array + recipeIngredient + totalTime |
| Video carousel inclusion | ✓ | VideoObject with full props |
| Cooking time SERP enhancement | ✓ | prepTime + cookTime + totalTime |

---

## Optional enrichments

1. **`recipeIngredient` quantities as structured** — currently plain
   strings ("400ml of pineapple juice"). Some downstream tools prefer
   `recipeIngredient` items with quantity/unit/ingredient broken out.
2. **`suitableForDiet`** — could declare `https://schema.org/VeganDiet`
   (no animal products in this drink).
3. **More `nutrition` fields** — only `calories` is set. Adding
   `carbohydrateContent`, `sugarContent`, `sodiumContent` improves
   LLM dietary-query matching.
4. **`author.sameAs` or `@id`** — if Mary Stone is a real persona on the
   site with multiple recipes, link to canonical Person entity.
5. **`recipeCategory` granularity** — "Drink" is set; could add
   "Cocktail" / "Mocktail" for finer matching.
6. **`HowToStep.image.@type` = ImageObject** with width/height for
   richer step illustrations.
7. **`yield` or `recipeYield` as `QuantitativeValue`** — currently
   string "4 servings"; structured form ("value":4, "unitText":"serving")
   is parseable by more consumers.

### Notably already present (don't change)

- HowToStep array with per-step `url` deep links — strong Guided
  Recipes signal
- Video `interactionStatistic.userInteractionCount` — view-count
  credibility
- Three image aspect ratios on Recipe AND on VideoObject thumbnails
- `keywords` set
- `cookTime`/`prepTime`/`totalTime` as ISO 8601 durations
- `expires` on the VideoObject — content lifecycle managed

---

## Site-wide notes

n/a — synthetic single-page audit, no site index.

In a real audit, recipe sites typically benefit from cross-recipe
patterns: shared `author` Person, shared `Cuisine` / `recipeCategory`
entities, sitewide `Organization` publisher.

---

## Questionnaire results

No questions asked — Google's canonical example, all entities inferable.

---

## Paste-able block

No changes needed. Existing block (truncated `recipeInstructions` and
`video` for brevity; full example at Google's docs):

```json
{
  "@context": "https://schema.org/",
  "@type": "Recipe",
  "name": "Non-Alcoholic Piña Colada",
  "image": ["https://example.com/photos/1x1/photo.jpg", "https://example.com/photos/4x3/photo.jpg", "https://example.com/photos/16x9/photo.jpg"],
  "author": { "@type": "Person", "name": "Mary Stone" },
  "datePublished": "2024-03-10",
  "description": "This non-alcoholic pina colada is everyone's favorite!",
  "recipeCuisine": "American",
  "prepTime": "PT1M",
  "cookTime": "PT2M",
  "totalTime": "PT3M",
  "keywords": "non-alcoholic",
  "recipeYield": "4 servings",
  "recipeCategory": "Drink",
  "nutrition": { "@type": "NutritionInformation", "calories": "120 calories" },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": 5, "ratingCount": 18 },
  "recipeIngredient": ["400ml of pineapple juice", "100ml cream of coconut", "ice"],
  "recipeInstructions": [
    { "@type": "HowToStep", "name": "Blend", "text": "Blend 400ml of pineapple juice and 100ml cream of coconut until smooth.", "url": "https://example.com/non-alcoholic-pina-colada#step1", "image": "https://example.com/photos/non-alcoholic-pina-colada/step1.jpg" }
  ],
  "video": {
    "@type": "VideoObject",
    "name": "How to Make a Non-Alcoholic Piña Colada",
    "thumbnailUrl": ["https://example.com/photos/1x1/photo.jpg"],
    "contentUrl": "https://www.example.com/video123.mp4",
    "uploadDate": "2024-02-05T08:00:00+08:00",
    "duration": "PT1M33S"
  }
}
```

---

## Report metadata

```
Source: Google's reference Recipe example
Synthetic page URL: example.com/non-alcoholic-pina-colada
Eligibility checked: Recipe snippet, Guided Recipes, carousel, video inclusion
```
