# Getting Started

## Prerequisites

- Node.js (CI uses Node 22)
- npm
- Google Chrome installed locally, or a browser path in `CHROME_PATH`, for `npm run build` (the prerender step drives Chrome through `playwright-core`)

## Clone and install

```bash
git clone https://github.com/dawidolko/DevTechBlog-Platform-React.git
cd DevTechBlog-Platform-React
npm install
```

## Run

```bash
npm start        # react-scripts start, http://localhost:3000
```

## Build

```bash
npm run build    # react-scripts build (INLINE_RUNTIME_CHUNK=false, GENERATE_SOURCEMAP=false), then scripts/prerender.mjs
```

Output goes to `build/`.

## Test

```bash
npm test         # react-scripts test (Jest)
```

The repository currently contains no test files.

## Add a post

Add an entry to the `blogPosts` array in `src/data/posts.ts`. Authors live in `src/data/authors.ts`, categories in `src/data/categories.ts`, and the interfaces in `src/data/types.ts`. Add the post's path, title and description to `src/routes-meta.json` too, so the prerender step writes a static page for it.

![DevPulse blog section showing post cards grouped by category](https://raw.githubusercontent.com/dawidolko/DevTechBlog-Platform-React/main/docs/screenshots/blog.webp)
