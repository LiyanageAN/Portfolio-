# Asinsala Nimnadi | Portfolio

Personal portfolio website of Asinsala Nimnadi Liyanage, IT undergraduate (HNDIT, ATI Tangalle).

Live site: https://liyanagean.github.io/Portfolio-/

## What is inside

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `.github/workflows/deploy.yml`: deploys the site to GitHub Pages on every push to `main`
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Deploy

1. Go to **Settings > Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `main`, or run the workflow from the **Actions** tab.

## Edit

Open `index.html` and change the text in each section. To add a photo, save it as `assets/profile.jpg` (a square photo works best). The hero card shows it automatically, and falls back to the `AN` initials when the file is missing.

## Animations

- **Three.js** (loaded from jsDelivr) draws the wave of points and the floating shapes behind the hero. It follows the cursor and the scroll position, and stops when the hero is off screen.
- **GSAP** with ScrollTrigger and SplitText (also from jsDelivr) runs the intro, the heading reveals, the scroll progress bar, the timeline line, the counters, the marquee, the card reveals, the card tilt and the magnetic buttons.
- Visitors who turn on "reduce motion" get a simple fade-in and no WebGL animation. If the CDN is blocked, the site still works and uses the same simple fade-in.
