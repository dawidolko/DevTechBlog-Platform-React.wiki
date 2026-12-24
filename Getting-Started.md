# Getting Started

## Prerequisites

- Node.js 22.18 or newer (`engines` in `package.json`); the workflow uses Node.js 24
- npm

A browser is needed only for `npm run test:browser` and `npm run images`.

## Clone and install

```bash
git clone https://github.com/dawidolko/DevTechBlog-Platform-React.git
cd DevTechBlog-Platform-React
npm install
```

## Run

```bash
npm run dev      # Vite, http://localhost:5173
```

Pages are drawn on every request by the same code that writes the files of the release.

## Build

```bash
npm run build    # client build, server build, then scripts/prerender.mjs
npm run preview  # serves build/ on http://localhost:4173
```

Output goes to `build/`.

## Test

| Command | What it does |
| --- | --- |
| `npm run typecheck` | Types, `tsc --noEmit` |
| `npm run lint` | ESLint for `src`, `scripts` and `tests` |
| `npm test` | Content rules, logic and the examples of the articles, with the test runner of Node.js |
| `npm run test:export` | Reads the built pages in `build/`: titles, links, headings, structured data, sitemap |
| `npm run verify` | Types, lint, tests, build and the check of the built pages, in this order |
| `npm run test:browser` | Clicks through the built site and runs axe |
| `npm run images` | Draws the share pictures, icons and screenshots again |

Run `npm run verify` before a pull request. The workflow runs the same command.

## Tools for the browser checks and pictures

`test:browser` and `images` read their tools from the environment, because the site itself does not depend on them:

| Name | Value |
| --- | --- |
| `PLAYWRIGHT` | Path to `playwright-core/index.mjs` |
| `CHROME` | Path to a Chrome or Chromium binary |
| `AXE` | Path to `axe.min.js`, for `test:browser` |
| `PYTHON` | Python with Pillow, for `images` |

Both work on the built site, so run `npm run build` first.

## Add an article

See [[Writing an Article|Writing-an-Article]].
