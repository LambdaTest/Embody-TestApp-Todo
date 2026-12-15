# Embody TestApp: To-Do

A small React + Vite to-do app, used as the test target for the TestMu Embody Playwright sample. It is published with GitHub Pages at https://lambdatest.github.io/Embody-TestApp-Todo/.

The Playwright tests for this app live in [LambdaTest/Embody-Playwright-Sample](https://github.com/LambdaTest/Embody-Playwright-Sample).

## What the app does

| View | Features |
|---|---|
| Tasks | Add a task with an optional due date, complete it, edit it with a double-click, delete it with a 5-second Undo, filter All / Active / Completed, mark all, clear completed. Past due dates are flagged as overdue. |
| Forms (`/Forms`) | Save a form (name, age, city, email) with validation, then view, edit and delete it. |

Data is kept in `sessionStorage` (`sample-todo-items`, `sample-form-entries`), so it survives a reload but not a new tab.

## Stack

- **App:** React 18 and Vite 5. `src/App.jsx` holds the Tasks view and the small History-API router; `src/Forms.jsx` holds the Forms view.
- **Deploy:** GitHub Actions builds the app and publishes `dist/` to GitHub Pages on every push to `main` (`.github/workflows/deploy.yml`).

## Running the app

```bash
npm install
npm run dev        # Vite dev server
npm run build      # static build to dist/
npm run preview    # serve the build at http://localhost:4173/Embody-TestApp-Todo/
```

`vite.config.js` sets `base: '/Embody-TestApp-Todo/'` so the GitHub Pages URLs resolve. The build also copies `index.html` to `404.html`, so deep links such as `/Embody-TestApp-Todo/Forms` load the app.

## Changing the app

The tests find elements by their visible text, labels and roles, and read the storage keys above. When you change those, update the tests in [Embody-Playwright-Sample](https://github.com/LambdaTest/Embody-Playwright-Sample) in the same go.

Ideas for features that would let the tests cover more of Playwright are in [New-features.html](New-features.html).

## Known issues

On a phone-width screen (412 px) the page is about 565 px wide, so the browser zooms out and the date box covers the Add button. The tests mark these two checks as expected failures until the layout is fixed.
