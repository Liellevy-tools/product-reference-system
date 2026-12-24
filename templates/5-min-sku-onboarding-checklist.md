# 5-Minute SKU Onboarding Checklist

Use this once for every new SKU that will appear in AI-generated images or video. After it is locked, every future ad pulls from the same kit without asking the brand again.

## Step 0. Set up the folder (30 seconds)

```
product-kits/<sku>/
  kit.md            # spec card (template in this folder)
  sources.md        # where each file came from: real / render / AI-derived, origin, date
  manifest.md       # every file with its location + checksum (SHA-256)
  white-1.jpg       # product alone on plain white, straight-on, whole product in frame
  white-2.jpg       # second angle or other side (optional)
  hand.jpg          # in or next to a hand, for real size
  cutout.png        # master transparent PNG, interior holes knocked out
  use.mp4           # 3-6 s of real use (optional but helpful for video)
  angles/           # extra real angles and placement shots
  sheets/           # derived 2x2 multi-angle sheet, 6-view turnaround (from real photos only)
  calibration/      # approved calibration shot + QA record
  cad/              # unreleased SKUs only
```

## Step 1. Ask the brand for four things (about 2 minutes)

- [ ] **Master straight-on files** for every side that will appear (front, back, profile): high-res transparent PNGs, studio packshots or packaging artwork. Not compressed storefront thumbnails.
- [ ] **2-3 casual real-life photos in context:** in hand, on a table, worn or mounted, in normal room light (no harsh flash).
- [ ] **Exact dimensions** in mm/cm, or one photo next to a ruler or standard object.
- [ ] **Finish and must-keep details in one line,** or an explicit confirmation that the product is unbranded.

No studio files yet? A sharp phone photo can be cleaned into a starter packshot, but still require one real-life scale photo and a finish note.

## Step 2. Sort what arrives (about 1 minute)

- [ ] Separate **real camera photos, studio cutouts and approved CAD** from **renders** (mark `RENDER`).
- [ ] Mark size-only references `SIZE_ONLY` and bad-placement references `DONT_COPY`.
- [ ] Mark anything an AI made from a product image `AI-DERIVED-REFERENCE`. It stays experimental and out of the ground-truth slots.
- [ ] If sources disagree on finish, colour or version, ask which one is the current real product before mixing them.

## Step 3. Build the kit files (about 1 minute)

- [ ] Save `white-1.jpg` (and `white-2.jpg` if useful).
- [ ] Save `hand.jpg` for real size.
- [ ] Make `cutout.png`: native aspect ratio, tight-cropped, all interior holes knocked out. For thick 3D objects, add a thin extruded side wall in the true colour.
- [ ] Save `use.mp4` if available.
- [ ] Record provenance in `sources.md` and checksums in `manifest.md`.

## Step 4. Write the spec card (about 1 minute)

- [ ] Fill `kit.md` from the photos: real size, prompt-copy block, finish IS / IS NOT, colours, must-keep details, placement, real use.
- [ ] For a set, list the pieces left to right.

## Step 5. Calibrate once

- [ ] Run **one calibration shot** with the model you will use most.
- [ ] Score it on the 6-point visual QA rubric at 200% zoom.
- [ ] Get a thumbs-up from the owner on scale and finish.
- [ ] Set `status: locked` in `kit.md`. Reuse from then on without re-asking.

## Sets and mixes

- [ ] A set's generation gets **only the set's own photos**. Adding its pieces' separate photos causes duplicate items.
- [ ] A mix nobody photographed together: get a real photo of that exact mix, or paste one from real cutouts (each piece cut from its own straight-from-above white photo, placed on the real empty holder, nothing drawn) and get approval before generating.
- [ ] Save an approved pasted mix as a new set folder.

In our own tests, separate photos plus words failed 3 of 3 times on unphotographed mixes, while pasted mixes passed 9 of 10.
