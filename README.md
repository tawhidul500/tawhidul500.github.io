# Tawhidul Islam — Portfolio

Single-file static portfolio website for **Tawhidul Islam** ([@tawhidul500](https://github.com/tawhidul500)),
SQA Engineer · Web Developer · Automation & AI Video Creator, Dhaka, Bangladesh.

## Contents

- `site/index.html` — the entire site (HTML + CSS + JS in one file, no build step,
  no external dependencies except Google Fonts with system-font fallbacks).

Sections: hero, about, projects (with category filter), skills, services, contact.
Dark modern design, responsive, accessible (skip link, focus states, ARIA labels,
`prefers-reduced-motion` support).

## Deploy (GitHub Pages)

1. Create a public repository named **`tawhidul500.github.io`** on GitHub.
2. Copy `site/index.html` to the repository root as `index.html` (and this README).
3. Push to the `main` branch.
4. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch →
   `main` / (root)**.
5. The site goes live at <https://tawhidul500.github.io> within a minute or two.

To update later, edit `index.html` and push again — Pages redeploys automatically.
