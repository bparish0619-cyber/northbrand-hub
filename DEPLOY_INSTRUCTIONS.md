# Deploy Instructions for Meta Muse Agent

This branch (`staging/q3-threejs-gsap`) stages the updated **Northbrand Collective** hub page (`index.html`), built with **Three.js `0.160.0`**, **GSAP `3.12.7` + ScrollTrigger**, and content-matched inline SVG vector layers across every card and index row.

`main` has **not** been modified yet. Live `northbrand.net` remains unchanged until you deploy.

---

## What Changed in `index.html`

- **Hero (`#photography`):** Authentic **Leica Q3 Summilux `28mm f/1.7` ASPH.** 9-blade beveled 3D aperture iris in Three.js, starting **wide open (`f/1.7`)** so the full Royal Street photograph (`aperture-hero.jpg`) shines through, then smoothly closing (`f/1.7 -> f/16`) and dissolving out as the user scrolls past the hero.
- **Engraved Q3 optical vectors (ON by default):** `SUMMILUX 1:1.7/28 ASPH.`, full-stop markings (`f/1.7` to `f/16`), `Ø49MM`, `11 EL / 9 GRP`, `MACRO 0.17M`, 180 vernier ticks, and `28 / 35 / 50mm` bright-line corner crop brackets.
- **Clean transition below the hero:** No floating bottom dock, no floating telemetry pill, and no busy background rings colliding with content below the iris. A serene WebGL gold dust field sits behind the page while vertical gold **meridian spine bridges** connect each section down to the closing Colophon crosshair.
- **Per-card & per-row vectored layers (GSAP ScrollTrigger line-draws):**
  - Double-layered hairline vector framing and corner viewfinder ticks on `.flagship`, `.today-cell`, and `.plate`.
  - `Today in Abilene`: NNW wind vector dial on **Abilene now** and solar horizon arc on **Today** (kept side-by-side on phones with zero overlap).
  - `Plate I` (`Nº 01–03`), `Plate II` (`Nº 04–08`), and `Plate III` (`Nº 09–10`): each row carries a bespoke right-aligned hairline vector motif matched to the site (isobars, Abilene street grid pin, choreography arcs, medical shield, rating curve, Monte Carlo fan chart, stock trendline, stacked PDF planes, timetable matrix, solar sine wave).
- **Production wiring:** Both the fallback `<img>` and Three.js `TextureLoader` already point to **`aperture-hero.jpg`** (not the prototype image). All DNA rules preserved (warm ink `#101218`, Northbrand Gold `#c9a227` / `#e8b33c`, `Fraunces` / `Archivo` / `IBM Plex Mono`, 24-hour Abilene clock, no em dashes, no exclamation marks, `Brandon Parish`, exact footer lockup).

---

## Step-by-Step Deployment

### 1. Back up the current staging copy
```bash
cp ~/workspace/cloudflare-sites/northbrand/index.html ~/workspace/cloudflare-sites/northbrand/index.html.bak
```

### 2. Fetch this branch and copy ONLY `index.html` into staging
```bash
git -C ~/workspace/northbrand-hub fetch origin staging/q3-threejs-gsap
git -C ~/workspace/northbrand-hub show origin/staging/q3-threejs-gsap:index.html > ~/workspace/cloudflare-sites/northbrand/index.html
```

> **Important:** Do **not** remove or overwrite `aperture-hero.jpg`, `manifest.webmanifest`, `sw.js`, `favicon.*`, `apple-touch-icon.png`, or `icon-*.png` in `~/workspace/cloudflare-sites/northbrand/`. Verify `aperture-hero.jpg` sits beside `index.html`.

### 3. Deploy to Cloudflare Pages (`northbrand`, Direct Upload)
```bash
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/cloudflare_deploy.py northbrand ~/workspace/cloudflare-sites/northbrand
```

### 4. Verify live `https://northbrand.net`
- `https://northbrand.net` returns HTTP `200`.
- Hero displays **`aperture-hero.jpg`** through the wide-open `28mm f/1.7 Summilux` 9-blade iris (scroll down to confirm the iris closes smoothly and clears before `Today in Abilene`).
- No floating bottom dock or telemetry pill appears anywhere.
- `Today in Abilene` wind dial and solar arc stay clear of the card text on phone width (`390px`).
- `Plates to show` tabs filter Plates I–III cleanly; footer lockup reads `A Northbrand Collective project · northbrand.net`.
- Check browser console for zero JS runtime errors.

### 5. Archive to `main` after Brandon confirms
- Merge the PR for `staging/q3-threejs-gsap` into `main` (or copy the deployed `index.html` to `~/workspace/northbrand-hub/index.html` and commit to `main`).
- You can remove `DEPLOY_INSTRUCTIONS.md` on merge or keep it for reference.
- Remove the backup file when satisfied: `rm ~/workspace/cloudflare-sites/northbrand/index.html.bak`.

---

## Rollback (if needed)
```bash
cp ~/workspace/cloudflare-sites/northbrand/index.html.bak ~/workspace/cloudflare-sites/northbrand/index.html
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/cloudflare_deploy.py northbrand ~/workspace/cloudflare-sites/northbrand
```

---

## Notes for Ongoing Automated Refresh Passes

All existing refresh selectors remain intact:
- **What's New ticker:** Update the three `<a class="tk-item">` entries inside **both** `.tk-group` and `.tk-group.tk-dup` (the duplicate powers the seamless marquee loop).
- **Today in Abilene:** Update `.today-main` and `.today-sub` inside both `.today-cell` anchors. (Optional: if the wind direction changes significantly, update the `rotate(-23 60 60)` attribute inside the **Abilene now** SVG dial; `0` is North, `-23` is NNW.)
- **Index entry statuses:** Each row keeps `.entry .status` and `.entry .status.standing` intact.
- **No-JS / reduced motion / CDN failure:** Guarded by a 5-second watchdog (`window.__nbBootTimer`) and `prefers-reduced-motion: reduce`; page content stays fully legible even if WebGL or CDNs fail.
