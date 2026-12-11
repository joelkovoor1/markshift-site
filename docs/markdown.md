---
title: Supported Markdown
permalink: /docs/markdown/
---

# Supported Markdown

Markshift reads **CommonMark** plus the GitHub-style extras people use most: tables, task lists, strikethrough and automatic links. The result is drawn by Atlassian's own renderer, so it looks like the rest of the page.

| You write | You get |
|---|---|
| `# Heading` to `###### Heading` | Headings, levels 1 to 6 |
| `*italic*`, `**bold**`, `~~struck~~`, `` `code` `` | Italic, bold, strikethrough and inline code |
| `[text](https://example.com)` | A link |
| `https://example.com`, `team@example.com` | Automatic links. File names such as `README.md` stay text |
| `- item` or `1. item` | Bullet and numbered lists, including nested lists. A numbered list keeps its first number |
| `- [ ] to do` and `- [x] done` | A Confluence task list |
| `> quote` | A quote |
| ` ```python ` … ` ``` ` | A code block with highlighting for the language |
| `---` | A horizontal rule |
| A GitHub-style table, with `:--`, `:-:` or `--:` in the divider row | A table with left, centred or right-aligned columns |

## Limits

- **HTML** shows as text. Tags such as `<b>` or `<script>` appear exactly as typed.
- **Images** (`![alt](url)`) show as a link to the image, because Markshift loads nothing from outside Atlassian.
- **Links** keep web addresses (`http`, `https`), e-mail (`mailto`), anchors (`#section`) and paths on your site (`/wiki/...`). Other kinds, such as `javascript:` or `data:`, show as text.
- **Confluence's structure rules apply.** Inside lists and quotes, some content becomes simpler: a heading becomes bold text, a table becomes one line per row, a task list becomes a normal list, a quote inside a list becomes plain text, and a rule is left out.
- **Code highlighting** uses Confluence's colors. Common short names work, such as `js`, `ts`, `py`, `sh` and `yml`.
- **Size.** A macro shows the first 200,000 characters and says so if there is more. Split very long documents across several macros.
