# Portfolio site: rules for every edit

This is a single-file site (`index.html`) deployed to GitHub Pages by `.github/workflows/deploy.yml`.

## Never drop the animations and effects

Do not remove, simplify or "clean up" the animations and effects unless the owner asks for that in plain words. That covers:

- the Three.js wave and floating shapes behind the hero (`#heroCanvas`, the `<script type="module">` at the end)
- GSAP, ScrollTrigger and SplitText (loaded from jsDelivr) and everything they drive: intro timeline, heading reveals, scroll progress bar, About photo reveal and parallax, counters, marquee, timeline line, card batch reveals, contact clip-path, card tilt and glare, magnetic buttons
- the CSS effects: pulsing dot, spinning avatar ring, scroll cue

Always edit the current `index.html` on `main`, never an older copy or a version rebuilt from scratch. An edit made on an old copy is how the effects were lost once already (commit 2a5730e).

The deploy workflow has a "Check animations and effects are still there" step. It fails the deploy when a marker is missing. If the owner asks to drop an effect, remove its marker from that list in the same change.

## Design

- Colours: navy blue palette. `--accent #1d4ed8`, `--accent-dark #1e3a8a`, `--accent-soft #eff4ff`, `--accent-bright #60a5fa`. The Three.js colours and the favicon use the same values.
- Layout: wide container (`--max: 1680px`, fluid `--gutter`) so the page fills most of the screen.
- Photos are in `assets/`. The About photo sits in a fixed 4:5 frame (`.about-photo`) so it can never stretch tall. Keep that frame.
- Check every change at desktop and mobile widths.
