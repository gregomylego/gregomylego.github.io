# gregomylego.github.io

Source for [gregomylego.com](https://www.gregomylego.com) — Greg Martin's Product Content Leader portfolio.

Plain HTML/CSS/JS, no build step, no dependencies. Everything in this repo is the published site.

## Site structure

```
index.html              Home
resume.html             Full resume
portfolio.html          Case study index
testimonials.html       20 recommendations, grouped by theme
contact.html            Email / phone / LinkedIn
case-studies/
  cms-github-migration.html
  appcues-digital-adoption.html
  vocabulary-governance.html
  localization-at-scale.html
  content-design-system.html
  team-leadership.html
assets/
  css/styles.css        Shared design system
  js/main.js             Mobile nav toggle (vanilla JS)
  images/                Headshots + case study visuals
CNAME                    Custom domain (gregomylego.com)
```

## Hosting

This repo is named `gregomylego.github.io`, so GitHub Pages serves it at the root of `https://gregomylego.github.io/` once Pages is enabled (Settings → Pages → Deploy from branch → `main` / `root`).

The `CNAME` file points the custom domain `gregomylego.com` at this site — DNS for that domain needs A records pointing to GitHub Pages' IPs (185.199.108.153, .109.153, .110.153, .111.153) and a CNAME record for `www` → `gregomylego.github.io`.

## Adding a profile photo or new case study

Same as before — drop images into `assets/images/`, copy an existing case study file in `case-studies/` as a starting point for a new one, and add a card for it to `index.html` and `portfolio.html`.
