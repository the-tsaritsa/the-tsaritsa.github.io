# Tsaritsa Content Sections — Modifications Plan

**Goal:** Extend the countdown page into a scrollable single page — countdown hero (pixel-identical) → Gameplay (click-to-play YouTube cards) → Kit (talent cards) → Arsenal (weapon + materials) — with a center-right anchor menu and a scroll-driven background crossfade (video ↔ image).

**Architecture:** Keep everything in the existing 3 files (`index.html`, `css/style.css`, `js/main.js`) plus a new `img/tsaritsa/` folder holding text-based SVG placeholder art. No frameworks, no build step, no new dependencies — vanilla HTML/CSS/JS matching the existing IIFE style. The existing state machine (`body.video-ready` / `body.video-off` driving `#bg-video` ↔ `#bg-layer` opacity with a 1.8s transition) is extended with one new state, `body.past-hero`, driven by an IntersectionObserver on `#hero`.

**Tech stack:** Static HTML/CSS/JS, GitHub Pages, vanilla IntersectionObserver, YouTube nocookie iframe embeds (lazy, click-to-load).

## Global Constraints

- Theme tokens only: `--bg-surface`, `--accent`, `--accent-dim`, `--accent-glow`, `--text-primary`, `--text-secondary`, `--text-muted`, `--font-display` (Cinzel), `--font-body` (Plus Jakarta Sans), `--font-mono` (JetBrains Mono), `--radius: 14px`, `--transition-smooth`. No new colors or fonts.
- All copy and video data in the new sections are **intentional placeholders** (user decision: build structure, fill real data later). Each new section carries `data-fill="placeholder"` so real content can be located by grepping that attribute. Placeholder copy conventions: `Stats — TBD`, `×—`, `… appears here once confirmed.`
- Placeholder images live in `img/tsaritsa/` as SVG files. Real art is swapped in later at the **same filenames/paths**.
- Existing behavior must be untouched: countdown, quote rotation, snow canvas, music, background video toggle, fixed bottom timeline, localStorage prefs.
- The first viewport (countdown hero) must remain pixel-identical to the current design.
- No git commits unless explicitly requested.
- No test framework exists for this static site; each task is verified by manual browser QA (steps marked **Verify**). The final task is a full regression pass.

## File Map

| File | Change | Responsibility |
|---|---|---|
| `index.html` | Modify | Hero wrap, fixed nav, 3 new sections, meta/SEO updates |
| `css/style.css` | Modify | Hero sizing, section shell, video cards, talent cards, weapon/materials, nav, crossfade states, responsive rules |
| `js/main.js` | Modify | Scroll crossfade observer, click-to-load video handler, nav active-state observer |
| `img/tsaritsa/poster-video.svg` | Create | 16:9 placeholder poster (all video cards) |
| `img/tsaritsa/icon-skill.svg` | Create | 96×96 placeholder skill icon |
| `img/tsaritsa/icon-burst.svg` | Create | 96×96 placeholder burst icon |
| `img/tsaritsa/icon-passive.svg` | Create | 96×96 placeholder passive icon |
| `img/tsaritsa/icon-weapon.svg` | Create | 270×360 placeholder weapon art |
| `img/tsaritsa/icon-material.svg` | Create | 64×64 placeholder material icon (all material rows) |

---

### Task 1: Placeholder SVG assets

**Files:**
- Create: `img/tsaritsa/poster-video.svg`
- Create: `img/tsaritsa/icon-skill.svg`
- Create: `img/tsaritsa/icon-burst.svg`
- Create: `img/tsaritsa/icon-passive.svg`
- Create: `img/tsaritsa/icon-weapon.svg`
- Create: `img/tsaritsa/icon-material.svg`

**Interfaces:**
- Produces: the six image paths consumed by Tasks 4–6 (`img/tsaritsa/*`).

- [ ] **Step 1: Create `img/tsaritsa/poster-video.svg`** (16:9, reused for all 3 video posters)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360">
  <rect width="640" height="360" fill="#070c15"/>
  <rect x="2" y="2" width="636" height="356" rx="14" fill="none" stroke="rgba(126,200,227,0.28)" stroke-width="2"/>
  <g stroke="#7ec8e3" stroke-width="6" stroke-linecap="round" opacity="0.5">
    <line x1="320" y1="130" x2="320" y2="230"/>
    <line x1="269" y1="155" x2="371" y2="205"/>
    <line x1="371" y1="155" x2="269" y2="205"/>
  </g>
</svg>
```

- [ ] **Step 2: Create `img/tsaritsa/icon-skill.svg`** (96×96, three-cross snowflake glyph)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96">
  <rect width="96" height="96" rx="12" fill="#0a101c"/>
  <rect x="1.5" y="1.5" width="93" height="93" rx="11" fill="none" stroke="rgba(126,200,227,0.35)" stroke-width="3"/>
  <g stroke="#7ec8e3" stroke-width="4" stroke-linecap="round" opacity="0.8">
    <line x1="48" y1="26" x2="48" y2="70"/>
    <line x1="29" y1="36" x2="67" y2="60"/>
    <line x1="67" y1="36" x2="29" y2="60"/>
  </g>
</svg>
```

- [ ] **Step 3: Create `img/tsaritsa/icon-burst.svg`** (96×96, cross + ring)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96">
  <rect width="96" height="96" rx="12" fill="#0a101c"/>
  <rect x="1.5" y="1.5" width="93" height="93" rx="11" fill="none" stroke="rgba(126,200,227,0.35)" stroke-width="3"/>
  <g stroke="#7ec8e3" stroke-width="4" stroke-linecap="round" opacity="0.9">
    <line x1="48" y1="22" x2="48" y2="74"/>
    <line x1="26" y1="35" x2="70" y2="61"/>
    <line x1="70" y1="35" x2="26" y2="61"/>
  </g>
  <circle cx="48" cy="48" r="11" fill="none" stroke="#7ec8e3" stroke-width="3"/>
</svg>
```

- [ ] **Step 4: Create `img/tsaritsa/icon-passive.svg`** (96×96, diamond outline)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96">
  <rect width="96" height="96" rx="12" fill="#0a101c"/>
  <rect x="1.5" y="1.5" width="93" height="93" rx="11" fill="none" stroke="rgba(126,200,227,0.35)" stroke-width="3"/>
  <path d="M48 24 L66 48 L48 72 L30 48 Z" fill="none" stroke="#7ec8e3" stroke-width="4"/>
</svg>
```

- [ ] **Step 5: Create `img/tsaritsa/icon-weapon.svg`** (270×360, 3:4, catalyst silhouette — staff + diamond tip)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 270 360">
  <rect width="270" height="360" rx="14" fill="#070c15"/>
  <rect x="2" y="2" width="266" height="356" rx="13" fill="none" stroke="rgba(126,200,227,0.28)" stroke-width="2"/>
  <g stroke="#7ec8e3" stroke-width="5" stroke-linecap="round" opacity="0.8">
    <line x1="135" y1="120" x2="135" y2="300"/>
    <line x1="117" y1="272" x2="153" y2="272"/>
  </g>
  <path d="M135 60 L162 108 L135 120 L108 108 Z" fill="none" stroke="#7ec8e3" stroke-width="4"/>
</svg>
```

- [ ] **Step 6: Create `img/tsaritsa/icon-material.svg`** (64×64, small diamond — reused for all material rows)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="10" fill="#0a101c"/>
  <rect x="1" y="1" width="62" height="62" rx="9" fill="none" stroke="rgba(126,200,227,0.3)" stroke-width="2"/>
  <path d="M32 16 L46 32 L32 48 L18 32 Z" fill="none" stroke="#7ec8e3" stroke-width="3"/>
</svg>
```

- [ ] **Step 7: Verify**

Open each file directly in a browser (or reference one from a scratch `<img>`). Expected: each renders as a dark tile with a thin ice-blue border and an ice-blue glyph; no console errors; no `src` 404s.

---

### Task 2: Make the page scrollable (hero + section shell)

**Files:**
- Modify: `index.html` — wrap `countdown-section` + `quotes-section` in a hero section
- Modify: `css/style.css` — add `.hero`, `.info-section`, `.section-eyebrow`, `.section-rule`

**Interfaces:**
- Consumes: existing `#countdown-section`, `#quotes-section` markup (unchanged).
- Produces: `#hero` (consumed by Task 3 crossfade and Task 7 nav), `.info-section` / `.section-eyebrow` / `.section-rule` shell (consumed by Tasks 4–6).

**Why the math:** `body` has `padding: 104px 24px 8px` (84px top on ≤768px), so the first viewport's content box is `100svh - 112px` desktop / `100svh - 92px` mobile. Sizing the hero to exactly that keeps the first screen identical to today.

- [ ] **Step 1: Wrap the hero in `index.html`**

The current structure is:

```html
  <main id="main-content">
    <section id="countdown-section" class="countdown-section" aria-label="Countdown to release">
      ...
    </section>

    <section id="quotes-section" class="quotes-section" aria-label="Words of the Tsaritsa">
      <blockquote id="quote-text" class="quote-text">…</blockquote>
      <cite id="quote-attribution" class="quote-attribution">—</cite>
    </section>

    <section id="timeline-section" class="timeline-section" aria-label="Patch timeline">
```

Insert the hero opening tag immediately after `<main id="main-content">`, and the hero closing tag immediately after the `</section>` that closes `quotes-section` (before the blank line + `timeline-section`). Do **not** re-indent the inner markup. Result:

```html
  <main id="main-content">
    <section id="hero" class="hero">
    <section id="countdown-section" class="countdown-section" aria-label="Countdown to release">
      ...
    </section>

    <section id="quotes-section" class="quotes-section" aria-label="Words of the Tsaritsa">
      <blockquote id="quote-text" class="quote-text">…</blockquote>
      <cite id="quote-attribution" class="quote-attribution">—</cite>
    </section>
    </section>

    <section id="timeline-section" class="timeline-section" aria-label="Patch timeline">
```

- [ ] **Step 2: Add section-shell CSS to `css/style.css`** (append at the end of the file, before the `@media (prefers-reduced-motion: reduce)` block is fine, or after it — these rules have no media context):

```css
.hero {
  width: 100%;
  min-height: calc(100svh - 112px);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: clamp(28px, 5vh, 52px);
}

.info-section {
  width: min(880px, 100%);
  display: flex;
  flex-direction: column;
  gap: 26px;
}

.section-eyebrow {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: clamp(0.8rem, 2vw, 1.05rem);
  letter-spacing: 0.4em;
  text-transform: uppercase;
  color: var(--text-secondary);
  text-align: center;
  text-shadow:
    0 1px 3px rgba(0, 0, 0, 0.9),
    0 2px 18px rgba(0, 0, 0, 0.85);
}

.section-rule {
  width: 72px;
  height: 1px;
  margin: 0 auto;
  background: linear-gradient(90deg, transparent, var(--accent), transparent);
}
```

- [ ] **Step 3: Add the hero mobile rule** — inside the existing `@media (max-width: 768px)` block in `css/style.css` (currently starting at line 566), add:

```css
  .hero {
    min-height: calc(100svh - 92px);
  }
```

- [ ] **Step 4: Verify**

Serve the site (e.g. `python -m http.server 8080` in the project root) and open in a browser.
Expected:
- First screen identical to before: countdown vertically centered in the first viewport, quotes below it, timeline fixed at bottom, snow falling, bg video playing, music toggle working.
- Page height ≈ one viewport (nothing below the hero yet).
- No horizontal scrollbar; console clean.
- Countdown digits tick; quotes still rotate every 12s.

---

### Task 3: Scroll crossfade (background video ↔ image)

**Files:**
- Modify: `css/style.css` — two new state rules for `body.past-hero`
- Modify: `js/main.js` — guard existing auto-play handler; add IntersectionObserver

**Interfaces:**
- Consumes: `#hero` (Task 2), existing `body`, `video`, `videoFailed` variables and `body.video-ready` / `body.video-off` classes (js/main.js:90-96).
- Produces: `body.past-hero` class (consumed by Task 3's own CSS; no other task depends on it).

**State matrix** (all transitions reuse the existing 1.8s `--transition-smooth` opacity transitions on `#bg-video` / `#bg-layer`):

| State | `#bg-video` | `#bg-layer` |
|---|---|---|
| At top, video ready | opacity 1 (playing) | 0.06 |
| Past hero, video ready | opacity 0 (paused) | 0.35 |
| `video-off` (user toggle / error), any scroll | 0 | 0.35 |
| Video not ready yet, any scroll | 0 | 0.35 |

- [ ] **Step 1: Add crossfade CSS to `css/style.css`** — insert immediately after the existing `body.video-off #bg-layer` rule (lines 91-94). Order matters: these rules must come after `body.video-ready #bg-video` / `body.video-ready #bg-layer` so they win on equal-or-higher specificity.

```css
body.past-hero #bg-video {
  opacity: 0;
  pointer-events: none;
}

body.past-hero:not(.video-off) #bg-layer {
  opacity: 0.35;
}
```

Specificity check: `body.past-hero #bg-video` (1,1,1) ties `body.video-ready #bg-video` (1,1,1) and wins by source order; `body.past-hero:not(.video-off) #bg-layer` (1,2,1) beats `body.video-ready #bg-layer` (1,1,1). When `video-off` is present the `:not()` rule is excluded and `body.video-off #bg-layer` (0.35) applies — same value.

- [ ] **Step 2: Guard the existing auto-play handler in `js/main.js`** (lines 104-108). Replace:

```js
  video.addEventListener('canplay', function () {
    if (video.paused && !body.classList.contains('video-off')) {
      video.play().catch(function () {});
    }
  });
```

with:

```js
  video.addEventListener('canplay', function () {
    if (video.paused && !body.classList.contains('video-off') && !body.classList.contains('past-hero')) {
      video.play().catch(function () {});
    }
  });
```

- [ ] **Step 3: Add the observer in `js/main.js`** — insert this block after the `videoBtn` click handler (after line 202, before the quote logic):

```js
  const heroEl = $('hero');

  function setPastHero(past) {
    if (body.classList.contains('past-hero') === past) return;
    body.classList.toggle('past-hero', past);
    if (videoFailed || body.classList.contains('video-off')) return;
    if (past) {
      video.pause();
    } else {
      video.play().catch(function () {});
    }
  }

  if (heroEl && 'IntersectionObserver' in window) {
    new IntersectionObserver(function (entries) {
      setPastHero(entries[0].intersectionRatio < 0.25);
    }, { threshold: [0, 0.25, 0.5, 0.75, 1] }).observe(heroEl);
  }
```

Behavior: when less than 25% of the hero is still visible (user has clearly left the countdown), `past-hero` is added → video fades out over 1.8s and is paused; scrolling back to the top removes it → video fades in and resumes. `prefers-reduced-motion` makes the swap instant via the existing global rule (all transition durations forced to 0.01ms).

- [ ] **Step 4: Verify**

Expected:
- At top: video plays, image at 0.06.
- Scroll down past ~75% of the hero: 1.8s crossfade to the image; `video.paused === true` (check in DevTools console).
- Scroll back to top: reverse crossfade; video resumes playing.
- Toggle video off (top-right button) at top, then scroll up/down: image constant at 0.35, no video, toggle state persisted (localStorage `tsaritsa-video-on`).
- Simulate a load error (DevTools → Network → block `media/video.mp4`, reload): `video-off` active; scrolling keeps the image constant.
- No console errors.

---

### Task 4: Gameplay section (click-to-play YouTube cards)

**Files:**
- Modify: `index.html` — new `#gameplay` section after `#hero`
- Modify: `css/style.css` — video card styles
- Modify: `js/main.js` — click-to-load handler

**Interfaces:**
- Consumes: `img/tsaritsa/poster-video.svg` (Task 1), `.info-section` / `.section-eyebrow` / `.section-rule` (Task 2).
- Produces: `#gameplay` (consumed by Task 7 nav), `.video-card[data-video-id]` contract — setting a non-empty `data-video-id` activates the card.

- [ ] **Step 1: Add the section to `index.html`** — insert after the closing `</section>` of `#hero`:

```html
    <section id="gameplay" class="info-section" data-fill="placeholder" aria-label="Tsaritsa gameplay videos">
      <h2 class="section-eyebrow">Gameplay</h2>
      <span class="section-rule" aria-hidden="true"></span>
      <div class="video-grid">
        <button class="video-card" type="button" data-video-id="" data-title="Tsaritsa gameplay — showcase">
          <span class="video-poster">
            <img src="img/tsaritsa/poster-video.svg" alt="" loading="lazy" decoding="async">
            <span class="video-play" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"></path></svg>
            </span>
            <span class="video-soon">Coming soon</span>
          </span>
          <span class="video-frame" hidden></span>
          <span class="video-title">Tsaritsa gameplay — showcase</span>
        </button>
        <button class="video-card" type="button" data-video-id="" data-title="Tsaritsa gameplay — combat demo">
          <span class="video-poster">
            <img src="img/tsaritsa/poster-video.svg" alt="" loading="lazy" decoding="async">
            <span class="video-play" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"></path></svg>
            </span>
            <span class="video-soon">Coming soon</span>
          </span>
          <span class="video-frame" hidden></span>
          <span class="video-title">Tsaritsa gameplay — combat demo</span>
        </button>
        <button class="video-card" type="button" data-video-id="" data-title="Tsaritsa gameplay — full rotation">
          <span class="video-poster">
            <img src="img/tsaritsa/poster-video.svg" alt="" loading="lazy" decoding="async">
            <span class="video-play" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"></path></svg>
            </span>
            <span class="video-soon">Coming soon</span>
          </span>
          <span class="video-frame" hidden></span>
          <span class="video-title">Tsaritsa gameplay — full rotation</span>
        </button>
      </div>
    </section>
```

- [ ] **Step 2: Add video card CSS to `css/style.css`**

```css
.video-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.video-card {
  display: block;
  width: 100%;
  padding: 0;
  border: 1px solid var(--accent-dim);
  border-radius: var(--radius);
  background: var(--bg-surface);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  color: var(--text-secondary);
  text-align: left;
  cursor: pointer;
  overflow: hidden;
  transition: border-color 0.35s var(--transition-smooth),
    box-shadow 0.35s var(--transition-smooth);
}

.video-card:hover,
.video-card:focus-visible {
  border-color: var(--accent);
  box-shadow: 0 0 24px var(--accent-dim);
  outline: none;
}

.video-poster {
  position: relative;
  display: block;
  aspect-ratio: 16 / 9;
}

.video-poster img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.video-play {
  position: absolute;
  inset: 0;
  margin: auto;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: 1px solid var(--accent);
  background: rgba(8, 12, 20, 0.55);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-primary);
  transition: transform 0.3s var(--transition-smooth),
    box-shadow 0.3s var(--transition-smooth);
}

.video-card:hover .video-play {
  transform: scale(1.08);
  box-shadow: 0 0 24px var(--accent-glow);
}

.video-play svg {
  width: 20px;
  height: 20px;
  margin-left: 2px;
}

.video-soon {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 10px;
  text-align: center;
  font-family: var(--font-mono);
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.video-card[data-video-id] .video-soon {
  display: none;
}

.video-frame {
  display: block;
}

.video-frame[hidden] {
  display: none;
}

.video-frame iframe {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}

.video-title {
  display: block;
  padding: 12px 16px;
  font-size: 0.85rem;
  letter-spacing: 0.06em;
  color: var(--text-secondary);
}
```

- [ ] **Step 3: Add the click-to-load handler in `js/main.js`** — append at the end of the IIFE, just before the closing `})();`:

```js
  document.querySelectorAll('.video-card[data-video-id]').forEach(function (card) {
    card.addEventListener('click', function () {
      const id = card.getAttribute('data-video-id');
      const frame = card.querySelector('.video-frame');
      if (!id || !frame || frame.firstChild) return;
      frame.innerHTML =
        '<iframe src="https://www.youtube-nocookie.com/embed/' + id +
        '?autoplay=1&rel=0" title="' + card.dataset.title +
        '" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>';
      const poster = card.querySelector('.video-poster');
      if (poster) poster.hidden = true;
      frame.hidden = false;
    });
  });
```

Contract: empty `data-video-id` → click is a no-op and the "Coming soon" note stays visible. Non-empty 11-char ID → first click injects the nocookie iframe (autoplay), hides the poster; repeat clicks are no-ops.

- [ ] **Step 4: Verify**

Expected:
- 3 cards render in a 2-column grid (3rd wraps to row 2), frosted style, posters show the SVG tile, "Coming soon" label visible.
- Clicking a card does nothing (empty ID); "Coming soon" remains.
- In DevTools, run `document.querySelector('.video-card').dataset.videoId = '<real-11-char-id>'`, click → poster hides, iframe loads and autoplays.
- Keyboard: Tab reaches each card; Enter triggers the click; focus ring matches the glow.
- While a YouTube iframe plays in this section, the fixed background is the static image (Task 3 crossfade active) — no competing motion.
- No console errors.

---

### Task 5: Kit section (talent cards)

**Files:**
- Modify: `index.html` — new `#kit` section after `#gameplay`
- Modify: `css/style.css` — kit styles

**Interfaces:**
- Consumes: `img/tsaritsa/icon-skill.svg`, `icon-burst.svg`, `icon-passive.svg` (Task 1); section shell (Task 2).
- Produces: `#kit` (consumed by Task 7 nav).

- [ ] **Step 1: Add the section to `index.html`** — insert after the closing `</section>` of `#gameplay`:

```html
    <section id="kit" class="info-section" data-fill="placeholder" aria-label="Tsaritsa kit">
      <h2 class="section-eyebrow">The Kit</h2>
      <span class="section-rule" aria-hidden="true"></span>
      <div class="kit-meta">
        <span class="meta-badge">Cryo</span>
        <span class="meta-badge">Catalyst</span>
        <span class="meta-badge">5★</span>
      </div>
      <div class="kit-grid">
        <article class="talent-card">
          <div class="talent-head">
            <img class="talent-icon" src="img/tsaritsa/icon-skill.svg" alt="" loading="lazy" decoding="async">
            <div>
              <h3 class="talent-name">Skill name</h3>
              <span class="talent-sub">Elemental Skill</span>
            </div>
          </div>
          <p class="talent-desc">Skill description appears here once confirmed.</p>
          <p class="talent-stats">Stats — TBD</p>
        </article>
        <article class="talent-card">
          <div class="talent-head">
            <img class="talent-icon" src="img/tsaritsa/icon-burst.svg" alt="" loading="lazy" decoding="async">
            <div>
              <h3 class="talent-name">Burst name</h3>
              <span class="talent-sub">Elemental Burst</span>
            </div>
          </div>
          <p class="talent-desc">Burst description appears here once confirmed.</p>
          <p class="talent-stats">Stats — TBD</p>
        </article>
        <article class="talent-card">
          <div class="talent-head">
            <img class="talent-icon" src="img/tsaritsa/icon-passive.svg" alt="" loading="lazy" decoding="async">
            <div>
              <h3 class="talent-name">Passive name (I)</h3>
              <span class="talent-sub">Passive I</span>
            </div>
          </div>
          <p class="talent-desc">Passive description appears here once confirmed.</p>
          <p class="talent-stats">Stats — TBD</p>
        </article>
        <article class="talent-card">
          <div class="talent-head">
            <img class="talent-icon" src="img/tsaritsa/icon-passive.svg" alt="" loading="lazy" decoding="async">
            <div>
              <h3 class="talent-name">Passive name (II)</h3>
              <span class="talent-sub">Passive II</span>
            </div>
          </div>
          <p class="talent-desc">Passive description appears here once confirmed.</p>
          <p class="talent-stats">Stats — TBD</p>
        </article>
      </div>
    </section>
```

- [ ] **Step 2: Add kit CSS to `css/style.css`**

```css
.kit-meta {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
}

.meta-badge {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: 0.72rem;
  letter-spacing: 0.12em;
  padding: 6px 14px;
  border: 1px solid var(--accent-dim);
  border-radius: 999px;
  color: var(--text-secondary);
  background: rgba(8, 12, 20, 0.45);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.kit-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.talent-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 20px;
  border: 1px solid var(--accent-dim);
  border-radius: var(--radius);
  background: var(--bg-surface);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.talent-head {
  display: flex;
  align-items: center;
  gap: 14px;
}

.talent-icon {
  width: 52px;
  height: 52px;
  flex: 0 0 auto;
  object-fit: cover;
  border: 1px solid var(--accent-dim);
  border-radius: 10px;
  background: rgba(8, 12, 20, 0.6);
}

.talent-name {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1rem;
  letter-spacing: 0.08em;
  color: var(--text-primary);
}

.talent-sub {
  font-size: 0.66rem;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.talent-desc {
  font-size: 0.9rem;
  line-height: 1.65;
  color: var(--text-secondary);
}

.talent-stats {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--accent);
}
```

- [ ] **Step 3: Verify**

Expected: 2×2 card grid; icons render as placeholder tiles (skill cross / burst cross+ring / passive diamonds); three pill badges centered above the grid; eyebrow + rule consistent with other sections; hero and gameplay sections unchanged.

---

### Task 6: Arsenal section (weapon + materials)

**Files:**
- Modify: `index.html` — new `#arsenal` section after `#kit`
- Modify: `css/style.css` — arsenal styles

**Interfaces:**
- Consumes: `img/tsaritsa/icon-weapon.svg`, `icon-material.svg` (Task 1); section shell (Task 2).
- Produces: `#arsenal` (consumed by Task 7 nav).

- [ ] **Step 1: Add the section to `index.html`** — insert after the closing `</section>` of `#kit`:

```html
    <section id="arsenal" class="info-section" data-fill="placeholder" aria-label="Weapon and level-up materials">
      <h2 class="section-eyebrow">Arsenal</h2>
      <span class="section-rule" aria-hidden="true"></span>

      <div class="weapon-panel">
        <img class="weapon-img" src="img/tsaritsa/icon-weapon.svg" alt="" loading="lazy" decoding="async">
        <div class="weapon-info">
          <h3 class="weapon-name">Weapon name</h3>
          <span class="weapon-type">Catalyst · 5★</span>
          <p class="weapon-stats">Base ATK — · Substat —</p>
          <p class="weapon-passive">Weapon passive appears here once confirmed.</p>
        </div>
      </div>

      <div class="materials">
        <h3 class="materials-group">Ascension</h3>
        <ul class="material-list">
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Namecleansing</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Boss material</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Ascension material</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Common material</span>
            <span class="material-qty">×—</span>
          </li>
        </ul>
        <h3 class="materials-group">Talent Books</h3>
        <ul class="material-list">
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Talent book · Lv 10</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Talent book · Lv 20</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Talent book · Lv 30</span>
            <span class="material-qty">×—</span>
          </li>
        </ul>
        <h3 class="materials-group">Level Up</h3>
        <ul class="material-list">
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Level material · 20–40</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Level material · 40–50</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Level material · 50–60</span>
            <span class="material-qty">×—</span>
          </li>
          <li class="material-row">
            <img class="material-icon" src="img/tsaritsa/icon-material.svg" alt="" loading="lazy" decoding="async">
            <span class="material-name">Level material · 60–90</span>
            <span class="material-qty">×—</span>
          </li>
        </ul>
      </div>
    </section>
```

- [ ] **Step 2: Add arsenal CSS to `css/style.css`**

```css
.weapon-panel {
  display: grid;
  grid-template-columns: 160px 1fr;
  gap: 22px;
  padding: 22px;
  border: 1px solid var(--accent-dim);
  border-radius: var(--radius);
  background: var(--bg-surface);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.weapon-img {
  width: 100%;
  aspect-ratio: 3 / 4;
  object-fit: cover;
  border: 1px solid var(--accent-dim);
  border-radius: 10px;
  background: rgba(8, 12, 20, 0.55);
}

.weapon-name {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1.35rem;
  letter-spacing: 0.06em;
  color: var(--text-primary);
}

.weapon-type {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.weapon-stats {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--accent);
}

.weapon-passive {
  font-size: 0.88rem;
  line-height: 1.6;
  color: var(--text-secondary);
}

.materials {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.materials-group {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 0.78rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--text-secondary);
}

.material-list {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.material-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 14px;
  border: 1px solid rgba(126, 200, 227, 0.14);
  border-radius: 10px;
  background: rgba(8, 12, 20, 0.45);
}

.material-icon {
  width: 34px;
  height: 34px;
  flex: 0 0 auto;
  object-fit: cover;
  border: 1px solid var(--accent-dim);
  border-radius: 8px;
}

.material-name {
  flex: 1;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.material-qty {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: 0.8rem;
  color: var(--accent);
}
```

- [ ] **Step 3: Verify**

Expected: weapon panel with image left / info right; three grouped material lists (Ascension 4 rows, Talent Books 3 rows, Level Up 4 rows) in a 2-column row grid; quantities rendered in mono accent color; placeholder glyph icons on every row.

---

### Task 7: Anchor menu (fixed, center-right)

**Files:**
- Modify: `index.html` — nav element after `#controls`
- Modify: `css/style.css` — nav styles + mobile rules
- Modify: `js/main.js` — active-section highlight

**Interfaces:**
- Consumes: section ids `hero`, `gameplay`, `kit`, `arsenal` (Tasks 2–6).
- Produces: `.section-nav a.is-active` state (no downstream consumers).

- [ ] **Step 1: Add the nav to `index.html`** — insert after the closing `</div>` of `#controls`:

```html
  <nav class="section-nav" aria-label="Page sections">
    <a href="#hero">Countdown</a>
    <a href="#gameplay">Gameplay</a>
    <a href="#kit">Kit</a>
    <a href="#arsenal">Arsenal</a>
  </nav>
```

- [ ] **Step 2: Add nav CSS to `css/style.css`**

```css
.section-nav {
  position: fixed;
  top: 50%;
  right: 24px;
  transform: translateY(-50%);
  z-index: 10;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.section-nav a {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 0.68rem;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--text-muted);
  text-decoration: none;
  padding: 12px 16px;
  border: 1px solid transparent;
  border-radius: var(--radius);
  text-align: center;
  transition: color 0.35s var(--transition-smooth),
    border-color 0.35s var(--transition-smooth),
    background 0.35s var(--transition-smooth);
}

.section-nav a:hover,
.section-nav a:focus-visible,
.section-nav a.is-active {
  color: var(--text-primary);
  border-color: var(--accent-dim);
  background: rgba(8, 12, 20, 0.45);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  outline: none;
}
```

- [ ] **Step 3: Add nav mobile rules** — inside the existing `@media (max-width: 768px)` block in `css/style.css`:

```css
  .section-nav {
    right: 16px;
  }

  .section-nav a {
    padding: 9px 12px;
    font-size: 0.6rem;
    letter-spacing: 0.2em;
  }
```

- [ ] **Step 4: Add the active-section observer in `js/main.js`** — append at the end of the IIFE, after the video click-to-load handler:

```js
  const navLinks = Array.prototype.slice.call(document.querySelectorAll('.section-nav a'));

  function setActiveNav(id) {
    navLinks.forEach(function (a) {
      a.classList.toggle('is-active', a.getAttribute('href') === '#' + id);
    });
  }

  if ('IntersectionObserver' in window) {
    const sectionObserver = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) setActiveNav(entry.target.id);
      });
    }, { rootMargin: '-45% 0px -0% 0px' });
    ['hero', 'gameplay', 'kit', 'arsenal'].forEach(function (id) {
      const s = document.getElementById(id);
      if (s) sectionObserver.observe(s);
    });
  }
```

The `rootMargin` collapses the "active band" to a line at the top quarter of the viewport: the section crossing that line gets highlighted. Smooth scrolling on link click comes from the existing `html { scroll-behavior: smooth; }` — no extra JS needed.

- [ ] **Step 5: Verify**

Expected:
- Nav vertically centered on the right edge; no overlap with the top-right controls or the fixed bottom timeline.
- Clicking a link smooth-scrolls to that section (and updates the URL hash).
- While scrolling, exactly the in-view section's link stays highlighted.
- Hover/focus states glow (accent border + frosted background).
- At 390px width: nav fits, no horizontal overflow.

---

### Task 8: Responsive pass, meta/SEO, full QA

**Files:**
- Modify: `css/style.css` — one `@media (max-width: 640px)` block
- Modify: `index.html` — 3 meta description tags + ld+json

**Interfaces:**
- Consumes: everything from Tasks 1–7.
- Produces: the finished page.

- [ ] **Step 1: Add the small-screen block to `css/style.css`**

```css
@media (max-width: 640px) {
  .video-grid {
    grid-template-columns: 1fr;
  }

  .kit-grid {
    grid-template-columns: 1fr;
  }

  .material-list {
    grid-template-columns: 1fr;
  }

  .weapon-panel {
    grid-template-columns: 1fr;
    justify-items: center;
    text-align: center;
  }

  .weapon-img {
    width: 180px;
  }
}
```

- [ ] **Step 2: Update meta descriptions in `index.html`**

All three of `<meta name="description">`, `<meta property="og:description">`, `<meta name="twitter:description">` become exactly:

```
Live countdown to the Tsaritsa in Genshin Impact Patch 7.3. She arrives December 16, 2026 at 04:00 UTC. Gameplay videos, kit breakdown, and ascension materials.
```

In the ld+json `WebPage` entry: `"description"` becomes the same string, and `"dateModified"` becomes `"2026-10-25"`.

- [ ] **Step 3: Full regression QA — desktop (~1280px)**

Run `python -m http.server 8080` in the project root; open `http://localhost:8080`.
Checklist:
- First viewport identical to the pre-change design: countdown centered, quotes below, timeline fixed at bottom, snow falling, bg video playing, music/video toggles work, Reddit link works.
- Scroll: hero → Gameplay → Kit → Arsenal flow at a consistent 880px column; crossfade fires past the hero and reverses at top (Task 3 checks still hold).
- Nav: center-right, links scroll, active highlight follows.
- Video cards: "Coming soon" visible, click no-op; with a real ID set via DevTools the iframe loads and plays.
- Console: zero errors; Network: all images 200; no horizontal overflow at any scroll position.
- `prefers-reduced-motion` (DevTools rendering emulation): snow slowed/stopped as before, crossfade and nav swaps instant.

- [ ] **Step 4: Full regression QA — mobile (~390px)**

Same checklist with DevTools device emulation (or a real device):
- Hero uses the 92px calc (no sliver of the next section visible on load).
- All grids single-column; weapon panel stacks with a centered 180px image.
- Nav at 16px from the right edge; no overlap with the top controls.
- No horizontal overflow; page scrolls smoothly; fixed timeline never covers the last material row (existing `padding-bottom: clamp(170px, 26vh, 220px)` on `#main-content` clears it).

- [ ] **Step 5: Confirm placeholder surface**

Grep the repo for `data-fill="placeholder"` — expected: exactly 3 matches (`#gameplay`, `#kit`, `#arsenal`). Grep for `Stats — TBD` (4 matches) and `×—` (11 matches) as the fill-in markers.

## Later Drop-in Checklist (for when real content exists)

1. **Videos:** set `data-video-id="<11-char YouTube ID>"` on each `.video-card` in `#gameplay`; optionally replace the poster `img` src per card. The "Coming soon" note hides automatically (CSS `:not`-free rule keyed on attribute presence — see `.video-card[data-video-id] .video-soon`).
2. **Kit:** replace talent names, descriptions, and stats in `#kit`; replace `Cryo` / `Catalyst` / `5★` badges if the confirmed data differs.
3. **Arsenal:** replace weapon name/type/stats/passive in `#arsenal`; replace material names and `×—` quantities.
4. **Images:** swap any `img/tsaritsa/*.svg` for real art (PNG/WebP) at the same filenames; update the `src` attributes only if extensions change.
5. Remove `data-fill="placeholder"` from each section once filled.

## Self-Review Notes

- Spec coverage: gameplay videos ✔ (Task 4), kit ✔ (Task 5), weapon + materials ✔ (Task 6), scroll crossfade ✔ (Task 3), center-right menu with click-to-scroll only ✔ (Task 7), theme safety ✔ (Global Constraints + token-only CSS), placeholder strategy ✔ (Tasks 1, 4–6 + drop-in checklist).
- The "TBD / ×—" strings appearing in the plan are the intentional, user-requested placeholder copy — not plan gaps.
- Class/attribute names are consistent across tasks: `.info-section`, `.section-eyebrow`, `.section-rule`, `.video-card` / `.video-poster` / `.video-frame` / `.video-play` / `.video-soon` / `.video-title`, `.kit-meta` / `.meta-badge` / `.kit-grid` / `.talent-card` / `.talent-head` / `.talent-icon` / `.talent-name` / `.talent-sub` / `.talent-desc` / `.talent-stats`, `.weapon-panel` / `.weapon-img` / `.weapon-info` / `.weapon-name` / `.weapon-type` / `.weapon-stats` / `.weapon-passive`, `.materials` / `.materials-group` / `.material-list` / `.material-row` / `.material-icon` / `.material-name` / `.material-qty`, `.section-nav` / `.is-active`, `body.past-hero`, `#hero` / `#gameplay` / `#kit` / `#arsenal`.
- Deviations from generic plan norms, on purpose: no test framework exists for this static site (verification = manual browser QA per task); no git commit steps (commits only if requested).
