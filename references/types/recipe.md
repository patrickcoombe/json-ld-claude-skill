# Rubric — Recipe

## When to classify as this

Content signals:
- URL contains `/recipe/`, `/recipes/`, `/food/`
- Page has an ingredients list (bulleted with quantities)
- Page has numbered or stepped cooking instructions
- Page shows yield ("serves 4"), prep/cook times, or nutrition info
- Food photo as primary image
- Title is a dish name

If multiple recipes appear on one page (collection), use `ItemList` containing
Recipe entities, or pick the primary recipe.

---

## Required schema.org properties

- `name` — name of the dish
- `image` — at least one image URL; Google strongly prefers an array
  with multiple aspect ratios (1:1, 4:3, 16:9)

---

## Required for Google Rich Results (Recipe)

Same as schema.org required, plus eligibility for specific enhanced result types:

- **Guided Recipes** (Google Home/Assistant) require `recipeIngredient`,
  `recipeInstructions` (as `HowToStep` array), `totalTime`
- **Recipe carousels** require `aggregateRating` (often)
- **Cooking time SERP enhancement** requires `cookTime` + `prepTime` +
  `totalTime`

---

## Recommended (Google)

- `aggregateRating` (with `ratingValue` and `ratingCount`)
- `author` (Person)
- `cookTime`, `prepTime`, `totalTime` — ISO 8601 duration (`PT1H30M`)
- `datePublished`
- `description`
- `keywords`
- `nutrition.calories` (NutritionInformation)
- `recipeCategory` — "Drink", "Appetizer", "Main Course", etc.
- `recipeCuisine` — "American", "Italian", "Thai", etc.
- `recipeIngredient` — array of strings, one per ingredient
- `recipeInstructions` — array of `HowToStep` or `HowToSection`
- `recipeYield` — "4 servings"
- `video` (VideoObject) — strong signal, often unlocks video carousel

---

## LLM/KG signal extras

- **`HowToStep.image` + `HowToStep.url`** — per-step illustrations with
  deep links. AI assistants prefer step-level granularity.
- **`HowToStep.name`** — short step labels ("Blend", "Pour"). Helps voice
  read-out.
- **`video` with `interactionStatistic`** — view counts add credibility.
- **`nutrition` beyond calories** — `fatContent`, `carbohydrateContent`,
  `proteinContent`, `sodiumContent`. LLM dietary-query signals.
- **`suitableForDiet`** — `LowCalorieDiet`, `VeganDiet`, `GlutenFreeDiet`,
  `KosherDiet`, `HalalDiet`. Strong filter signal.
- **`recipeIngredient` as plain strings with quantities** — assistants
  parse these directly.
- **`author.sameAs`** — when the author is a chef/personality, link to
  canonical identity entities.

---

## Common gaps

- Recipe with `recipeInstructions` as a single string instead of
  `HowToStep` array (loses Guided Recipes eligibility)
- No `aggregateRating` even when ratings are visible on the page
- Missing `recipeYield` (most recipes show this in body)
- `cookTime`/`prepTime` in human form ("30 min") instead of ISO 8601
  (`PT30M`)
- No `nutrition` despite visible nutrition info on the page
- No video despite an embedded video player
- Single image URL when multiple aspect ratios would qualify the page
  for more SERP placements

---

## Common mistakes

- `recipeInstructions` as an HTML blob with embedded `<ol><li>` — must
  be structured array
- `prepTime` and `cookTime` not summing to `totalTime`
- `recipeYield` as a number alone (`4`) instead of with units
  ("4 servings")
- Including ads or unrelated content in `description`
- `image` URLs that 404 or are behind authentication
- Multiple Recipe blocks on a single page (use ItemList for collections,
  not multiple top-level Recipes)

---

## Accuracy traps

- Don't claim `aggregateRating` if no real ratings exist on the page
- Don't mark up a "what is X" article as Recipe — only actual recipes
- Don't include ingredients or steps in JSON-LD that aren't visible on
  the page

---

## Cross-link recommendations

```
Recipe
  ├─ author ─────────────► Person (@id to canonical)
  ├─ video ──────────────► VideoObject
  ├─ image ──────────────► ImageObject (or array of URL strings)
  ├─ recipeInstructions ─► HowToStep[]
  ├─ nutrition ──────────► NutritionInformation
  └─ aggregateRating ────► AggregateRating
```

Recipe rarely has rich cross-page graph linking — it's a leaf entity.
Author Person should reference the site-wide canonical Person `@id`.

---

## Rich Results eligibility summary

| Result type | Eligible | Requires |
|---|---|---|
| Recipe rich snippet | ✓ | name + image + most recommended props |
| Guided Recipes (Assistant) | ✓ | recipeIngredient + recipeInstructions as HowToStep + totalTime |
| Recipe carousel | ✓ | aggregateRating + standard required |
| Video carousel inclusion | ✓ if video present | VideoObject with thumbnailUrl + uploadDate |

**Recipe is one of the highest-payoff archetypes for rich results.**
Strong incentive to fill in recommended props.

---

## Worked example

See [`examples/recipe-report.md`](../../examples/recipe-report.md) —
synthetic audit based on Google's canonical Recipe example
(non-alcoholic piña colada).
