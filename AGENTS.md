# AGENTS.md

Guide for coding agents working on this WordPress theme. Read it before changing code.

## What this is

A WordPress starter theme: PHP 8 templates, Tailwind CSS 3, Alpine.js 3 (from CDN), esbuild, BerlinDB for custom
tables, Composer PSR-4 autoloading (`StarterTheme\` → `inc/`). Full overview: [README.md](README.md).

## Layout

- Templates: `index.php`, `page.php`, `single.php`, `archive.php`, `search.php`, `404.php`, `header.php`,
  `footer.php`, `template-parts/`
- Theme setup and enqueues: `functions.php`; module loader: `inc/bootstrap.php`
- Modules: `inc/Module/<Name>/` (example: `inc/Module/ActionLog/`); shared REST base: `inc/Shared/BaseController.php`
- JS: `js/main.js` (entry), `js/theme-api.js` (REST helpers), `js/smooth-nav-pjax.js`, `js/navigation.js`
- CSS: `src/input.css` → `assets/tailwind.css`; JS bundle → `assets/app.min.js` (both built, do not edit by hand)

## Commands

```bash
composer install --optimize-autoloader   # PHP deps + autoloader
npm install && npm run build             # Tailwind + esbuild; run after every CSS/JS/template class change
```

## Rules

- Keep the prefixes: text domain `starter-theme`, functions `starter_theme_`, namespace `StarterTheme`, constants
  `STARTER_`, REST namespace `starter/v1`, JS object `starterData`, ids and keys `starter-`. A fork renames them all
  at once with the search & replace table in the README, so never mix in a new prefix.
- One pattern per feature: `Db/` (Table, Schema, Query, Row) → `<Name>Service` (logic) → `<Name>Controller`
  extending `BaseController` (REST) → `<Name>Module::init()` registered in `inc/bootstrap.php`.
- Escape output (`esc_html`, `esc_attr`, `esc_url`, `wp_kses_post`), sanitize input, and check nonces and
  capabilities in every REST route (use the `BaseController` helpers).
- Translatable strings use the `starter-theme` text domain.
- Log meaningful user actions with `ActionLogService::log()`.
- Tailwind classes must be complete strings in PHP/JS so the build finds them. Dark mode uses the `dark:` class
  strategy.
- Alpine stores: `js/alpine-<name>.js`, REST calls through `theme-api.js`, imported in `js/main.js`.
- Required pages are registered in `inc/theme-page-setup.php` → `starter_theme_required_pages()`.

## Done means

`npm run build` succeeds, PHP has no syntax errors (`php -l` on changed files), and the page works with dark mode
on and off.
