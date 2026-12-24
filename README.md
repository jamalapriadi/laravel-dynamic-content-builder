# Laravel Dynamic Content Builder

[![CI](https://github.com/jamalapriadi/laravel-dynamic-content-builder/actions/workflows/ci.yml/badge.svg)](https://github.com/jamalapriadi/laravel-dynamic-content-builder/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/jamalapriadi/laravel-dynamic-content-builder?style=flat-square)](https://github.com/jamalapriadi/laravel-dynamic-content-builder/releases)
![PHP](https://img.shields.io/badge/PHP-%5E8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-3-9553E9?style=flat-square&logo=inertia&logoColor=white)
![React](https://img.shields.io/badge/React-Inertia_UI-61DAFB?style=flat-square&logo=react&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

Reusable **Dynamic Content Builder** package for Laravel projects powered by **Inertia.js** and **React** — enabling custom content types, dynamic custom fields, dashboard CRUD, and ready-to-use JSON REST APIs out of the box.

---

## Requirements

- PHP `^8.3`
- Laravel `^13.0`
- Inertia.js (`inertiajs/inertia-laravel` `^3.0`) + React

---

## Installation

```bash
composer require jamalapriadi/laravel-dynamic-content-builder
php artisan dynamic-content-builder:install
php artisan migrate
php artisan storage:link
```

### Published Assets

The install command publishes:

- `config/dynamic-content-builder.php`
- Package database migrations
- Inertia React starter assets to `resources/js`

> **Fresh Laravel installer notes:** This package ships with self-contained publishable Inertia React assets, so a fresh Laravel installation does not require app-specific UI components or external media modules before using the builder.

---

## Default Routes

### Dashboard Routes

| Feature | Route |
| :--- | :--- |
| Content Types | `/dashboard/content-types` |
| Custom Fields | `/dashboard/custom-fields` |
| Dynamic Entries | `/dashboard/content/{content_type_slug}` |

### Headless JSON API Routes

| Resource | Endpoint |
| :--- | :--- |
| Content Types | `/api/v1/content-types` |
| Dynamic Entries | `/api/v1/content/{content_type_slug}` |

---

## Related Ecosystem

- [laravel-cms-starter-pack](https://github.com/jamalapriadi/laravel-cms-starter-pack) — Full Laravel 13 CMS Starter Pack with block-based page builder
- [laravel-inertia-block-editor](https://github.com/jamalapriadi/laravel-inertia-block-editor) — Reusable nested block editor package for Laravel + Inertia + React
- [astro-block-cms](https://github.com/jamalapriadi/astro-block-cms) — Astro integration & JSON block renderer for headless CMS APIs

---

## License

This package is open-sourced under the [MIT License](LICENSE).
