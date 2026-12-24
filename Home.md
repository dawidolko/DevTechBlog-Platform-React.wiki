# DevPulse (DevTechBlog)

DevPulse is a developer blog with practical articles on React, TypeScript, Node.js, DevOps, system design, AI, web performance and work in a team. Each article is drawn as a pulse line made from its own text: a beat is a section, a taller beat is a longer section, a dip is a code example. The same line leads through the home page, shows the progress of reading and works as contents.

Articles are Markdown files in `src/data/articles/`. The build writes every page as finished HTML, so a text can be read without scripts. There is no server, no account and no tracker.

**Live site:** https://devtechblog.dawidolko.pl

**Version described here:** 2.0.0, see the [changelog](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/CHANGELOG.md).

## Features

- Twelve articles, eight topics with terms worth knowing, five reading paths
- Pulse line of every article, computed in [`src/lib/pulse.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/src/lib/pulse.ts)
- Search over titles, headings and full text, opened with `/` or Ctrl+K, with other spellings such as `k8s` and `ts`
- Examples marked "Checked": type-checked, run and compared with the printed output by the tests
- Reading time, contents, copy buttons, related articles, marks for read articles, an RSS feed with full text
- A list of articles with filters and order kept in the address
- Light and dark theme, an accessibility panel, web app manifest and service worker

## Tech stack

From [`package.json`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/package.json):

| Area | Packages |
| --- | --- |
| In the browser | React 19 (`react`, `react-dom`) |
| Build | Vite 8, `@vitejs/plugin-react`, TypeScript 5.9 |
| Articles, during the build only | `marked` for Markdown, `shiki` for code colours |
| Checks | ESLint 10, `typescript-eslint`, `eslint-plugin-react-hooks`, the test runner of Node.js |
| Styles | Plain CSS with variables, no library |
| Hosting | GitHub Actions and GitHub Pages |

## Credits

Fonts, icons and packages from other people are listed with their licences in [CREDITS.md](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/CREDITS.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Writing an Article|Writing-an-Article]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
