# Contributing to PIXELPLAY

Thank you for contributing to **PIXELPLAY**. This repository contains three subprojects:

- `laravel/` — Laravel 12 backend & REST API
- `react/` — React + Vite frontend
- `tailwind/` — Tailwind CSS landing page

## Local Setup & Checks

### Laravel Backend

```bash
cd laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan test
```

### React Frontend

```bash
cd react
npm ci
npm run build
```

### Tailwind Landing Page

```bash
cd tailwind
npm ci
npm run build
```

## Pull Request Guidelines

- Keep pull requests focused on a single feature or bug fix.
- Verify that the relevant subproject tests or builds pass before opening a PR.
- Do not commit `.env` files, vendor directories, or `node_modules`.
