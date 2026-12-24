# Architecture

A static site built with Vite and React. Articles are data; components only present them. The same code draws a page during development and during the build, and a small client script takes the page over in the browser.

## Folder structure

```text
public/              fonts/, og/ (share pictures), a11y/, support/, icons, manifest.json, sw.js, pwa.js, CNAME
scripts/
  prerender.mjs      writes every page as HTML, plus the search index, feed, sitemap.xml, robots.txt and llms.txt
  serve.mjs          serves build/ the way GitHub Pages does
  check-export.mjs   reads the built pages and fails when one breaks a rule
  check-browser.mjs  clicks through the built site in a local Chrome, with axe
  render-images.mjs  draws share pictures, icons and screenshots
  fonts.py           makes the font subsets
src/
  client.tsx         entry point in the browser
  App.tsx            header, page, footer
  data/              posts.ts, topics.ts, paths.ts, types.ts, articles/*.md
  lib/               logic without a page: pulse line, search, list, store, addresses
  server/            used only during the build: Markdown, page list, titles, structured data
  pages/             HomePage, ArticlePage, ListPages, TextPages
  components/        header, footer, cards, pulse, search dialog; controls are in components/ui
  styles/            plain CSS with variables for both themes
tests/               content rules, logic, and the runner of the article examples
```

## Build flow

`npm run build` runs three steps: the client build, a second build of `src/server/index.ts` for Node.js, and the prerender script.

```mermaid
flowchart LR
  D[src/data<br>lists and Markdown] --> S[src/server<br>content and page list]
  C[src/pages<br>src/components] --> S
  S -->|vite build --ssr| R[.ssr/index.js]
  C -->|vite build| B[build/assets<br>script and styles]
  R --> P[scripts/prerender.mjs]
  B --> P
  P --> O[build/<br>HTML, search-index.json, rss.xml,<br>sitemap.xml, robots.txt, llms.txt]
  O --> G[GitHub Pages]
```

No browser is needed for the build.

## Addresses

| Address | Page |
| --- | --- |
| `/` | Home |
| `/articles/` | List of articles |
| `/post/<id>/` | One article |
| `/topics/`, `/topics/<id>/` | Topics |
| `/reading-paths/` | Reading paths |
| `/about/`, `/guidelines/`, `/privacy/` | Text pages |
| `/rss.xml` | Feed with full text |

They are defined in [`src/lib/site.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/src/lib/site.ts). The list of pages with titles, descriptions and structured data is in [`src/server/index.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/src/server/index.ts).

## In the browser

- The theme and the articles marked as read are kept in local storage (`devpulse.theme`, `devpulse.read`). They are not sent anywhere.
- Search works in the browser on `search-index.json`, which is written during the build.
- A Content-Security-Policy in every page allows files, scripts and requests from the site itself only.
- The service worker fetches pages from the network first and uses its cache when there is no connection.
