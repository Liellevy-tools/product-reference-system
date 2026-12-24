# Product Reference System

**Free AI Tool Drop #1 by @liellevy150**

How to make every AI-generated product image and video look exactly like the real product, on the first pass. Built from the system we run on our own DTC creative pipeline, cleaned up so any brand can use it.

## The idea in one line

One ground truth per product, fed to each model the way that model reads it best, then checked at 200% zoom before anything ships.

## What's inside

| File | What it is |
|---|---|
| [`Product-Reference-System-Guide.pdf`](./Product-Reference-System-Guide.pdf) | The full guide: the ground-truth rules, the per-SKU kit, the 5-minute onboarding flow, how to lock geometry before AI, the model-by-model reference input table, and the 6-point QA rubric. |
| [`templates/kit.md`](./templates/kit.md) | A blank per-SKU product spec card. One per product. |
| [`templates/5-min-sku-onboarding-checklist.md`](./templates/5-min-sku-onboarding-checklist.md) | The checklist for adding a new product to your AI creative pipeline in about 5 minutes. |
| [`templates/6-point-visual-qa-rubric.md`](./templates/6-point-visual-qa-rubric.md) | The pass/fail checklist every output goes through at 200% zoom, with a QA record table. |

## Quick start

1. **Read the guide** (about 10 minutes).
2. **Pick one product** and run the 5-minute onboarding checklist.
3. **Fill in `kit.md`** from the real photos, not from memory.
4. **Generate with the product locked:** start from a pre-scaled cutout placed in the scene, then ask the model to relight only. Use the model table in the guide to pick the reference inputs.
5. **Run the 6-point QA** at 200% zoom. Anything that fails is not a pick.
6. **Lock the kit** once the calibration shot gets a thumbs-up, and reuse it for every future ad.

## Folder layout for your own kits

```
product-kits/<sku>/
  kit.md
  sources.md
  manifest.md
  white-1.jpg
  hand.jpg
  cutout.png
  use.mp4
  angles/
  sheets/
  calibration/
```

## Ground rules

- Real photos, real studio cutouts or approved CAD are the ground truth. Prior AI renders never are.
- A product is never drawn from words alone.
- Brand logos are overlaid from the real logo file, never drawn by AI.
- Models and their behaviour change fast. Treat the model table as our current findings, and re-test on your own products.

Shared as-is for operators building AI creative pipelines. Questions and results welcome: @liellevy150
