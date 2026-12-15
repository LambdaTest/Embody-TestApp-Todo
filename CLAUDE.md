# Repo guide for Claude

A React + Vite to-do app, deployed to GitHub Pages at
`https://lambdatest.github.io/Embody-TestApp-Todo/`. It is the test target for
the Playwright suite in `LambdaTest/Embody-Playwright-Sample`, which points at
that URL by default.

## Layout

- `src/App.jsx` — the Tasks view and a small History-API router (`/` and
  `/Forms`). State lives in `sessionStorage` under `sample-todo-items`.
- `src/Forms.jsx` — the Forms view. State lives under `sample-form-entries`.
- `vite.config.js` sets `base: '/Embody-TestApp-Todo/'` for GitHub Pages —
  don't drop that or every asset 404s in prod. It also copies the built
  `index.html` to `404.html` so deep links like `/Forms` boot the app.

## Commands

```bash
npm run dev | npm run build | npm run preview
```

## Keep the tests in step

The tests in `Embody-Playwright-Sample` rely on the visible text, labels,
roles and storage keys in `src/`. If you change any of them, update the tests
too.

## Deploy

Pushes to `main` trigger `.github/workflows/deploy.yml`, which runs `npm ci &&
npm run build` on Node 20 and ships `dist/` to GitHub Pages. Pages must be set
to "GitHub Actions" as its source in the repo settings.
