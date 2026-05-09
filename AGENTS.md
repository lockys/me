# Repository Guidelines

## Project Structure & Module Organization

This is a React portfolio site built with Rsbuild. Application entry points live in `src/main.jsx`, `src/index.jsx`, and `src/Portfolio.jsx`. Reusable UI lives in `src/components/`, with shared styled components in `src/components/styled-comps.jsx` and theme tokens in `src/theme.js`. Static images, badges, sprites, and fonts are stored in `src/assets/`; public files that should be copied as-is live in `public/`. The small Hapi server is in `src/apis/index.js`. Build output is generated in `dist/` and should not be edited by hand.

## Build, Test, and Development Commands

- `npm run dev`: start the Rsbuild development server.
- `npm run build`: create the production build and copy `404.html` and `CNAME` into `dist/`.
- `npm run preview`: preview the production build locally.
- `npm run lint`: run StandardJS lint checks.
- `npm run lint:fix`: format `src/**/*.js` and `src/**/*.jsx` with Prettier.
- `npm run start:server`: run the Hapi API server from `src/apis/index.js`.
- `npm run build:deploy`: build and publish `dist/` with `gh-pages`.

## Coding Style & Naming Conventions

Use React function components and styled-components, following the existing `SC*` prefix for styled wrappers such as `SCHeader`. Component files use PascalCase (`Intro.jsx`, `Navigation.jsx`); utility and data modules use descriptive lower-case names such as `intro-i18n.js`. Prettier is configured for semicolons, single quotes, trailing commas, and a 200-character print width. Keep edits scoped and prefer existing component patterns over new abstractions.

## Testing Guidelines

There is currently no `npm test` script or dedicated test framework. For UI changes, verify with `npm run build` and, when behavior or layout changes, run `npm run dev` or `npm run preview` and inspect the affected desktop and mobile views. Add tests only with a clear framework decision and document the new command in `package.json`.

## Commit & Pull Request Guidelines

Recent history uses concise subject lines, often Conventional Commit-style prefixes such as `feat:` and `chore:`. Use an imperative summary that names the change, for example `feat: add mobile avatar`. Pull requests should include a short description, verification steps, linked issues when relevant, and screenshots for visual changes. Note changes to deployment files such as `CNAME`, `404.html`, `.github/workflows/`, or `rsbuild.config.mjs`.

## Security & Configuration Tips

Do not commit secrets or local `.env` values. Keep deployment domain changes in `CNAME` intentional, and review API changes for cookie, rate-limit, and environment-variable handling.
