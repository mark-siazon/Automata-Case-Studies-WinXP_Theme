# AGENTS.md

## Scope
- Windows XP themed Automata theory case studies showcase (`mark-siazon/Automata-Case-Studies-WinXP_Theme`, branch `main`, live at `https://acads-case-studies-automata.vercel.app/`).
- Follow root `C:\Codes Local\AGENTS.md` first, then this file.

## Environment / Stack
- Astro `^7.5.2` (`@astrojs/react ^7.1.10`) + React `19.3.1` + Tailwind CSS v4 (`@tailwindcss/vite ^4.3.5`) + GSAP `^3.15.1` + `@vercel/analytics` and `@vercel/speed-insights`, Node `>=26` (CI runs Node `26`), npm (`package-lock.json`).

## Key Commands
- `npm run dev` — start Astro dev server
- `npm run build` — build production site
- `npm run preview` — preview production build
- `npm run astro` — run Astro CLI subcommands
- `node scripts/audit-ci.mjs` — run CI dependency security gate

## Verification & Maintenance Notes
- Run `node scripts/audit-ci.mjs` and `npm run build` after dependency, UI, or content changes and inspect `git status -sb`.
- Preserve security `overrides` (`css-what`, `domutils`, `path-to-regexp`, `sharp`) when regenerating `package-lock.json`, and keep CI running Node `26` with PR concurrency cancellation.

Refreshed 2026-12-25.
