# TheTechTiger.github.io

Portfolio site for **Akhilesh Wagh** ([@TheTechTiger](https://github.com/TheTechTiger)). Static HTML/CSS/JS, published with GitHub Pages from the `main` branch root.

Live: **https://TheTechTiger.github.io**

## What's here

- `index.html` — single-page portfolio (about, experience, projects, skills, achievements, leadership, contact)
- `styles.css`, `script.js` — responsive dark theme, mobile nav, scroll reveal, reduced-motion support
- `assets/hero.mp4` — 8s looping hero film, drawn frame by frame in code
- `assets/hero-banner.gif` — 800×200 loop used in the GitHub profile README
- `assets/poster.png` — still frame used while the video loads
- `motion/index.html` — the self-contained animation source (`window.seek(seconds)`)
- `brand.md`, `MOTION.md`, `motion-brief.md` — the design system the film was built from

## Motion graphics workflow

Built with the [Motion Graphics Skill Pack](https://github.com/charlie947/motion-graphics-skills):

1. `brand-intake` → `brand.md` (identity, hex codes, audience, feeling)
2. `MOTION.md` (colour jobs, type, timing, easing, texture, five "nevers")
3. `motion-brief-writer` / `motion-prompt-writer` → `motion-brief.md` (8-part brief, one scene)
4. `title-sequence-3d` + `milestone-reveal` principles → `motion/index.html`: a deterministic, code-drawn scene with seeded values only, exposed as `window.seek(seconds)`
5. Frames captured in headless Chromium, encoded with ffmpeg (MP4 1920×1080/16fps, GIF 800×200/8fps)

The scene: circuit traces assemble around a typed name, data packets flow during a hold, then the frame resets to a seamless loop.

## Content source

Resume and project details from `~/Documents/ResumeContext/` (Personal.md and the eight project notes). No invented numbers or claims.
