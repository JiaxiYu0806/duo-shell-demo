# Technical Notes & Pitfalls

English | [简体中文](technical-notes.md)

This document covers only the Web shell: first-paint detection, safe areas, the variable-row bottom-right capsule, press-and-drag selection and mobile layout pitfalls. All numbers follow the current CSS of `duo-shell-demo.html`.

## 1. Treat it as a shell, not a normal responsive page

The right-side system controls on Duo are not an ordinary landscape notch: they make the safe area a vertical strip, and `safe-area-inset-right` and `top` may not appear together. Lay out by safe-area values, not by orientation media queries.

- Shell: `body` is fixed to `100dvh`, `overflow:hidden`, and uses safe-area padding on top/left/right.
- The only scrolling container is `.page`: `overflow-y:auto`, `min-height:0`, `overscroll-behavior:contain`.
- Bottom navigation: in normal mode it sits in document flow as a horizontal row; in rail mode it becomes `position:fixed` at bottom-right.
- `viewport-fit=cover` is required in the viewport meta, otherwise `env(safe-area-inset-*)` stays 0.

## 2. First-paint detection

If detection waits for the main script, the first frame can flash a bottom bar before jumping right. Put the detector in `<head>` before the CSS and add the class directly on `<html>`.

Any of these matches (`safe-rail`):

```js
var rail = right >= 60 || top >= 70 ||
  (/iPhone|iPod/i.test(navigator.userAgent) && devicePixelRatio >= 2.5 &&
   dimsOk(screen.width, screen.height) || dimsOk(innerWidth, innerHeight));
```

`dimsOk(w, h)` covers:

- `max(w,h) <= 720 && min(w,h) >= 300` (outer screen, e.g. 466×678);
- `min(w,h) >= 600 && max(w,h) <= 900` (inner screen, e.g. 669×867).

Do not use `navigator.standalone` as the only signal; it is inconsistent across system versions and debug environments.

Re-run detection on window `resize`, `orientationchange`, `pageshow` and `visibilitychange`; the desktop demo button temporarily adds `demo-duo` and re-runs detection.

## 3. Safe area and layout

```css
html.safe-rail { --safe-right: max(env(safe-area-inset-right, 0px), 72px); }
html.safe-rail body { padding-right: 0; }
html.safe-rail .app-header { padding-right: calc(12px + var(--safe-right)); }
html.safe-rail .page { padding-right: calc(14px + var(--safe-right)); }
```

Notes:

- Do not add a fixed width or `transform` on `body`; it changes the coordinate base of inner `position:fixed` elements.
- Do not only pad `.page`: the `.app-header` is also at risk of running under the rail.
- Capsule placement is driven by `--rail-pill-right` and `--rail-pill-w`: measure the system capsule's center on the target device and compute `right = pillRight + (pillWidth - 60) / 2`; do not reuse an old size.
- Narrow content gets tight: the template uses `@container page (max-width: 340px)` to scale hero text and cards. Prefer a container query over viewport media queries because the width loss comes from right padding.

## 4. Multi-row capsule (row count follows feature count)

The default demo has 4 rows: 3 page keys + refresh (`order:5`). There is no fixed row count: `.bottom-nav` is a vertical flex container whose height grows with its `.nav-item` children.

- Layout box is about 60px wide; buttons ~48×46; `bottom: calc(14px + var(--safe-bottom))`.
- Resting visual uses `::before { transform: scale(.7667, .9136) }`; the layout box is not scaled.
- On touch/drag `::before` returns to `scale(1)` and short labels show immediately.
- Refresh is the last-row action key (`data-noswipe="true"`), click reloads with `_r=`; it does not join swipe selection.
- Add glass only on `::before` / `.rail-thumb`; do **not** put `backdrop-filter` on `.bottom-nav` itself: it creates a containing block for fixed descendants and changes their positioning.

### Adding or removing feature keys

No CSS change is required. Put a button in `<nav class="bottom-nav">` and a matching `<section>` in `#page`:

```html
<button type="button" class="nav-item" data-page="saved">
  <svg viewBox="0 0 24 24" aria-hidden="true">…</svg>
  <span class="nav-label-full">Saved</span>
  <span class="nav-label-short">Saved</span>
</button>

<section data-page="saved"><!-- page content --></section>
```

- `railItems()` returns `.nav-item:not([data-noswipe])`, so new buttons join swipe selection automatically.
- `railMetrics()` reads fresh `getBoundingClientRect()` values; capsule height, hit-testing and the thumb recalculate.
- Action-only keys use `data-noswipe="true"`; only those need their own click handling.
- The “Me” page in the template has **Add a feature key / Remove a feature key** buttons that insert/remove a button + section at runtime: default 4 rows, 7 rows after three clicks (`nav 306–664`), back to 4 rows `453–664`.
- There is no hard-coded row cap, but height is bounded by the screen; around 8 rows is a practical maximum unless you add compact/scroll rules.

Colour baseline:

```css
background: rgba(255,255,255,.10);        /* .12 while touching */
backdrop-filter: blur(20px) saturate(80%);
border: 1px solid rgba(255,255,255,.62);
```

Add neutral inner highlights, bottom inner shadow and a very fine neutral outer ring with dark/grey icons. Avoid coloured fills or glows; for dark backgrounds change `--capsule-ink*` and keep the glass transparent.

## 5. Switching from bottom bar to vertical capsule

`html.safe-rail .bottom-nav`:

- `position: fixed; right: ...; bottom: ...; width: 60px; flex-direction: column; gap: 3px;`
- `border-radius:29px; touch-action:none; user-select:none;`
- Text: icons only at rest; 2-character short labels shown during touch/drag (`nav-label-short`).
- Thumb: 42×44 ellipse at rest, 70–74 sphere while dragging.
- Labels must appear immediately (`opacity 0s; transition-delay:0s !important`); avoid delayed stagger, it feels laggy.

In normal mode the same `initRailDock()` handles horizontal swiping; in Duo mode `flexDirection === 'column'` chooses the Y axis automatically.

## 6. Swipe gesture

1. On `pointerdown`, ignore `.nav-item[data-noswipe]` (e.g. refresh); call `setPointerCapture()` for page keys and record the start point.
2. On `pointermove`, read fresh `getBoundingClientRect()` for each key and use nearest-center to pick the hot key; never hard-code pixel targets.
3. Use `requestAnimationFrame` for exponential finger following plus velocity-driven `scale` squash (~±15%), plus an edge rubber band `b = (1 - 1/(x*0.55/d + 1)) * d`.
4. On `pointerup`, use the release coordinates as the target; spring approximate `K=360, C=26` (small overshoot then snap).
5. Call `preventDefault()` on `pointerdown`; suppress click for 450ms in capture phase after a drag so the old key does not also activate.
6. Support `prefers-reduced-motion`: skip rAF animation and place directly, while keeping selection logic.
7. On `pointercancel`, reset only — never switch page.

### Common test mistakes

- Confirm the page is not blank/a login screen; otherwise all rects are zero.
- Capsule height changes with item count; re-read button centers for each layout.
- A click-only test is not enough: assert rect geometry, highlight size/color, active page after swipe, and that refresh is excluded.
- `Input.dispatchMouseEvent` can trigger Pointer Events in browser emulation; re-read coordinates after scrolling or zoom changes.

## 7. `@property` and animation

The ellipse-to-sphere highlight needs independent X/Y scaling:

```css
transform: translate3d(var(--thumb-x), var(--thumb-y), 0)
  scale(calc(var(--thumb-sx,1) * var(--thumb-ex,1)), calc(var(--thumb-sy,1) * var(--thumb-ey,1)));
```

Register `@property --thumb-ex { syntax:'<number>'; inherits:false; initial-value:1 }` (same for `--thumb-ey`), otherwise the transition jumps.

Animation notes:

- Animate only `transform` / `opacity` / CSS variables, not width/height/top/left;
- Capsule expand ≈ `.44s`, collapse `.5s`; disable all under reduced motion;
- Avoid overly stiff easing (e.g. `1.38`), or it looks like there was no animation.

## 8. Pitfall quick reference

| Pitfall | Handling |
| --- | --- |
| Checking only `safe-area-inset-right` | Real device may expose only top 82px or env=0; use three-way fallback + delayed re-check |
| Bottom `backdrop-filter` changes fixed descendants' containing block | Put glass on `::before`, not on `.bottom-nav` |
| Scaling the nav with `transform: scale()` | Scale only the `::before` visual; layout box and hit coords stay intact |
| Using old drag targets | Read `getBoundingClientRect()` live; rerun tests after layout changes |
| Swipe to new key still triggers old key click | `preventDefault` + pointer capture + 450ms click suppression |
| Labels lag after touch | Show immediately: `opacity:0s; transition-delay:0s !important` |
| Page will not scroll | `body overflow:hidden`: `.page` must own scrolling and have `min-height:0` |
| Ordinary phones mistakenly get rail mode | Three-way condition; ordinary iPhone 390×844 (top=59) should not match |
| Asserts no longer match layout | Assert geometry, color and behavior together; update values after changes |

## 9. Integration checklist

- [ ] `viewport-fit=cover`; first-paint detection before CSS
- [ ] All four safe-area sides handled; 72px right fallback; header and content clear the rail
- [ ] Regular 390 phone stays on bottom bar; non-Duo iPhone not mis-detected
- [ ] Capsule aligns horizontally with the system capsule (measure center; ±1px)
- [ ] Rest/drag sizes, ellipse/sphere and instant labels verified
- [ ] Refresh is the last-row action key, reload carries `_r=`, excluded from swiping
- [ ] Adding/removing a `data-page` key keeps height, active state and hit-testing correct
- [ ] Swipe: live highlight, release opens selected page, no stale click
- [ ] `prefers-reduced-motion` still allows click/switch
- [ ] After layout edits, rerun geometry + behavior checks; verify `env()` on a real device

## 10. Simulated verification

Chromium device emulation results (DOM px, not a real device):

| Scenario | Result |
| --- | --- |
| 390×844 regular phone | `safe-rail=false`, bottom bar `0–390 × 777–844` |
| 466×678, env all 0, iPhone UA/DPR3 | `safe-rail=true`, nav `388–448 × 453–664`, 4 rows |
| Same size, drag Home → Me | profile visible, `#navProfile` active, thumb target 105px |
| Desktop 390×844, **Simulate Duo** | `safe-rail=true`, capsule column, `.demo-pill` shown |
| +3 “Add a feature key” clicks | 7 rows, nav `306–664`; remove 3 → 4 rows `453–664` |

On a real device open the debug panel to check `env()` and adjust `--rail-pill-right` / `--rail-pill-w` if needed.
