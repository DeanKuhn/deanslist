# Structure

## Stack

Plain HTML/CSS/JS. No framework; the only build step is compiling Tailwind.

- **Tailwind CSS** via CLI (`@tailwindcss/cli`, compiled at build time)
- **Chart.js** via CDN (loaded only on pages that need charts)
- **Google Fonts**: Space Grotesk 700, IBM Plex Sans, IBM Plex Mono

## File layout

```
index.html              — homepage (hero → project cards → about)
projects/
  pharmawatch.html      — PharmaWatch project page
  music-growth.html     — Music Growth Pipeline project page
  kitchensync.html      — KitchenSync project page
  package-router.html   — VRP-TW / WGUPS project page
public/
  images/               — static assets
.github/workflows/
  deploy.yml            — GitHub Pages deploy on push to main
```

## Live data

One project fetches JSON client-side via `fetch()` and renders it with Chart.js. If the fetch fails, silently omit the section.

| Project | URL | Renders |
|---|---|---|
| VRP-TW | `DeanKuhn/ga-combined-routing-loading/main/data/ga_results.json` | Single-line chart: fitness score vs generation |

All URLs are `https://raw.githubusercontent.com/` prefixed.

## Projects (display order)

1. **PharmaWatch** — Drug safety signal detection over FDA adverse event data. Status: live.
2. **Music Growth Pipeline** — Spotify listener growth tracking. Status: live.
3. **KitchenSync** — ML demand forecasting. Status: completed.
4. **Package Router (VRP-TW)** — Genetic algorithm vehicle routing. Status: completed.

## Deploy

Push to `main` → GitHub Actions builds and deploys to GitHub Pages. Custom domain `deanslist.dev` via `public/CNAME`, DNS on Porkbun.
