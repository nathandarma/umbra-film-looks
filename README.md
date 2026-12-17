# Umbra film looks

The colour lookup tables behind the film looks in Umbra Camera, part of the iPhone app
[Umbra: Shoot Planner](https://apps.apple.com/app/id6832137019).

## Source and credit

These tables are adapted from the **RawTherapee Film Simulation Collection** (2014) by
**Pat David, Pavlov Dmitry and Michael Ezra**, from <http://rawtherapee.com/shared/HaldCLUT.zip>,
licensed under the [Creative Commons Attribution-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-sa/4.0/).

## Changes made

- Chose 40 of the collection's tables.
- Resampled each from the collection's HaldCLUT (level 12, 144³, or level 16, 256³) to level 8
  (64³), a 512 × 512 PNG, with trilinear interpolation. Pixels are in row-major order with red
  changing fastest, then green, then blue.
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
| `look-cool-portrait.png` | Cool portrait | Fuji 160C 2 |
| `look-warm-portrait.png` | Warm portrait | Fuji 800Z 2 |
| `look-everyday.png` | Everyday | Fuji Superia 400 2 |
| `look-instant.png` | Instant | Fuji FP-100c 3 |
| `look-fine-mono.png` | Fine mono | Fuji Neopan Acros 100 |
| `look-golden-negative.png` | Golden negative | Kodak Portra 400 2 |
| `look-saturated-negative.png` | Saturated negative | Kodak Ektar 100 |
| `look-classic-slide.png` | Classic slide | Kodak Kodachrome 64 |
| `look-cool-slide.png` | Cool slide | Kodak Ektachrome 100 VS |
| `look-holiday.png` | Holiday | Agfa Vista 200 |
| `look-night-negative.png` | Night negative | Kodak Portra 800 2 |
| `look-cross-process.png` | Cross process | Lomography X-Pro Slide 200 |
| `look-faded-instant.png` | Faded instant | Polaroid 669 3 |
| `look-street-mono.png` | Street mono | Ilford HP5 Plus 400 |
| `look-classic-mono.png` | Classic mono | Kodak TRI-X 400 2 |
| `look-smooth-mono.png` | Smooth mono | Ilford Pan F Plus 50 |
| `look-night-mono.png` | Night mono | Ilford Delta 3200 2 |
| `look-retro-mono.png` | Retro mono | Rollei Retro 80s |
| `look-fine-portrait.png` | Fine portrait | Kodak Portra 160 2 |
| `look-vivid-portrait.png` | Vivid portrait | Kodak Portra 400 VC 2 |
| `look-punchy-negative.png` | Punchy negative | Kodak Portra 800 HC |
| `look-daylight.png` | Daylight | Fuji Superia 200 |
| `look-party.png` | Party | Fuji Superia X-Tra 800 |
| `look-heritage-slide.png` | Heritage slide | Kodak Kodachrome 25 |
| `look-bright-slide.png` | Bright slide | Kodak Elite Chrome 200 |
| `look-crisp-slide.png` | Crisp slide | Fuji Provia 400X |
| `look-dusty-slide.png` | Dusty slide | Polaroid Polachrome |
| `look-cool-instant.png` | Cool instant | Fuji FP-100c Cool 3 |
| `look-warm-instant.png` | Warm instant | Polaroid 690 Warm 3 |
| `look-redscale.png` | Redscale | Lomography Redscale 100 |
| `look-clean-mono.png` | Clean mono | Ilford Delta 100 |
| `look-vintage-mono.png` | Vintage mono | Agfa APX 100 |
| `look-low-light-mono.png` | Low light mono | Fuji Neopan 1600 2 |
| `look-infrared-mono.png` | Infrared mono | Kodak HIE (HS Infra) |
| `look-instant-mono.png` | Instant mono | Polaroid 667 |

`film-looks.json` lists the looks in the order the app shows them.

## Licence

These adapted tables are shared under the same licence, CC BY-SA 4.0. See `LICENSE`.
