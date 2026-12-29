# Laravel en Español

A Spanish-language technical site about the Laravel PHP framework: a blog, a structured course, and a learning roadmap. Built with [Astro](https://astro.build) as a static site.

**Author:** Izan Rubio Cerezo, junior full-stack developer

The site content is written in Spanish for PHP developers who work with Laravel. This repository is the source for that site.

## What this project is

**Laravel en Español** covers Laravel 13 and the surrounding PHP ecosystem. It is aimed at Spanish-speaking developers who want tutorials, error write-ups, and concept guides in their own language.

The site has three main surfaces:

- **Blog** — standalone articles on installation, common errors, framework concepts, comparisons, and production practices.
- **Course** — a free, sequential course from first install through deployment, with a quiz at the end of each lesson and progress stored in the browser.
- **Roadmap** — a visual path from PHP basics to advanced Laravel, with progress tracking in the browser.

Supporting pages include a home page, an about page, an RSS feed, and a sitemap.

## Content stats

Counts below come from the files in this repository.

| Surface | Count |
| --- | --- |
| Blog articles | **197** Markdown files in `mi-blog-laravel/src/content/blog/` |
| Article body text | about 247,000 words |
| Unique article tags | 237 |
| Course modules | **5** |
| Course lessons | **29** Markdown files in `mi-blog-laravel/src/content/curso/` |
| Quiz questions | 87 (3 per lesson) |
| Course body text | about 28,000 words |
| Roadmap levels | 5 |
| Roadmap topics | 34 |

Every article includes `title`, `description`, `pubDate`, and `tags` in frontmatter. Publication dates in the collection run from 2024-01-15 to 2026-09-14. The repository itself was started in April 2026.

## Tech stack

The runnable app is a static Astro site. Laravel is the subject of the writing.

| Layer | Choice |
| --- | --- |
| Framework | Astro 6 (`astro` ^6.1.5) |
| Language | TypeScript (strict) and Astro components |
| Content | Astro Content Collections with the glob loader; Markdown articles and lessons |
| Schema | Zod via `astro/zod` |
| Styling | Tailwind CSS 4 through `@tailwindcss/vite`, plus custom CSS |
| Integrations | `@astrojs/mdx`, `@astrojs/rss`, `@astrojs/sitemap` |
| Images | Sharp |
| Runtime | Node.js `>=22.12.0` |
| Package manager | npm (`package-lock.json`) |

Notable implementation details:

- Static routes for every article (`/blog/[slug]/`) and every lesson (`/curso/[modulo]/[leccion]/`).
- Client-side search on the blog index.
- JSON-LD, canonical URLs, Open Graph tags, RSS, and sitemap.
- Course quizzes and roadmap progress persisted in `localStorage`.
- Trailing slashes enabled in Astro config.

## Where the project lives

The Astro app lives in the **`mi-blog-laravel/`** subdirectory.

```text
.
├── README.md                 ← this file
└── mi-blog-laravel/          ← Astro project (run commands here)
    ├── astro.config.mjs
    ├── package.json
    ├── public/
    └── src/
        ├── content/blog/     ← 197 articles
        ├── content/curso/    ← 5 modules, 29 lessons
        ├── pages/
        ├── components/
        ├── layouts/
        └── data/             ← course outline and roadmap
```

The git repository was created first, with only a root `README.md`. The Astro blog starter was then generated as a nested project named `mi-blog-laravel`. That nested folder is still the application root: `package.json`, Astro config, and `src/` all live there. The leftover `mi-blog-laravel/README.md` is the default Astro starter text.

## Run and build locally

Requirements: Node.js 22.12 or newer, and npm.

```bash
git clone https://github.com/izanrubio/Mi-Blog-Laravel.git
cd Mi-Blog-Laravel/mi-blog-laravel
npm install
npm run dev
```

The dev server defaults to [http://localhost:4321](http://localhost:4321).

| Command | What it does |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start the local dev server |
| `npm run build` | Build the static site into `dist/` |
| `npm run preview` | Serve the production build locally |

All of those commands must be run from `mi-blog-laravel/`.

To add an article, create a Markdown file in `mi-blog-laravel/src/content/blog/` with the required frontmatter (`title`, `description`, `pubDate`, `tags`). Lessons live under `mi-blog-laravel/src/content/curso/modulo-N/`.

## Original domain

The site was originally published at **laraveles.es**. That hostname still appears in site config and structured data. View the project by running it locally.

## Resumen en español

**Laravel en Español** es un sitio estático hecho con Astro: 197 artículos, un curso de 5 módulos y 29 lecciones, y un roadmap de 34 temas, todo en español y orientado a Laravel 13. El código de la aplicación está en la carpeta `mi-blog-laravel/`. Para ejecutarlo en local: entra en esa carpeta, ejecuta `npm install` y `npm run dev`. El dominio original fue laraveles.es.

## Author

Izan Rubio Cerezo  
Junior full-stack developer  
GitHub: [izanrubio](https://github.com/izanrubio)
