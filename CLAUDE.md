# Maedeh's Portfolio

Personal portfolio website for Maedeh (photography and flower design).
Built with **Astro** (static site). Hosted on **GitHub Pages**.

Live URL: https://madriver-dev.github.io/my-portfolio/

## How it works

- `main` is the only branch.
- Every push to `main` runs `.github/workflows/deploy.yml`, which runs
  `npm run build` and publishes the `dist/` folder to GitHub Pages.
- `dist/` is never committed.

## Structure

```
src/pages/index.astro   # the home page (currently the only page)
public/                 # files served as-is (favicon, etc.)
astro.config.mjs        # site URL + base path (/my-portfolio)
```

Each file in `src/pages/` becomes a page: `src/pages/about.astro` → `/my-portfolio/about/`.

## Commands

```
npm install      # first time only
npm run dev      # local preview at http://localhost:4321/my-portfolio/
npm run build    # production build into dist/
```

## Rules for making changes

- Keep it simple: plain Astro components and CSS. Don't add React, Tailwind,
  or other frameworks unless asked.
- Links and asset paths must include the base path. Use
  `import.meta.env.BASE_URL` (e.g. `${import.meta.env.BASE_URL}favicon.svg`)
  instead of hard-coding `/`.
- Photos: put them in `src/assets/` and render with Astro's `<Image />`
  (from `astro:assets`) so they get resized and compressed. Never commit huge
  raw camera files.
- Run `npm run build` before pushing; if it fails, the site won't deploy.
- If a custom domain is added: set `site` to the domain in `astro.config.mjs`
  and remove `base`.
