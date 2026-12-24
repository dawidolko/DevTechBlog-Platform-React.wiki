# FAQ

### `npm run build` fails in the prerender step.
`scripts/prerender.mjs` opens the built site in Chrome through `playwright-core`, which does not download a browser. Install Google Chrome or set `CHROME_PATH`.

### `npm run build` fails on Windows.
The script sets `INLINE_RUNTIME_CHUNK=false GENERATE_SOURCEMAP=false` inline, which is POSIX shell syntax. Run it from Git Bash or WSL, or set the two variables separately.

### The README says `HashRouter`. Which router is used?
`src/index.tsx` uses `BrowserRouter`, so URLs are clean paths like `/post/react-server-components-2025/`. The prerender step writes an `index.html` for each route, so those paths work on GitHub Pages.

### How do I add an article?
Add an entry to `blogPosts` in `src/data/posts.ts`. The prerender step only writes HTML for paths listed in `src/routes-meta.json`, so also add the post's path (for example `/post/<id>/`), title and description there; `scripts/routes.mjs` then adds `BlogPosting` structured data for it.

### Does the contact form send messages?
Not as shipped. `src/common/utils/useForm.tsx` validates the fields and then POSTs JSON to `url`, which is an empty string with the comment "Fill in your API URL here". With no endpoint set, the request goes to the current page and the form shows an error notification. Set `url` to your own endpoint to make it work.

### `npm test` finds no tests.
The project has no test files. `react-scripts test` starts Jest in watch mode and reports that no tests were found.

### Which Node version?
No version is pinned in `package.json`. The README says 14 or newer, while CI builds with Node 22; use a current LTS.

### Which languages are available?
Only English: `src/translation.ts` loads `src/locales/en/translation.json` with `lng: "en"`.
