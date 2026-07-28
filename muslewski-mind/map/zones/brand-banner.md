---
type: zone
summary: "Profile hero banner — AVIF/WebP delivery pair (aurora dawn art) plus originals under assets/ for the GitHub README picture block."
tags: [assets, banner, brand, media]
status: active
created: 2026-07-21
updated: 2026-07-28
verifiedAt: 6677a0fd
owns:
  routes: []
  testids: []
  globs:
    - "assets/**"
  tools: []
depends: []
invariants: []
skills: []
related: []
sources: []
---

## What this is

Brand art for the profile header: `banner.avif` / `banner.webp` delivery pair. Current art is an aurora-enhanced dawn ridgeline (Imagine atmosphere + original typography composite). Masters: `originals/banner-aurora.png` (shipped look) and `originals/banner.svg` (pre-aurora flat SVG). Matches the AVIF-first picture pattern used on other muslewski marketing repos.

## Anchors

Whole `assets/**` tree — optimized outputs + originals. Exploratory variants may live under `assets/variants/` and are not required for README delivery.

## Invariants

- README `<picture>` points at `assets/banner-aurora.avif` then `assets/banner-aurora.webp` (renamed for CDN/browser cache-bust when art changes).
- Delivery dimensions stay 1600×448.

## Lineage

Seeded 2026-07-21 from `assets/` tree. 2026-07-28: swapped flat dawn for aurora variant (V1 Imagine experiment); type restored from prior banner.
