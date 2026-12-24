# Deployment

The site is deployed to GitHub Pages at **https://devtechblog.dawidolko.pl**. The custom domain is in [`public/CNAME`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/public/CNAME), which the build copies into `build/`.

## Workflow: `deploy.yml` (Deploy to GitHub Pages)

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/.github/workflows/deploy.yml)

- **Triggers:** push to `main`, `pull_request`, `workflow_dispatch`
- **Node:** 24
- **Job `build`:** `npm ci`, then `npm run verify` (types, lint, tests, build, check of the built pages), then upload of `build` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5`
- **Pull requests:** only the checks run; nothing is uploaded or published
- **Concurrency:** one group for each branch or pull request with `cancel-in-progress: true`, so a newer push cancels a running one

When a check fails, the site stays as it was. The browser checks (`npm run test:browser`) are not part of the workflow and are run locally.

The repository's Pages source must be set to **GitHub Actions** (Settings > Pages > Source).

## Environment variables

The build reads no environment variables and the workflow uses no secrets. The variables of the local browser tools are listed in [[Getting Started|Getting-Started]].

## After a release

The service worker fetches pages from the network first, so a new version appears without clearing the cache. To drop all old caches, raise `VERSION` in [`public/sw.js`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/public/sw.js).
