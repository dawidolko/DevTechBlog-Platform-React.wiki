# Deployment

The site is deployed to GitHub Pages at **https://devtechblog.dawidolko.pl** (custom domain from the root [`CNAME`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/CNAME) and [`public/CNAME`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/public/CNAME), which CRA copies into `build/`).

## Workflow: `deploy.yml` (Deploy to GitHub Pages)

- **Triggers:** push to `main`, `workflow_dispatch`
- **Node:** 22
- **Job `build`:** `npm ci`, `npm run build` (CRA build plus prerender with the Chrome installed on the runner), upload `build` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5`
- **Concurrency:** group `pages` with `cancel-in-progress: true`, so a newer push cancels a running deploy

The repository's Pages source must be set to **GitHub Actions** (Settings > Pages > Source).

## Environment variables

| Name | Purpose |
| --- | --- |
| `INLINE_RUNTIME_CHUNK` | Set to `false` in the build script so CRA does not inline its runtime script |
| `GENERATE_SOURCEMAP` | Set to `false` in the build script so no source maps are published |
| `CHROME_PATH` | Optional path to the Chrome binary used by `scripts/prerender.mjs`; without it the installed Chrome is used |

No secrets are used.
