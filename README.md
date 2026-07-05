# The Art of Performance

A personal practice project: a cinematic, multi-page interactive experience
celebrating sixteen performance and luxury car marques (BMW M, Ferrari,
Lamborghini, Porsche, Mercedes-AMG, Audi Sport, McLaren, Bugatti,
Koenigsegg, Pagani, Aston Martin, Rolls-Royce, Bentley, Nissan, Toyota GR,
and Dodge SRT). Not affiliated with or endorsed by any manufacturer named
here — a front-end design study only.

## Getting started

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## Architecture

This is a real multi-page app (React Router), not a single long scroll:

- **`/`** — the homepage: hero, a clickable grid of all 16 marques, a
  cross-brand technology section, a top-speed comparison, a mixed-photography
  gallery, a history timeline, a future-of-hypercars scene, and a closing CTA.
- **`/vehicle/:id`** — a dedicated cinematic chapter per model: hero,
  exterior gallery (front/side/rear/wheel), interior gallery
  (cockpit/seats/detail), engine, performance stats, technology, full specs,
  a driving-experience closing scene, and a link into the next vehicle.

Route changes animate with a blur/fade cross-dissolve (`PageTransition.jsx`)
via Framer Motion's `AnimatePresence`, and GSAP's `ScrollTrigger` is
refreshed on every navigation so pinned/scrubbed animations stay accurate.

```
src/
  components/   Shared chrome: Loader, Navbar (route-aware), ScrollProgress,
                CustomCursor, MagneticButton, RevealText, ParallaxImage,
                PageTransition, VehicleNav, Footer
  pages/        Home.jsx, VehiclePage.jsx
  sections/     Homepage-only sections (Hero, FeaturedBrands, Technology,
                PerformanceMetrics, Gallery, History, Future, CTA)
  sections/vehicle/  Per-vehicle chapter sections, all data-driven and
                reused across all 16 pages (VehicleHero, ExteriorGallery,
                InteriorGallery, EngineSection, PerformanceSection,
                TechnologySection, SpecsSection, DrivingExperience)
  data/         brands.js (all 16 vehicles' copy + specs), scenes.js
                (generic mood photography)
public/brands/  Local image slots — see the README inside
```

## On image accuracy (read this before publishing anywhere)

You asked, correctly, for zero tolerance on showing the wrong car for a
brand. Free stock photography of specific named supercars (a verified
"Ferrari 296 GTB, front 3/4" vs. some other Ferrari) essentially doesn't
exist at reliable volume, and real manufacturer press photography is
copyrighted — I can't legally embed it, and I have no way to visually verify
a hotlinked photo's exact model before shipping it to you.

So the site is built to be **accurate by construction** instead of by luck:

1. Every vehicle page currently displays generic, brand-agnostic mood
   photography (night roads, tracks, rain, light trails, texture shots) —
   real, safely-licensed Unsplash images that never claim to depict a
   specific make or model.
2. Each vehicle has a local asset folder at `public/brands/<slug>/`
   (see the README inside that folder for the exact filenames and exact
   model to source per marque). The moment you drop in a verified,
   correctly-licensed photo at the right filename, `ParallaxImage`'s
   built-in `onError` fallback means it replaces the mood photo
   automatically — no code changes required.
3. Nothing in the copy overclaims what's shown: captions describe angles
   and themes, not "this exact photo is the 296 GTB."

This is the trade-off that lets the site look complete today while
guaranteeing it can never show you the wrong car for a brand.

## Design tokens

- **Color** — Obsidian `#08080A`, Carbon `#121214`, Steel `#232327`,
  Porcelain `#F5F5F1`, plus a neutral gold "signal" accent `#C9A15A` for
  shared chrome. Each vehicle page also gets its own accent color (set via
  the `--accent` CSS variable) for its underline, eyebrow, and stat labels.
- **Type** — Big Shoulders Display (headlines), Inter (body), IBM Plex Mono
  (labels/data).
- **Motion** — `cubic-bezier(0.16, 1, 0.3, 1)` ("cinematic") throughout;
  nothing snaps, everything settles.

## Notes on the specs

Performance figures (power, torque, 0–60, top speed, weight) are
representative flagship-model numbers from general public knowledge —
close to published specs but not pulled from a live spec sheet. Verify
exact figures before treating this as a factual reference for anything
beyond a demo site.
