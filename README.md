# screesaver — Mac lockscreen animation collection

> ## Status: 🟢 Completed
>
> <progress value="95" max="100"></progress>
> **Progress: 95%** — The full lockscreen sequence, all 4 entrance variants, unlock/re-lock flow, and reduced-motion support all work; remaining 5% is extra variants and polish.

![Demo: the four entrance animations cycling](docs/demo.gif)

*All four animations cycling (GIF at 2× speed).*
**Live demo:** https://geltrax69.github.io/screesaver/
*(If that redirects to lalitsingh.me and 404s, the account's custom-domain
routing is being fixed — clone the repo and run it locally meanwhile, see
[How to run](#how-to-run).)*

<p align="center">
  <img src="banner.webp" alt="screesaver banner" width="100%" />
</p>

## What it is

A fullscreen **Mac lockscreen animation collection** built as a zero-dependency web page — one `index.html`, one CSS file, one JS file. The background fades in first, then a character cutout enters through one of **4 animation variants** (Drift In, Rise, Materialize, Arc), the clock and date stagger in, and clicking or pressing any key "unlocks" into a mock desktop. It's a fullscreen simulation (macOS won't let a web page replace the real lock screen) — convincing enough to demo, record, or project.

## The sequence

1. **Background** fades in alone (1400ms ease-out, slow 1.08→1 settle) — one focal point at a time.
2. **Character** enters with the selected animation (~650ms in), while the background dims slightly to hand it the focus.
3. **Clock + date** fade up, then the unlock hint — staggered 40ms apart.
4. **Idle**: the character gently floats; moving the mouse adds lerped parallax between background and character.
5. **Unlock**: click / any key → character and chrome exit fast (ease-in, ≤300ms), background blurs and pushes in, mock desktop fades up.

## The collection — 4 animations

| # | Name | What it shows off |
|---|------|-------------------|
| 1 | **Drift In** | Anticipation pull-back, then a spring overshoot settle |
| 2 | **Rise** | Dips first (anticipation), lands with a subtle squash |
| 3 | **Materialize** | Blur-to-sharp focus pull, quiet staging |
| 4 | **Arc** | Curved entry path with rotation — arcs beat straight lines |

## Controls

| Input | Action |
|---|---|
| `1` `2` `3` `4` | Play Drift In / Rise / Materialize / Arc |
| `R` | Replay the current animation |
| Click, or any other key | Unlock to the mock desktop |
| `Esc` (on desktop) | Re-lock and replay |
| Mouse move | Parallax between background and character |
| Pill bar (bottom) | Switch animation / replay with the mouse |

## What works (verified)

- ✅ Background fade-in with slow settle — `index.html` + `css/style.css`, served locally, all assets return 200
- ✅ 4 character entrance variants — verified `VARIANTS = ["drift","rise","materialize","arc"]` in `js/app.js`, variant buttons in the pill bar
- ✅ Clock + date stagger in — `#clock` / `#time` / `#date` elements wired in `js/app.js`
- ✅ Unlock flow — click or any key exits the stage (≤300ms ease-in) into the mock desktop; verified handler in `app.js`
- ✅ Re-lock — `Escape` (or the "Lock again" pill) returns to the lockscreen; verified `e.key === "Escape"` → `lock()`
- ✅ Keys `1–4` switch variants, `R` replays — verified key handlers in `js/app.js`
- ✅ Idle float + mouse parallax — present in `app.js`/`style.css`
- ✅ `prefers-reduced-motion` respected — everything jumps to final state
- ✅ No TODOs, FIXMEs, or stub code anywhere in the repo

## Motion principles

Built against Disney's 12 principles of animation:

- **Easing** — entrances ease-out (never linear); exits ease-in.
- **Physics** — overshoot via spring-like bezier, squash kept to 0.95–1.05, stagger capped at 50ms, `:active` scale on every control.
- **Staging** — sequenced focal points, dimmed background behind the character, explicit z-index layers.
- **Timing** — user-initiated motion completes ≤300ms; entrances share one duration family.
- Disney mapping: anticipation (pull-back/dip), arcs, secondary action (float + parallax), exaggeration (overshoot), slow in/out.

## Tech stack

| Layer | Tech |
|---|---|
| Markup | HTML5 (`index.html`) |
| Styling / animation | Vanilla CSS keyframes + cubic-bezier easings (`css/style.css`) |
| Logic | Vanilla JS, no frameworks (`js/app.js`) |
| Assets | PNG cutouts (`assets/background.png`, `assets/person.png`) |
| Motion method | Disney's 12 principles of animation (anticipation, arcs, squash, stagger, slow in/out) |

## How to run

**Live:** https://geltrax69.github.io/screesaver/ — then fullscreen the
browser (⌃⌘F on Mac). See the domain note at the top if it redirects.

**Locally** — zero dependencies, no build step:

```bash
git clone https://github.com/Geltrax69/screesaver.git
cd screesaver
python3 -m http.server 8000
# → http://localhost:8000  (then fullscreen the browser: ⌃⌘F on Mac)
```

Easiest alternative: double-click `index.html` and fullscreen the browser.

## Screenshots

Real captures from the running page (headless Chromium, 2026-12-12) — the
demo GIF at the top cycles all four animations, and here is the lockscreen
fully staged:

![Lockscreen fully staged: clock, date, character, animation bar](docs/screenshot.jpg)

## What you can add more

- [ ] More entrance variants (e.g. glitch-in, slide-from-edge, particle dissolve) — the `VARIANTS` array + CSS class pattern makes adding one trivial
- [ ] A real photo/upload slot so anyone can drop in their own character cutout
- [ ] Sound design — subtle whoosh on entrance, click on unlock (WebAudio, no assets needed)
- [ ] Time-of-day backgrounds — swap `background.png` based on the actual clock
- [ ] Record-mode — a query param (`?autoplay&variant=arc`) for clean screen recordings

## Project structure

```
screesaver/
├── index.html          # lockscreen stage, clock, variant bar, mock desktop
├── css/style.css       # all keyframes, easings, z-index layers
├── js/app.js           # sequencing, clock, parallax, unlock/lock
├── assets/
│   ├── background.png  # the classroom backdrop
│   └── person.png      # the character (alpha cutout)
├── docs/
│   ├── demo.gif        # all four animations cycling (2× speed)
│   └── screenshot.jpg  # fully staged lockscreen
├── banner.webp         # project banner
└── LICENSE             # MIT
```

## Licence

MIT — see [LICENSE](LICENSE).

---
*README written after code audit on 2026-10-08; demo captures and publish polish added 2026-12-12.*
