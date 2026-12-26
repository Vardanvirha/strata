# STRATA

One Markdown file that turns free LLMs (ChatGPT Free, DeepSeek, Gemini) into 60fps, single-file kinetic websites.

No React. No npm. No build steps. No broken image URLs. Just paste `Strata.md` into any free AI chat, send a 4-line brand brief, and get a complete, runnable `index.html`.



https://github.com/user-attachments/assets/8962e3df-26d7-4608-b3d0-ce7740209e0f



---

## Live Demos

Every site below is a single self-contained `index.html` with zero build step, zero npm dependencies, and zero external images — generated directly from [`Strata.md`](./Strata.md) and its matching 4-line brief in [`prompts/`](./prompts/).

| Demo | World | Accent | Live Preview | Brief |
| :--- | :--- | :--- | :--- | :--- |
| **SHIKHAR** | Himalayan architectural retreat | `#7DD3FC` / `#F5B971` | [vardanvirha.github.io/strata/demos/shikhar/](https://vardanvirha.github.io/strata/demos/shikhar/) | [shikhar.txt](./prompts/shikhar.txt) |
| **AETHER** | Private aerospace & propulsion lab | `#FF5A1F` / `#E8ECF2` | [vardanvirha.github.io/strata/demos/aether/](https://vardanvirha.github.io/strata/demos/aether/) | [aether.txt](./prompts/aether.txt) |
| **KRONOS** | Nocturnal haute-horlogerie atelier | `#D4AF6A` / `#F4EFE6` | [vardanvirha.github.io/strata/demos/kronos/](https://vardanvirha.github.io/strata/demos/kronos/) | [kronos.txt](./prompts/kronos.txt) |

Browse all three from the [Demo Showcase Hub](https://vardanvirha.github.io/strata/demos/).

### Free-LLM One-Shot Proof (`KOYLA` on DeepSeek Free)

> Generated in a single shot on free DeepSeek right after pasting `Strata.md` — zero manual CSS or JS fixes.

<img width="1920" height="1080" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/be0d09ae-cfc1-43af-9f5f-dadeffd63534" />
<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/9537caf7-b971-463d-aada-d335cc90e924" />
<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/b863f869-9f42-40fa-8711-fb6ee139838d" />


---

## Why Normal AI Prompts Fail (And How Strata Fixes It)

When you ask a free LLM to "build a luxury landing page," it usually outputs generic purple gradients, overlapping hero text on mobile, laggy `<canvas>` blur loops, or transparent sticky cards that bleed into each other.

`Strata.md` acts as a **strict architectural & motion lock** inside the LLM's context window. Instead of letting the model guess layouts or invent broken scroll math, it provides a pre-tested CSS layout contract and a 60fps GSAP + Lenis engine — so the model only focuses on your brand's theme, palette, inline architectural silhouettes, and copy.

---

## How to Use

### 1. Load the Skill
1. Open [`Strata.md`](./Strata.md) and click **Copy raw file** (or download it).
2. Start a **new chat** in **DeepSeek**, **ChatGPT (Free)**, or **Gemini**.
3. Paste the full contents of `Strata.md` (or upload the file) and send it **without adding anything else**.
4. The built-in trigger gate will pause and ask for your 4-line brief before writing a single line of code.

### 2. Send Your 4-Line Brand Brief
Pick a ready-made brief from [`prompts/`](./prompts/) or fill in this template:

```text
Build the complete single-file index.html using Strata.md:

1. Brand & Offer: [1-WORD NAME] — "[Short, punchy 1-line offer.]"
2. Visual World: [Sky/mood, moon/eclipse glow, midground architectural silhouette, foreground ridge/terrace.]
3. Metrics & Chapters: [Stat 1] | [Stat 2] | [Stat 3]. Chapters: [01 Title], [02 Title], [03 Title], [04 Title].
4. Palette: [Primary accent hex] + [Secondary accent hex] on [Dark background hex].
```

**Example Brief (Used to generate `KOYLA` on Free DeepSeek):**

```text
Build the complete single-file index.html using Strata.md:

1. Brand & Offer: KOYLA — "Ancient Indian fire, plated for the midnight table." (Nocturnal wood-fire tasting room and modern Indian hearth kitchen.)
2. Visual World: Deep smoked-charcoal night sky, warm molten-ember moon halo, Rajasthani-meets-brutalist arched haveli pavilion silhouette with glowing amber courtyard windows, dark sandstone parapet ridge in foreground, slow rising charcoal embers on canvas.
3. Metrics & Chapters: 14-Hour Slow Pit | 22 Intimate Covers | 07 Tasting Courses. Chapters: The Live Hearth, Smoked Small Plates, Clay-Pot Signatures, Midnight Chai & Digestifs.
4. Palette: Molten saffron-ember #E86A33 + warm brass #D9A86C on #070606.
```

### 3. Run Locally
Save the returned HTML code as `index.html` and double-click to open it in any browser.

**Tips for Best Results on Free LLMs:**
- **Keep the brand name short (4–8 letters):** One-word titles like `KOYLA`, `SHIKHAR`, or `AETHER` scale cleanly across both mobile and ultrawide screens.
- **Stick to 3–4 chapters:** Free models can hit output-length cutoffs if you ask for 6+ sections, which may truncate the closing `<script>` tag.
- **If a sticky card looks slightly transparent:** Reply with one line: *"Remove any semi-transparent Tailwind `bg-*/` classes from `.stack-card` and keep 100% solid opaque backgrounds."*

---

## Architecture Highlights

- **Zero-build CDN stack** — Tailwind CDN, GSAP 3.12.5 + ScrollTrigger, Lenis 1.3.32, HTML5 `<canvas>`, inline SVG silhouettes, and vanilla CSS/JS inside one runnable HTML file. No React, no bundler, no paid plugins, no broken image URLs.
- **5-layer depth sandwich** — Radial sky and halo (`z-10`), midground architectural silhouette (`z-20`), auto-fitted plunging wordmark (`z-30`), solid foreground ridge (`z-40`), ambient particle canvas (`z-45`), and hero copy (`z-50`). Flex-flow separation guarantees zero copy/wordmark overlap from compact phones to ultrawide displays.
- **Opaque sticky card deck** — Stacked editorial chapters with 100% solid backgrounds and `::after` dimming (`--dim`) so incoming cards cleanly cover previous cards with zero bleed-through and no `filter: brightness()` or `rotateX` jitter.
- **60fps mobile-first engine** — Zero `ctx.shadowBlur`, zero animated `letter-spacing`, zero scroll-animated background gradients, `backdrop-filter: blur(12px)` restricted to the fixed navbar, `overflow-x: clip`, Lenis on desktop with native touch scroll on mobile, and magnetic pointer buttons (`gsap.quickTo`) on fine-pointer devices.
- **Anti-cartoon restraint** — Inline `<svg>` silhouettes are reserved strictly for the Hero Depth Sandwich and Afterlight Finale skyline; content cards rely on typography, tabular metrics, and crisp CSS composition.

---

## Repository Structure

```text
strata/
├── Strata.md              # Core LLM skill specification & 60fps engine
├── prompts/               # Copy-paste 4-line brand briefs
│   ├── shikhar.txt
│   ├── aether.txt
│   └── kronos.txt
├── demos/                 # Runnable single-file sites + showcase hub
│   ├── index.html
│   ├── shikhar/index.html
│   ├── aether/index.html
│   └── kronos/index.html
├── LICENSE                # MIT License
└── README.md
```

---

## License

Released under the [MIT License](./LICENSE) — Copyright 2026 Vardan Virha.

---

*Built by [Vardan Virha](https://github.com/Vardanvirha). An expanded **Strata Pro Skill Pack** (multi-page architectures, interactive shader/scroll modules, and industry preset libraries) and bespoke studio builds are coming soon — open an issue or reach out via GitHub for custom work.*
