# Hesperel Web Specifications (`hesperel.org` & `hesperel.com`, `v1b`)

## 1. Domain Split

| Domain | Audience & Purpose | Recommended Visual Plan |
| :--- | :--- | :--- |
| **`hesperel.org`** | Open research portal, papers, formal proofs, benchmarks, and public-good artifacts | Plan A (*Hesperel Dusk*) editorial light/dark toggle (`Live Ink` / `Nectar` / `Delight Washi` / `Kenosis Abyss`) |
| **`hesperel.com`** | Engineering lab, production toolchains, cloud templates, and silicon partner pages | Plan B (*Diamond Grid × Kenosis*) high-contrast dark canvas |

## 2. Plan A Tokens (`style-paper-shaders-warp` + `style-baseten-labs`)

```css
:root {
  --hsp-dusk-void: #0a0a0c;
  --hsp-dusk-amethyst: #9470ff;
  --hsp-dusk-persimmon: #ce6300;
  --hsp-dusk-gold: #e8be78;
  /* Five-Silicon Twilight Spectrum */
  --hsp-si-1: #f3fee7;
  --hsp-si-2: #e8be78;
  --hsp-si-3: #ce6300;
  --hsp-si-4: #9470ff;
  --hsp-si-5: #5fd6e6;
}
```

- **Warp shader parameters:** interactive `softness` morph `0.85 ↔ 0.0`.
- **Preset palette switcher:** `Live Ink`, `Nectar`, `Delight Washi`, `Kenosis Abyss`.
- **Logotype interaction:** `150px` proximity pixel-block highlight radius (respect `prefers-reduced-motion: reduce`).

## 3. Plan B Tokens (`style-aicanvas-pointer-fields` `02 Diamond Grid` × `Kenosis`)

```css
:root {
  --hsp-b-void: #050505;
  --hsp-b-amethyst: #a78bfa;
  --hsp-b-cyan: #5fd6e6;
}
```

- **Ambient background:** Zero-WebGL 60fps 2D Canvas `02 Diamond Grid` (`45°` isometric lattice) with `2.5s` idle Lissajous ghost-cursor takeover.
- **Motion safety:** Honor `prefers-reduced-motion: reduce` by rendering a static lattice frame.

## 4. Asset Mapping (`12` SVG + `8` PNG)

| Slot | Recommended File | Target Size |
| :--- | :--- | :--- |
| Browser Favicon | `assets/plan-b/svg/hesperel-diamond-mark-faceted.svg` (`B1`) | `16px` / `32px` SVG |
| GitHub Org Avatar (Primary) | `assets/plan-a/png/hesperel-avatar-horizon-washi-light-1024.png` (Washi Light `#f6f1ea` + `#151310`) | `1024×1024` PNG |
| GitHub Org Avatar (Dark / Alt) | `assets/plan-b/png/hesperel-avatar-kenosis-1024.png` (and `-512.png`), plus `assets/plan-a/png/hesperel-avatar-{5silicon,horizon-dark,washi-light}-1024.png` | `1024×1024` / `512×512` PNG |
| Social / OpenGraph (Dark) | `assets/plan-b/png/hesperel-social-og-diamond-1280x640.png` | `1280×640` PNG |
| Social / OpenGraph (Warp) | `assets/plan-a/png/hesperel-social-og-warp-1280x640.png` | `1280×640` PNG |
| README Wordmark | `assets/plan-b/svg/hesperel-diamond-wordmark-tiles-kenosis.svg` | `420–520px` width |
| README Mono / Print | `assets/plan-a/svg/hesperel-wordmark-modular-mono.svg` or `assets/plan-b/svg/hesperel-diamond-wordmark-tiles-mono.svg` | Scalable SVG |
| Five-Silicon Band Mark | `assets/plan-a/svg/hesperel-mark-5silicon.svg` | Scalable SVG |
