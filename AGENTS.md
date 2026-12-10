# Repository guide

This repository contains the English content for the Modern JavaScript Tutorial. Read `README.md` for the content structure and `AUTHORING.md` for authoring conventions.

## Editing tutorial content

- Keep the numbered `N-url` directory convention. The number controls ordering and the slug is used in the tutorial URL.
- Use `index.md` for chapter introductions, `article.md` for lessons, and `task.md` with a corresponding `solution.md` for exercises. Start each file with a level-one heading.
- Use root-relative links for other tutorial pages, such as `[about functions](/function-basics)`. Use `<info:function-basics>` when the link should display the referenced page’s title.
- Preserve the tutorial’s Markdown extensions and follow nearby examples when editing runnable snippets, callouts, or embedded demos. Keep expected outputs and exercise solutions in sync with changes to examples or tasks.

## Checking changes

- Run `git diff --check` and review the changed text, links, and asset paths. Check that newly added files are included when reviewing the changes.
- Run changed examples in their intended environment. Use a browser for examples that depend on the DOM or browser APIs.
- Use the separate `javascript-tutorial/server` repository linked in `README.md` when you need to preview the rendered tutorial locally.
