# STRATA

One Markdown file that turns free LLMs into 60fps, single-file kinetic websites.

<!-- DROP 10s DEMO VIDEO HERE -->

---

## Live Demos

Every site below is a single self-contained `index.html` with zero build step, zero npm dependencies, and zero external images — generated directly from [Strata.md](./Strata.md) and its matching 4-line brief in [`prompts/`](./prompts/).

| Demo | World | Accent | Live Preview | Brief |
| :--- | :--- | :--- | :--- | :--- |
| **SHIKHAR** | Himalayan architectural retreat | `#7DD3FC` / `#F5B971` | [vardanvirha.github.io/strata/demos/shikhar/](https://vardanvirha.github.io/strata/demos/shikhar/) | [shikhar.txt](./prompts/shikhar.txt) |
| **AETHER** | Private aerospace & propulsion lab | `#FF5A1F` / `#E8ECF2` | [vardanvirha.github.io/strata/demos/aether/](https://vardanvirha.github.io/strata/demos/aether/) | [aether.txt](./prompts/aether.txt) |
| **KRONOS** | Nocturnal haute-horlogerie atelier | `#D4AF6A` / `#F4EFE6` | [vardanvirha.github.io/strata/demos/kronos/](https://vardanvirha.github.io/strata/demos/kronos/) | [kronos.txt](./prompts/kronos.txt) |

Browse all three from the [Demo Showcase Hub](https://vardanvirha.github.io/strata/demos/).

---

## How to Use

1. **Copy [`Strata.md`](./Strata.md)** — open the file and copy its full contents.
2. **Paste into ChatGPT, Gemini, or DeepSeek** — free tiers work out of the box. The built-in trigger gate pauses and asks for your brief before writing a line of code.
3. **Send your 4-line brand brief** — pick one from [`prompts/`](./prompts/) or write your own:
   ```text
   1. Brand & Offer: SHIKHAR — "Silence carved at 12,000 feet."
   2. Visual World: Himalayan architectural retreat, midnight indigo sky, silver-blue moon, jagged peaks + cantilevered timber pavilion.
   3. Metrics & Chapters: 12,400 FT Altitude | 08 Private Suites | 360° Ridge View. Chapters: The Timber Ascent, Cedar Thermal Pools, The Stargazing Deck, Alpine Tea Vault.
   4. Palette: Glacial ice cyan #7DD3FC + hearth amber #F5B971 on #070B12.
   ```
   Save the returned code as `index.html` and open it in any browser.

---

## Architecture Highlights

- **Zero-build CDN stack** — Tailwind CDN, GSAP 3.12.5 + ScrollTrigger, Lenis 1.3.32, HTML5 `<canvas>`, inline SVG silhouettes, and vanilla CSS/JS inside one runnable HTML file. No React, no bundler, no paid plugins, no broken image URLs.
- **5-layer depth sandwich** — Radial sky and halo (`z-10`), midground architectural silhouette (`z-20`), auto-fitted plunging wordmark (`z-30`), solid foreground ridge (`z-40`), ambient particle canvas (`z-45`), and hero copy (`z-50`). Flex-row separation guarantees zero copy/wordmark overlap from compact phones to ultrawide displays.
- **Opaque sticky card deck** — Stacked editorial chapters with 100% solid backgrounds and `::after` dimming (`--dim`) so incoming cards cleanly cover previous cards with zero bleed-through and no `filter: brightness()` or `rotateX` jitter.
- **60fps mobile-first engine** — Zero `ctx.shadowBlur`, zero animated `letter-spacing`, zero scroll-animated background gradients, `backdrop-filter: blur(12px)` restricted to the fixed navbar, `overflow-x: clip`, Lenis on desktop with native touch scroll on mobile, and magnetic pointer buttons (`gsap.quickTo`) on fine-pointer devices.
- **Anti-cartoon restraint** — Inline `<svg>` silhouettes are reserved strictly for the Hero Depth Sandwich and Afterlight Finale skyline; content cards rely on typography, tabular metrics, and crisp CSS composition.

---

## Repository Structure

```text
strata/
├── Strata.md          # Core LLM skill specification & 60fps engine
├── prompts/           # Copy-paste 4-line brand briefs
│   ├── shikhar.txt
│   ├── aether.txt
│   └── kronos.txt
├── demos/             # Runnable single-file sites + showcase hub
│   ├── index.html
│   ├── shikhar/index.html
│   ├── aether/index.html
│   └── kronos/index.html
├── LICENSE            # MIT License
└── README.md
```

---

## License

Released under the [MIT License](./LICENSE) — Copyright 2026 Vardan Virha.

---

*Built by [Vardan Virha](https://github.com/Vardanvirha). An expanded **Strata Pro Skill Pack** (multi-page architectures, interactive shader/scroll modules, and industry preset libraries) and bespoke studio builds are coming soon — open an issue or reach out via GitHub for custom work.*
