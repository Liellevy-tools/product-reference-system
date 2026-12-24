---
brand: <brand>
sku: <sku-slug>
name: <Product name>
set: false                 # true for a holder or bundle with several pieces
status: draft              # draft | calibrated | locked
version: 1
owner: <brand / product owner>
approved_by: <name, date>  # ground-truth changes need owner sign-off
current_finish_confirmed: false
supersedes: []
---

# <Product name> - Product Spec Card (kit.md)

> One spec card per SKU. Fill it from the real photos, never from memory or from a product description.
> Paste the "What it really looks like" block verbatim into every prompt that shows this product.

## Real size
<!-- Overall L × W × H, diameter and thickness in mm and cm.
     Add an everyday comparison the model understands, e.g. "about as wide as a thumb tip". -->
- Length:
- Width:
- Height / thickness:
- Everyday comparison:

## What it really looks like (PROMPT-COPY BLOCK, paste verbatim into every prompt)
<!-- 2-3 plain sentences written while looking at the photos: shape, colours, materials, hardware, engravings, logo stamp. -->


## Finish: IS / IS NOT
<!-- Name the real surface, then the looks the model tends to drift toward. -->
- IS: <e.g. smooth semi-matte satin charcoal>
- IS NOT: <e.g. wet gloss, epoxy dome, chalky flat matte>

## Colours (named, not guessed)
<!-- e.g. "matte black body, bright silver edge bevel" -->


## Must-keep details
<!-- Logos, micro-text, rivet or screw count, holes, cords, buttons, contacts, and any surface that must stay blank or unbranded. -->
-

## Placement rules (products that attach to or sit on something)
<!-- Where it sits, orientation, size ratio vs the host object, gaps, never-do list.
     If unresolved, write "OPEN: see sign-offs" and do not guess. -->


## How it is really used or kept
<!-- e.g. "Lies flat on a table or is held by the handle. Never stood on its end." -->


## For a set: pieces, left to right
<!-- List every piece in order, and the surface or holder they sit on. -->


## Files
<!-- List each file with its store location and a checksum. Note oddities, e.g. "use.mp4: hands wear black gloves" (reference leaks). -->

| File | What it is | Provenance (real photo / render / AI-derived) | Location | SHA-256 |
|---|---|---|---|---|
| white-1.jpg | Product alone on plain white, straight-on, whole product in frame | | | |
| white-2.jpg | Second angle or other side (optional) | | | |
| hand.jpg | In or next to a hand, for real size | | | |
| cutout.png | Master transparent PNG, native aspect, tight-cropped, interior holes knocked out | | | |
| use.mp4 | 3-6 s of real use, bare hands, plain clothes | | | |
| angles/ | Extra real angles, on-surface / worn / mounted placement shots | | | |
| sheets/ | Derived inputs made from real photos only: 2x2 multi-angle sheet, 6-view turnaround | | | |
| calibration/ | Approved calibration shot + QA record | | | |
| cad/ | Unreleased SKUs: CAD files, studio renders, approved master studio reference | | | |

## Open questions / sign-offs
<!-- Anything the sources disagree on (finish, colour, version, placement). Ask the owner. Never pick silently. -->
-
