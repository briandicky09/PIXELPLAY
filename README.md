<div align="center">

<img src="react/src/assets/logo-icon.png" alt="PixelPlay Logo" width="96" />

<h3>PixelPlay — Marketplace Game Digital PC &amp; Konsol</h3>

[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-5.4_%2F_8.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)

<p>
  <a href="#fitur-utama">Fitur Utama</a> •
  <a href="#arsitektur-proyek">Arsitektur</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#cara-menjalankan">Cara Menjalankan</a> •
  <a href="#dokumentasi">Dokumentasi</a>
</p>

</div>

---

## Tentang PixelPlay

**PixelPlay** adalah proyek marketplace game digital (PC &amp; konsol) dengan tiga modul terpisah yang dikembangkan secara bertahap: halaman landing statis (`tailwind/`), storefront katalog interaktif (`react/`), serta backend panel admin &amp; REST API (`laravel/`).

---

## Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Landing Page &amp; Storefront (<code>tailwind/</code> &amp; <code>react/</code>)</h3>
      <ul>
        <li><b>Marketing Landing Page</b>: Hero game, alasan memilih PixelPlay, pilihan genre, daftar game unggulan &amp; terbaru berbasis Vite + Tailwind CSS v4.</li>
        <li><b>Katalog Game Interaktif</b>: Pencarian &amp; filter berdasarkan genre/platform, halaman detail tiap game, animasi Framer Motion, serta keranjang belanja lokal.</li>
        <li><b>Vercel-Ready SPA</b>: Storefront React sudah dikonfigurasi dengan <code>tsc --noEmit</code> typecheck dan siap deploy statis.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Backend Admin &amp; REST API (<code>laravel/</code>)</h3>
      <ul>
        <li><b>Panel Admin Terautentikasi</b>: Dashboard &amp; CRUD lengkap untuk Game, Kategori, dan Platform (dilindungi middleware admin &amp; FormRequest validation).</li>
        <li><b>REST API Publik</b>: Endpoint <code>/api/games</code>, <code>/api/categories</code>, dan <code>/api/platforms</code> memakai Laravel API Resources.</li>
        <li><b>Seeder &amp; Media Cover</b>: Seeder awal untuk Admin, Kategori, Platform, &amp; Game beserta penyimpanan gambar cover (<code>CoverImageStore</code>).</li>
      </ul>
    </td>
  </tr>
</table>

---

## Arsitektur Proyek

```mermaid
flowchart LR
    A["tailwind/\nLanding Page Marketing"] -.-> B["react/\nStorefront Katalog & Keranjang"]
    B -.->|"Target Integrasi API"| C["laravel/\nREST API /api/games & Admin Panel"]
    C --> D["MySQL / SQLite\nGames · Categories · Platforms"]
```

---

## Tech Stack

| Modul | Teknologi |
| :--- | :--- |
| **`tailwind/` (Landing)** | Vite `^8.2` • Tailwind CSS `^4.3` • Vanilla JavaScript • HTML5 |
| **`react/` (Storefront)** | React `18.3` • TypeScript `^5.7` • React Router `v6` • Tailwind CSS `^4.2` • Framer Motion `^12.4` • Vite `5.4` |
| **`laravel/` (Backend)** | Laravel `^12.0` • PHP `^8.2` • MySQL / SQLite • PHPUnit `^11.5` • Laravel Pint |

<details>
<summary><b>Struktur Direktori Monorepo</b></summary>

```text
PIXELPLAY/
├── tailwind/                    # Landing page statis Vite + Tailwind v4
├── react/                       # Storefront katalog game React 18 + TS + Framer Motion
├── laravel/                     # Backend Laravel 12: Admin CRUD, API Resources, Seeders & PHPUnit
└── LICENSE                      # MIT License
```

</details>

---

## Cara Menjalankan

### 1. Landing Page (`tailwind/`)
```powershell
cd tailwind
npm install
npm run dev
```

### 2. Storefront (`react/`)
```powershell
cd react
npm install
npm run dev        # atau: npm run typecheck && npm run build
```

### 3. Backend &amp; Admin (`laravel/`)
```powershell
cd laravel
composer install
composer setup     # salin .env, key:generate, dan migrate:fresh --seed
php artisan serve
```

---

## Dokumentasi

- [react/README.md](react/README.md) — Panduan &amp; detail teknis aplikasi Storefront React.
- [tailwind/README.md](tailwind/README.md) — Panduan halaman landing marketing Tailwind.

<div align="center">
  <br />
  <img src="react/src/assets/logo-icon.png" alt="PixelPlay Icon" width="40" />
  <br />
  <sub>Built with React, Tailwind CSS &amp; Laravel 12 — PixelPlay Digital Game Marketplace</sub>
</div>
