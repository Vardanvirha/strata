# Strata.md — KAGE-Grade Depth-Sandwich & Kinetic Website Skill (60fps Mobile + Desktop)
**Target:** Free/Go LLMs (ChatGPT / DeepSeek / Gemini). **Output:** ONE complete, runnable `index.html`.
**Stack Lock:** Tailwind CDN + GSAP 3.12.5 + ScrollTrigger + Lenis 1.3.32 + HTML5 `<canvas>` + inline SVG + vanilla CSS/JS ONLY. **Zero** React, npm, paid GSAP plugins, or broken external image URLs.

## 0. Trigger Gate (STOP BEFORE CODING)
If the user pastes ONLY this skill with no project details, reply ONLY:
> "Skill v5 Final loaded. Give me: (1) Short 1-word Brand/Title + 1-line offer, (2) Visual theme/world, (3) 3 metrics + 4–5 chapters/items, (4) Accent color. *(Or say 'skip'.)*"

## 1. Strict 60fps Performance & Responsive Locks (Mobile + Laptop)
- **Zero-Lag Rules:** NEVER use `ctx.shadowBlur` in `<canvas>` (kills mobile FPS). NEVER animate `letter-spacing` or full-screen `background` gradients on scroll (animate ONLY `transform` and `opacity`). Keep `backdrop-filter: blur(12px)` ONLY on the thin fixed navbar. Always use `overflow-x: clip` on `html, body` (never `overflow: hidden` on sticky ancestors).
- **Mobile + Desktop Fit:** Fixed navbar (`h-16`, `z-60`, `rgba(8,9,12,0.82)` + `blur(12px)`) shows ONLY Brand on left + 1 compact CTA on right on mobile (`hidden md:flex` for middle links). Hide vertical rotated side labels on mobile (`hidden md:block`). Use `px-5 md:px-10` on all sections.
- **Typography & Anti-Cartoon Rule:** Pair 1 Display Sans (`Syne`, `Cinzel`, or `Oswald`) + 1 Italic Serif (`Instrument Serif`) + 1 crisp Sans (`Plus Jakarta Sans`). Inline `<svg>` silhouettes are ONLY for the Hero Depth Sandwich and Finale skyline. **NEVER** draw cartoon objects (bowls, steam, food, faces) inside content cards.

## 2. Signature Magnetic Sticky Arrow Button (`.mag-btn`)
Use this exact button structure for ALL primary CTAs (solid `--accent` fill, high-contrast dark text, gliding right arrow, and pointer magnetic pull + counter-moving label):
```html
<a href="#reserve" class="mag-btn inline-flex items-center gap-3 px-7 py-3.5 rounded-full bg-[var(--accent)] text-[#090A0D] font-semibold text-sm tracking-wide whitespace-nowrap">
  <span class="mag-label inline-flex items-center gap-2.5">
    <span>Book your table</span>
    <svg class="mag-arrow w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
  </span>
</a>
```
```css
.mag-btn { position: relative; transition: transform 220ms cubic-bezier(0.22,1,0.36,1), filter 200ms ease; }
.mag-btn:active { transform: scale(0.96); }
.mag-arrow { transition: transform 300ms cubic-bezier(0.22,1,0.36,1); }
@media (hover: hover) and (pointer: fine) {
  .mag-btn:hover .mag-arrow { transform: translateX(5px); }
}
```

## 3. Exact 4-Section Flow + Zero-Overlap Flex Hero + Opaque Sticky Deck
1. **Hero Depth-Sandwich (`#hero`):** MUST use the exact 3-layer flex skeleton below so `.hero-copy` and `#brand-wordmark` sit in separate flex rows and can **NEVER** overlap on any mobile or laptop screen:
```html
<section id="hero" class="hero-stage">
  <div data-layer="sky" class="hero-abs z-10 pointer-events-none"><!-- Radial night sky + glowing moon/eclipse halo --></div>
  <svg data-layer="mid" class="hero-abs z-20 pointer-events-none" preserveAspectRatio="xMidYMax slice"><!-- Midground architecture silhouette + warm lit windows --></svg>
  <div class="hero-copy">
    <!-- Eyebrow, compact Bold Sans + Italic Serif headline clamp(2rem,3.6vw,3.3rem), 2-line subcopy, 1 .mag-btn CTA -->
  </div>
  <div class="wordmark-stage">
    <div id="brand-wordmark" class="brand-wordmark" data-layer="wordmark">BRAND</div>
  </div>
  <svg data-layer="fg" class="hero-fg" viewBox="0 0 1440 240" preserveAspectRatio="none"><!-- Foreground ridge/terrace silhouette filled solidly with var(--bg) to bottom edge --></svg>
</section>
```
   - Place `<canvas id="fx-canvas" class="fixed inset-0 z-[45] pointer-events-none"></canvas>` once in `<body>` so embers float above `.hero-fg` (`z-40`) and beneath `.hero-copy` (`z-50`).
2. **Threshold Split + Metrics Bar:** Asymmetric 2-column intro (`grid-cols-1 md:grid-cols-12`) + `.mag-btn` CTA, followed by a crisp 3-column tabular metrics strip (`border-y border-white/10`).
3. **Opaque Sticky Card Deck (`.stack-wrap`, 3–4 `.stack-card` items):** Wrap cards in `.stack-wrap` (`flex flex-col gap-8 md:gap-12 pb-16`). Each `.stack-card` MUST have a **100% solid opaque background** (never transparent/glass) so incoming cards cleanly cover previous ones with zero text bleed-through. Dim ONLY via `::after` (`--dim`)—NEVER use `filter: brightness()` or `rotateX` on sticky cards.
4. **Afterlight Finale:** Full-bleed night facade silhouette with softly pulsing warm windows, bold headline + `.mag-btn` CTA, desktop-only vertical rotated title (`hidden md:block`), and clean footer bar.

```css
html, body { overflow-x: clip; }
.hero-stage { position: relative; min-height: 100svh; display: flex; flex-direction: column; justify-content: space-between; gap: 2rem; overflow: hidden; padding-inline: 1.25rem; }
@media (min-width: 768px) { .hero-stage { padding-inline: 2.5rem; } }
.hero-abs { position: absolute; inset: 0; width: 100%; height: 100%; }
.hero-copy { position: relative; z-index: 50; padding-top: 84px; max-width: 520px; }
@media (min-width: 768px) { .hero-copy { padding-top: 94px; } }
.wordmark-stage { position: relative; z-index: 30; width: 100%; display: flex; justify-content: center; pointer-events: none; padding-bottom: clamp(82px, 14svh, 148px); }
.brand-wordmark {
  width: fit-content; max-width: 92vw; text-align: center; user-select: none; white-space: nowrap;
  font-weight: 800; line-height: 0.9; color: #F4EFE6;
  font-size: clamp(2.4rem, 10.5vw, 10.5rem);
  letter-spacing: clamp(0.08em, 0.9vw, 0.14em);
  padding-left: clamp(0.08em, 0.9vw, 0.14em);
  transform-origin: center center; will-change: transform, opacity;
}
.brand-char { display: inline-block; will-change: transform, opacity; }
.hero-fg { position: absolute; left: 0; right: 0; bottom: -36px; z-index: 40; width: 100%; height: clamp(124px, 20svh, 200px); pointer-events: none; will-change: transform; }
.stack-card {
  position: sticky; top: var(--stack-top, 80px); min-height: 70svh;
  background-color: var(--card-bg, #0B111C); /* MUST stay 100% solid opaque */
  border: 1px solid rgba(255, 255, 255, 0.1); border-radius: 24px;
  overflow: hidden; transform-origin: center top; will-change: transform;
}
.stack-card::after { content: ''; position: absolute; inset: 0; background: var(--bg, #05080F); opacity: var(--dim, 0); pointer-events: none; z-index: 20; }
```

## 4. Exact CDN `<head>` + Lightweight 60fps Engine (Wrap ALL JS in `DOMContentLoaded`)
```html
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lenis@1.3.32/dist/lenis.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js" defer></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js" defer></script>
<script src="https://cdn.jsdelivr.net/npm/lenis@1.3.32/dist/lenis.min.js" defer></script>
```
```js
document.addEventListener('DOMContentLoaded', () => {
  gsap.registerPlugin(ScrollTrigger);
  const prefersReduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const isMobile = innerWidth < 768;

  // 1. Lightweight 60fps Canvas Embers (NO shadowBlur — zero mobile lag)
  const cv = document.getElementById('fx-canvas');
  let scrollBoost = 0;
  if (cv && !prefersReduce) {
    const ctx = cv.getContext('2d'); let w, h;
    const resize = () => { w = cv.width = innerWidth; h = cv.height = innerHeight; };
    resize(); addEventListener('resize', resize, { passive: true });
    const pts = Array.from({ length: isMobile ? 22 : 46 }, () => ({
      x: Math.random() * w, y: Math.random() * h, r: Math.random() * 1.9 + 0.7,
      vx: (Math.random() - 0.35) * 0.35, vy: -(Math.random() * 0.5 + 0.18),
      a: Math.random() * 0.6 + 0.2, c: Math.random() > 0.35 ? '225,75,86' : '238,175,92'
    }));
    (function draw() {
      ctx.clearRect(0, 0, w, h); scrollBoost *= 0.9;
      for (const p of pts) {
        p.x += p.vx; p.y += p.vy - scrollBoost * 0.08;
        if (p.y < -8) { p.y = h + 8; p.x = Math.random() * w; }
        if (p.x > w + 8) p.x = -8; if (p.x < -8) p.x = w + 8;
        ctx.fillStyle = `rgba(${p.c},${p.a})`;
        ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, 6.283); ctx.fill();
      }
      requestAnimationFrame(draw);
    })();
  }
  if (prefersReduce) return;

  // 2. Smooth Lenis (desktop) + Native Touch Scroll (mobile for zero input lag)
  if (!isMobile) {
    const lenis = new Lenis({ lerp: 0.09, smoothWheel: true, autoRaf: false });
    lenis.on('scroll', (e) => { ScrollTrigger.update(); scrollBoost = gsap.utils.clamp(-14, 14, e.velocity); });
    gsap.ticker.add((t) => lenis.raf(t * 1000)); gsap.ticker.lagSmoothing(0);
  }

  // 3. Auto-Fit Wordmark Rise (Load on .brand-char) + Deep Plunge (Scroll on parent)
  const wm = document.querySelector('#brand-wordmark, [data-layer="wordmark"]');
  const fitWordmark = () => {
    if (!wm) return;
    wm.style.fontSize = '';
    const maxW = innerWidth * 0.9;
    if (wm.scrollWidth > maxW) {
      const cur = parseFloat(getComputedStyle(wm).fontSize);
      wm.style.fontSize = `${cur * (maxW / wm.scrollWidth)}px`;
    }
  };
  if (wm) {
    const text = wm.textContent.trim(); wm.textContent = '';
    [...text].forEach((ch) => {
      const s = document.createElement('span');
      s.className = 'brand-char'; s.textContent = ch === ' ' ? '\u00A0' : ch; wm.appendChild(s);
    });
    fitWordmark();
    addEventListener('resize', fitWordmark, { passive: true });
    document.fonts?.ready.then(() => { fitWordmark(); ScrollTrigger.refresh(); });
    gsap.fromTo(wm.querySelectorAll('.brand-char'),
      { yPercent: 65, opacity: 0 },
      { yPercent: 0, opacity: 0.96, duration: 1.05, stagger: 0.055, ease: 'expo.out', delay: 0.12 }
    );
  }
  const hero = document.querySelector('#hero');
  if (hero) {
    const mm = gsap.matchMedia();
    mm.add({ isDesktop: '(min-width: 768px)', isMob: '(max-width: 767px)' }, (ctx) => {
      const { isDesktop } = ctx.conditions;
      gsap.timeline({ scrollTrigger: { trigger: hero, start: 'top top', end: 'bottom top', scrub: true, invalidateOnRefresh: true } })
        .to('[data-layer="sky"]', { yPercent: -8, ease: 'none' }, 0)
        .to('[data-layer="mid"]', { yPercent: isDesktop ? -16 : -10, ease: 'none' }, 0)
        .to('[data-layer="wordmark"]', { yPercent: isDesktop ? 125 : 95, scale: 1.06, opacity: 0.12, ease: 'none' }, 0)
        .to('[data-layer="fg"]', { yPercent: isDesktop ? -22 : -18, ease: 'none' }, 0);
    });
  }

  // 4. Bulletproof Opaque Sticky Deck (zero bleed-through, smooth late dim)
  const cards = gsap.utils.toArray('.stack-card');
  cards.forEach((card, i) => {
    card.style.zIndex = i + 1;
    card.style.setProperty('--stack-top', `${80 + i * 14}px`);
    const next = cards[i + 1]; if (!next) return;
    gsap.to(card, {
      scale: 0.94, '--dim': 0.55, ease: 'none',
      scrollTrigger: { trigger: next, start: 'top 72%', end: 'top 90px', scrub: true, invalidateOnRefresh: true }
    });
  });

  // 5. Magnetic Sticky Arrow Buttons (gsap.quickTo + counter-moving label)
  if (matchMedia('(hover: hover) and (pointer: fine)').matches) {
    document.querySelectorAll('.mag-btn').forEach((btn) => {
      const lbl = btn.querySelector('.mag-label');
      const bx = gsap.quickTo(btn, 'x', { duration: 0.35, ease: 'power3.out' }), by = gsap.quickTo(btn, 'y', { duration: 0.35, ease: 'power3.out' });
      const lx = lbl && gsap.quickTo(lbl, 'x', { duration: 0.35, ease: 'power3.out' }), ly = lbl && gsap.quickTo(lbl, 'y', { duration: 0.35, ease: 'power3.out' });
      btn.addEventListener('pointermove', (e) => {
        const r = btn.getBoundingClientRect(), dx = e.clientX - (r.left + r.width / 2), dy = e.clientY - (r.top + r.height / 2);
        if (Math.hypot(dx, dy) < Math.max(r.width, r.height) * 0.8) { bx(dx * 0.32); by(dy * 0.32); lx?.(dx * -0.16); ly?.(dy * -0.16); }
      });
      btn.addEventListener('pointerleave', () => { bx(0); by(0); lx?.(0); ly?.(0); });
    });
  }

  // 6. Crisp Scroll Reveals
  gsap.utils.toArray('[data-reveal]').forEach((el) => {
    gsap.fromTo(el, { y: 26, opacity: 0 }, { y: 0, opacity: 1, duration: 0.75, ease: 'power3.out', scrollTrigger: { trigger: el, start: 'top 88%', once: true } });
  });
  document.fonts?.ready.then(() => ScrollTrigger.refresh());
});
```