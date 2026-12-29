# Windward Oʻahu Flora — Forest Realism Test

![Windward Oʻahu Flora — Realism Test](https://raw.githubusercontent.com/sabertoothlyon/portfolio/master/images/windward-oahu-flora-test.jpg)

**▶ Live site:** https://sabertoothlyon.github.io/windward-oahu-flora-test/

A test duplicate of [windward-oahu-flora](https://github.com/sabertoothlyon/windward-oahu-flora)
(the original is untouched), applying the forest-realism method from
[@flex_anim's reel](https://www.instagram.com/reel/Dhfr61Oh_av/): flat low-poly
forest to misty, photoreal-leaning forest, same camera, just code (Three.js).

Same 22 species, same spots, same hover-to-inspect and zone controls.
Use the step buttons at the bottom to add one layer at a time:

- **Flat** — the original low-poly scene
- **1 Real shapes** — trees grown branch by branch (recursive branching),
  arched fronds with leaflets, leaf-card canopies instead of cones and blobs
- **2 Materials** — cracked bark, moss climbing the trunks, leaves that let
  light through (subsurface approximation), textured ground
- **3 Sky light** — whole-sky hemisphere light, softer shadows, contact
  shading at the bases, gradient sky
- **4 Mist** — exponential fog plus layered trade-wind mist sheets
- **Final\*** — inferred finishers (steps 5–7 were behind the reel's DM
  funnel): stronger wind sway, drifting pollen, ACES filmic grade + vignette

**Shuffle seed** re-grows every specimen from a new seed — branch
structure, tint and asymmetry for plants and animals, same species and
spots (Flat stays untouched). The seed shows in the HUD and URL
(`?seed=42` is shareable; seed 1 is the original look, and tapping the
seed label returns to it). From the Materials step up, biome tint zones
shift the palette by elevation: cool blue-green ridge, deep saturated
gulch, warm valley, sun-warmed lowland, sandy coast around the cove.

Single self-contained `index.html` (~99 KB), Three.js from CDN.
Detailed scene: ~51k triangles (flat original: ~13k). Hover uses
invisible box proxies so inspection stays cheap.
