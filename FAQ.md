# FAQ

### Do I need Chrome to build the site?
No. Since version 2.0.0 the pages are drawn by React in Node.js. A local Chrome is needed only for `npm run test:browser` and `npm run images`.

### Which Node version?
22.18 or newer, as `engines` in `package.json` says. The tests are TypeScript files that Node.js runs directly. The workflow uses Node.js 24.

### How do I add an article?
Add an entry to `src/data/posts.ts`, a Markdown file with the same id and a place in one reading path. The steps and rules are in [[Writing an Article|Writing-an-Article]].

### `npm run verify` says that a share picture does not exist.
Every page needs its own picture in `public/og/`. Run `npm run build` and then `npm run images og`.

### `npm test` fails with "the article shows no output".
A code block marked with `run` has to be followed by a block ` ```text title="Output" `.

### What does the label "Checked" mean?
The example was type-checked and run by the tests, and it printed exactly the output shown below it. Examples without the label were not run in this way.

### Did the addresses of the old articles change?
No. The nine articles of version 1 keep their addresses `/post/<id>/`, and a test guards them.

### Where is the contact form?
It was removed in version 2.0.0, because it sent nothing. A mistake can be reported with the link at the end of an article, which opens an issue in the repository.

### Who signs the articles?
DevPulse. The four authors of version 1 were invented and are gone.

### Does the site use a router or a CSS library?
No. Every page is its own HTML file and links are ordinary links. The styles are plain CSS in `src/styles/`.

### Which languages are available?
Only English.
