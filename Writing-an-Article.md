# Writing an Article

An article is one entry in [`src/data/posts.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/src/data/posts.ts) and one Markdown file in [`src/data/articles/`](https://github.com/dawidolko/DevTechBlog-Platform-React/tree/main/src/data/articles) with the same id. No component has to change. What an article has to meet as a text is described in the [editorial guidelines](https://devtechblog.dawidolko.pl/guidelines/).

## Steps

1. Add an entry to `src/data/posts.ts`. The newest article comes first.
2. Write `src/data/articles/<id>.md`. Start with the text; the title comes from the entry.
3. Add the id to one path in [`src/data/paths.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/src/data/paths.ts).
4. Run `npm run build`, then `npm run images og` for the share picture (see [[Getting Started|Getting-Started]] for the tools it needs).
5. Run `npm run verify`.

Reading time, contents, the pulse line, search, the feed and the sitemap follow from the text.

## Fields of the entry

| Field | Meaning |
| --- | --- |
| `id` | Part of the address `/post/<id>/` and the file name. It never changes after publishing |
| `title` | Heading of the article |
| `seoTitle` | Title for search results, at most 60 characters |
| `description` | Description for search results, 90 to 155 characters |
| `excerpt` | Text for the lists and the feed |
| `topic` | One of the eight topics |
| `also` | Other topics that list the article too, without the main one |
| `tags` | Words for search, the feed and structured data |
| `date`, `updated` | Days as `YYYY-MM-DD`; `updated` is not earlier than `date` |

## Rules checked by the tests

[`tests/content.test.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/tests/content.test.ts) fails when an article breaks one of these:

- at least 550 words, and 5 to 11 sections with different names; a section starts with `##`, and "Sources" is not counted
- a section `## Common questions` with at least three `###` questions, each with an answer longer than 40 characters
- a section `## Sources`
- no long dashes
- the article belongs to exactly one reading path

The questions are also published as `FAQPage` structured data.

## Code blocks

The first line of a block takes a language, an optional title and the word `run`. These languages are coloured: `ts`, `tsx`, `bash`, `dockerfile`, `yaml`, `json`, `sql`, `nginx`, `python` and `markdown`.

## Checked examples

A block with `run` gets the label "Checked" on the page. The block right after it has to be the output:

````markdown
```ts title="sum.ts" run
const sum = (a: number, b: number) => a + b;
console.log(sum(2, 3));
```

```text title="Output"
5
```
````

During `npm test`, [`tests/examples.test.ts`](https://github.com/dawidolko/DevTechBlog-Platform-React/blob/main/tests/examples.test.ts) does this with every such block:

1. It takes the code out of the Markdown file and writes it to a temporary folder.
2. TypeScript checks the types in strict mode and translates the file to JavaScript.
3. Node.js runs the result.
4. The printed text is compared with the output in the article.

A type error, a missing output or a different text fails the test. `npm run verify` then stops, so the workflow does not publish the site.

The example runs outside the repository, so it can use the built-in modules of Node.js but no npm packages. A block without `run` is only shown. The articles have 14 checked examples in version 2.0.0.
