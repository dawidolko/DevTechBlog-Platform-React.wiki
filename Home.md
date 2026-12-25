# DevPulse (DevTechBlog)

![DevPulse (DevTechBlog): a picture of the project above a band with its logo, its name and devtechblog.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/DevTechBlog-Platform-React/images/banner.jpg)

DevPulse is a developer tech blog built as a single-page React application with TypeScript, Ant Design and styled-components. It presents engineering articles in categories such as React, TypeScript, Node.js, DevOps, System Design, AI & ML, Web Performance and Career.

Blog posts, authors and categories are typed TypeScript modules in `src/data/`, separate from the presentational components. After the Create React App build, a prerender step writes static HTML for every route so crawlers get the title, description and content in the first response.

**Live site:** https://devtechblog.dawidolko.pl

## Features

- Post cards grouped by category, with excerpt, tags, author, date and read time
- Post detail pages at `/post/:id`
- Eight typed categories, each with its own colour and icon
- Lazy-loaded pages with `React.lazy` and React Router v5
- Reveal-on-scroll animations (React Awesome Reveal)
- Contact form with client-side validation through a custom `useForm` hook
- Privacy Policy (`/privacy`) and Editorial Guidelines (`/guidelines`) pages, and a 404 page
- i18next with English translations
- Responsive layout with a mobile menu, web app manifest, service worker, an accessibility panel, self-hosted DM Sans font

![DevPulse home page with hero section and navigation](https://raw.githubusercontent.com/dawidolko/DevTechBlog-Platform-React/main/docs/screenshots/home.webp)

## Tech stack

- React 18.2, TypeScript 4.9
- Create React App (`react-scripts` 5)
- Ant Design 4.24, styled-components 5.3
- React Router DOM 5.3 (`BrowserRouter`)
- React Awesome Reveal 3.8
- i18next, react-i18next, i18next-browser-languagedetector
- `playwright-core` for the prerender step
- GitHub Actions and GitHub Pages

## Credits

Third-party material (the DM Sans font, SIL OFL 1.1) is listed in [CREDITS.md](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/CREDITS.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
