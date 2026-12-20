# iPhone Duo Right-Rail Shell Adaptation

English | [简体中文](README.md)

A **zero-dependency, single-file** front-end shell: on iPhone Duo it clears the right-side system controls, turns the bottom navigation into a bottom-right vertical capsule, and supports press-and-drag selection. The capsule has **no fixed row count**: add a feature key to the nav and it gets another row. Regular phones keep the bottom bar.

> This is an unofficial technical demo, not affiliated with or endorsed by Apple. iPhone and Apple are trademarks of Apple Inc. See [NOTICE.md](NOTICE.md) for the originality statement.

![iPhone Duo 466×678 preview](screenshots/02-duo-466x678-env0.png)

More: [normal phone 390×844](screenshots/01-normal-390x844.png), [Duo touch state](screenshots/03-duo-466x678-touch.png), [Duo top=82](screenshots/04-duo-466x678-top82.png), [dynamic 7-row capsule](screenshots/05-duo-466x678-seven-rows.png), [English UI](screenshots/06-duo-466x678-en.png).

## Features

- **First-paint detection**: decides Duo rail mode before CSS and the main script, so the bottom bar does not flash first.
- **Safe areas**: `viewport-fit=cover` + `env(safe-area-inset-*)`; all four sides are handled separately, with a 72px fallback on the right.
- **Bottom-right vertical capsule**: default demo is three page keys + refresh (4 rows), with rounded glass, fine edges and highlights.
- **Any number of feature keys**: row count follows the `.nav-item` count. Use **Add a feature key / Remove a feature key** on the “Me” page to try 4 → 7 → 4 rows; height, hit-testing and active state update automatically.
- **Press-and-drag selection**: Pointer Events + pointer capture, spring follow, velocity squash, magnetic snap-back, edge rubber band; release on a key to open it.
- **Regular-phone fallback**: non-Duo devices keep the horizontal bottom bar.
- **Debugging aids**: desktop “Simulate Duo” button and live `env()` readout.
- **No build, no third-party dependencies**: open one HTML file.

## Files

| File | Purpose |
| --- | --- |
| [duo-shell-demo.html](duo-shell-demo.html) | Full single-file template (HTML + CSS + JS, Chinese UI) |
| [duo-shell-demo.en.html](duo-shell-demo.en.html) | The same template with English UI copy |
| [docs/technical-notes.md](docs/technical-notes.md) | Technical notes (Chinese) |
| [docs/technical-notes.en.md](docs/technical-notes.en.md) | Technical notes (English) |
| [screenshots/](screenshots/) | Clean previews captured from the template itself |
| [NOTICE.md](NOTICE.md) | Originality statement and trademark notice |
| [LICENSE](LICENSE) | MIT License |

## Quick preview

1. Open `duo-shell-demo.en.html` (or `duo-shell-demo.html` for Chinese) directly via `file://`.
2. On desktop you get the normal bottom bar. Open “Me”, tap **Simulate Duo (desktop preview)**: it temporarily adds an 84px right safe area and switches to the bottom-right capsule.
3. Or use DevTools device emulation:
   - **Duo outer screen**: 466 × 678, DPR 3, mobile UA, safe area all 0 or right=84;
   - **Duo alternative posture**: safe-area top=82;
   - **Regular phone**: 390 × 844, should stay on the bottom bar.
4. The in-page **Debug info** shows `safe-area-inset-*`, viewport size, DPR, UA and current mode.

## How it detects Duo mode

The `__duoRailDetect()` script in `<head>` runs before first paint and adds `safe-rail` to `<html>` if any of these matches:

1. `env(safe-area-inset-right) >= 60px` (right vertical controls; 84px is common);
2. `env(safe-area-inset-top) >= 70px` (posture that only exposes top safe area; 82px is common);
3. iPhone + `devicePixelRatio >= 2.5` + screen/viewport fallback dimensions (outer ~466×678, inner ~669×867) for when `env()` temporarily reads 0.

A regular iPhone 390×844, desktop and other phone sizes do not match. Detection re-runs on `resize`, `orientationchange`, `pageshow` and `visibilitychange`.

## Integration

1. **viewport**: use `viewport-fit=cover`; the template also includes the optional `maximum-scale=1, user-scalable=no` and gesture guards — keep or remove them for your product.
2. **First-paint detection**: copy the `<head>` detection script before CSS and the main script (template §1).
3. **Shell CSS**: copy the `:root` safe-area variables, the fixed-viewport `body` / `.app` / `.page` layout and the `html.safe-rail` safe-area and capsule rules (template §2–§3).
4. **Nav HTML + swipe JS**: keep the `.bottom-nav`, `.nav-item`, `.nav-refresh`, `.nav-label-full/short` structure; copy `initRailDock()`, `railMetrics()` etc. (template §5). Page keys use `data-page="..."`; non-swipe action keys use `data-noswipe="true"`.
5. **Optional**: the desktop preview and debug panel (template §6) can be removed.

See [docs/technical-notes.en.md](docs/technical-notes.en.md) for parameters, cascade order and pitfalls.

## Key values

The final look is “D2”: short at rest, expands on touch:

- 72px minimum right safe area in rail mode; header and page use `calc(... + var(--safe-right))` to clear the rail.
- Capsule layout box is 60px wide; each key is 48×46. With the default 4 keys, `::before` scales to `.7667 × .9136` for an approximately 46×190 visual capsule, then returns to full size on touch; adding/removing keys grows/shrinks height automatically.
- Rest highlight is about 42×44; during drag it grows to a 70–74px sphere.
- Glass is about 10% white + `blur(20px) saturate(80%)` + neutral thin edge/inner highlights; icon and text ink are neutral.
- Refresh is the last-row independent action (`order:5`, `data-noswipe="true"`). Swipe selection covers every `[data-page]` key and skips `data-noswipe` actions.
- Drag animation uses `requestAnimationFrame` and only writes transforms/CSS variables.
- `prefers-reduced-motion: reduce` disables squash, glow, ripple and bounce but keeps all selection logic.

## Simulated verification

Done in Chromium device emulation (DOM px):

- 390×844 regular phone: `safe-rail=false`, horizontal bar at `0–390 × 777–844`;
- 466×678, all safe areas 0, iPhone UA + DPR 3: `safe-rail=true`; capsule `388–448 × 453–664`; refresh at `394–442 × 609–655`;
- Drag from “Home” to “Me” on the Duo capsule: the profile page becomes visible, `#navProfile` is active and `rail-thumb` reaches its target (105px);
- Desktop 390×844 with **Simulate Duo**: `safe-rail=true`, mock status capsule shown;
- Dynamic row count: default 4 rows → nav `453–664`; three clicks on “Add a feature key” → 7 rows, nav `306–664`; removing all three returns to 4 rows `453–664`.

### Add or remove a feature key

No CSS change is needed. A page key needs one button and one matching `section`:

```html
<!-- inside <nav class="bottom-nav">; any data-page key joins swipe selection -->
<button type="button" class="nav-item" data-page="saved">
  <svg ...></svg>
  <span class="nav-label-full">Saved</span>
  <span class="nav-label-short">Saved</span>
</button>

<!-- inside <main class="page" id="page"> -->
<section data-page="saved"><!-- page content --></section>
```

The nav is a vertical flex container; its height is driven by its children. `railMetrics()` reads fresh `getBoundingClientRect()` values on every measurement, so hit-testing, the thumb and active state recalculate automatically. Action-only keys (e.g. refresh) use `data-noswipe="true"`.

## Known limits

- This is a Web-shell approach for `html.safe-rail`; no native app implementation is included.
- Duo safe areas vary by posture/system version; do not hard-code arbitrary numbers — verify `env()` on the real device.
- If your page already has a fixed bottom bar, transformed ancestors or `backdrop-filter` containers, check the technical notes point by point.
- Desktop “Simulate Duo” is for layout preview only; real devices do not need `.demo-pill`.
- Capsule row count has no hard-coded cap, but height is constrained by the screen; keep it to about 8 rows or add compact/scroll rules for larger sets.

## License

Code and docs are under the [MIT License](LICENSE). Author: YuJiaxi. Please keep [NOTICE.md](NOTICE.md) when redistributing.
