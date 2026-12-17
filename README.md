# Umbra film looks

The colour lookup tables behind the film looks in Umbra Camera, part of the iPhone app
[Umbra: Shoot Planner](https://apps.apple.com/app/id6832137019).

## Source and credit

These tables are adapted from the **RawTherapee Film Simulation Collection** (2014) by
**Pat David, Pavlov Dmitry and Michael Ezra**, from <http://rawtherapee.com/shared/HaldCLUT.zip>,
licensed under the [Creative Commons Attribution-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-sa/4.0/).

## Changes made

- Chose 16 of the collection's tables.
- Resampled each from a level-12 HaldCLUT (144³) to level 8 (64³), a 512 × 512 PNG, with trilinear
  interpolation. Pixels are in row-major order with red changing fastest, then green, then blue.
- Renamed each with Umbra's own name. The film names are the collection's, kept for credit; the
  looks are approximations and are not made or endorsed by the film makers.

## The tables

| File | Umbra name | Collection table |
|---|---|---|
| `look-vivid-slide.png` | Vivid slide | Fuji Velvia 50 |
| `look-true-slide.png` | True slide | Fuji Provia 100F |
| `look-soft-slide.png` | Soft slide | Fuji Astia 100F |
| `look-real-colour.png` | Real colour | Fuji Superia Reala 100 |
| `look-pastel-portrait.png` | Pastel portrait | Fuji 400H 2 |
| `look-warm-portrait.png` | Warm portrait | Fuji 800Z 2 |
| `look-everyday.png` | Everyday | Fuji Superia 400 2 |
| `look-instant.png` | Instant | Fuji FP-100c 3 |
| `look-fine-mono.png` | Fine mono | Fuji Neopan Acros 100 |
| `look-golden-negative.png` | Golden negative | Kodak Portra 400 2 |
| `look-saturated-negative.png` | Saturated negative | Kodak Ektar 100 |
| `look-classic-slide.png` | Classic slide | Kodak Kodachrome 64 |
| `look-faded-instant.png` | Faded instant | Polaroid 669 3 |
| `look-classic-mono.png` | Classic mono | Kodak TRI-X 400 2 |
| `look-smooth-mono.png` | Smooth mono | Ilford Pan F Plus 50 |
| `look-retro-mono.png` | Retro mono | Rollei Retro 80s |

`film-looks.json` lists the looks in the order the app shows them.

## Licence

These adapted tables are shared under the same licence, CC BY-SA 4.0. See `LICENSE`.
