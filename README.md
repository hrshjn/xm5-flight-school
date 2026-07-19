# 📷 X‑M5 Flight School

An interactive **Fujifilm X‑M5 simulator + learning app** for a first-time camera owner. Every dial behaves like the real one — the exposure, depth-of-field, motion-blur and grain you see are computed from real photographic formulas, so what you learn here transfers straight to the camera.

**Live app:** https://hrshjn.github.io/xm5-flight-school/

## What's inside

| Tab | What it does |
|---|---|
| **Shoot** | Physics-real simulator: 6 scenes (golden-hour portrait, alpine landscape, waterfall, street action, dim café, Milky Way), 3 lenses (kit XC 15‑45, XF 35 f/1.4, XF 70‑300), AUTO/P/A/S/M modes, the film-sim dial, tap-to-focus, a top-down DOF bar with hyperfocal marker, live meter + histogram, ND filters, tripod, panning |
| **Learn** | 9 short lessons with demo strips rendered by the same engine — equivalent exposures, aperture/shutter/ISO ladders, stops as a currency, meter & histogram reading, hyperfocal focusing |
| **Gallery** | 8 stylised study frames (alpenglow tele, silky falls, surf action, astro, backlit portrait, fog, light trails, aurora) with the recipe **and the why** — pattern-matching practice for reading real portfolios |
| **Missions** | 6 photographic problems + a stops quiz, with badges: freeze motion, melt a waterfall, hyperfocal landscape, creamy portrait, low-light without flash, catch the Milky Way |
| **Your X‑M5** | Annotated dial tour, honest spec rundown (no EVF, no IBIS, 1/4000 mech), and a 10-minute day-one setup checklist |

## The physics

- EV arithmetic in ⅓ stops: `log₂(N²/t) = EV + log₂(ISO/100)`
- Thin-lens depth of field with APS-C circle of confusion 0.020 mm
- Motion blur from subject speed, focal length and shutter time
- Handheld-shake limit (1/eq. focal length, extended by OIS, removed by tripod)
- Star-trail drift vs the ~500 rule; ND filters as flat EV subtraction

Rendering is simplified for clarity; film simulations approximate character, not colour-accurate profiles.

## Run it

It's a single self-contained `index.html` — no build, no dependencies. Open the file in a browser, or serve the folder with anything (`python3 -m http.server`).

---

Fan-made study tool; not affiliated with FUJIFILM. Built with [Claude Code](https://claude.com/claude-code).
