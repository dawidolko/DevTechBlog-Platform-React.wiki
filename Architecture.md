# Architecture

A Create React App single-page application. Content lives in typed data modules and JSON files; components only present it. A post-build script renders each route in headless Chrome and saves static HTML.

## Folder structure

```text
public/              index.html, manifest.json, sw.js, pwa.js, CNAME, robots.txt, llms.txt, fonts/, a11y/
scripts/
  routes.mjs         route table for the prerender step (reads src/routes-meta.json)
  prerender.mjs      renders each route into build/<route>/index.html, writes build/404.html and build/sitemap.xml
src/
  index.tsx          entry point, BrowserRouter
  router/
    config.ts        routes: /, /post/:id, /privacy, /guidelines
    index.tsx        lazy-loaded pages with Suspense, NotFound fallback
  data/              posts.ts, authors.ts, categories.ts, types.ts
  content/           JSON for page sections (Intro, About, Mission, Contact, ...)
  pages/             Home, Post, Privacy, Guidelines, NotFound
  components/        Header, Footer, BlogCard, BlogSection, Block, ContentBlock, MiddleBlock, ContactForm
  common/            Button, Input, TextArea, Container, SvgIcon, ScrollToTop, form hook and validation rules
  locales/en/        translation.json
  translation.ts     i18next setup
  routes-meta.json   title and description per route
  styles/            global styles
```

## Build flow

```mermaid
flowchart LR
  D[src/data/*.ts<br>src/content/*.json] --> A[React app]
  A --> B[react-scripts build<br>build/index.html shell]
  B --> P[scripts/prerender.mjs<br>headless Chrome]
  M[src/routes-meta.json] --> P
  P --> O[build/route/index.html<br>404.html, sitemap.xml]
  O --> G[GitHub Pages]
```
