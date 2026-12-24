# 6-Point Visual QA Rubric (200% Zoom)

**When:** every AI output that shows a product, before anyone sees it as a pick.
**How:** put the output next to the kit master (`cutout.png` / `white-1.jpg`). Inspect a **200% detail crop** of the product, lay an **outline overlay** of the master on top of the output (plus CAD registration when CAD is the truth), then view the whole image at **phone size (about 400 px wide)**.
**Video:** pull a frame every second and check the first, middle and last frames for drift.

| # | Check | Pass | Fail |
|---|---|---|---|
| 1 | **Silhouette and holes** | Exact outline, corners and proportions match the master. Single-layer structure stays single. Interior cutouts are open. The whole product is in frame. | Any edge reshaped, rounded or stretched. A doubled or stacked layer. A hole filled in. Any part cut off by the frame. |
| 2 | **Scale** | Product-to-anchor ratio (hand, phone, mug, plate) re-measured after generation matches the target ratio from `kit.md`. Multi-SKU ratios match real sizes. | Product too big or too small against the anchor. Different SKUs drawn the same size. |
| 3 | **Placement** | Sits where the `kit.md` placement rules say, in the right orientation. Nothing covers it: no captions, badges, arrows or split-screen dividers. | Wrong spot, flipped or rotated. Anything overlapping the product. |
| 4 | **Artwork, micro-text and hardware** | Logos, stamps, rivets, screws, contacts, cords and buttons match reality, in the right count and position. Unbranded parts stay blank. Text is legible and spelled exactly as approved. | Invented marks on unbranded parts. Missing or extra hardware. Doubled cords. Garbled or misspelled text. An AI-drawn logo. |
| 5 | **Finish and contact** | True material sheen, matching the finish IS / IS NOT in `kit.md`. Contact shadow matches real thickness. No pasted-on halo. | Gloss where it is matte, or chalky where it is satin. Heavy floating drop shadow. A light halo around the cutout. |
| 6 | **Overall realism** | Lighting, colour temperature, grain and depth of field match across the frame. Every object sits in a named hand or on a named surface. Nothing physically impossible. No prices in ad images. | Product looks pasted in. Floating objects. Impossible reflections or shadows. Wrong spelling. A price shown in an ad image. |

## Result

- [ ] **PASS:** all 6 checks pass at 200% zoom and at phone size. Eligible to be shown as a pick.
- [ ] **FAIL:** any single check fails. A failed output is never presented as a pick. Report the flaw plainly.

## Fixing a local defect (close-crop repair)

When a full-image edit can't fix a local defect (a stacked ring, a doubled cord, a stray mark), crop tightly around it, repair the crop, align it back onto the full image and feather-blend the edges. Then run the 6 checks again.

## Second opinion

Where a workflow uses an independent automated visual QA, and the automated check and the measured overlay disagree, a human decides. Don't loop regenerations.

## QA record (copy one per output)

| Output ID | SKU | Model | 1 Silhouette | 2 Scale | 3 Placement | 4 Artwork | 5 Finish | 6 Realism | Result | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
