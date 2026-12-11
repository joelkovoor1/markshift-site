---
title: Move from Render Markdown
permalink: /docs/converting/
---

# Move from Render Markdown

Render Markdown is a Connect app, and Atlassian ends support for Connect apps. Markshift replaces each Render Markdown macro with its own Markdown macro, holding the same Markdown, as a normal new version of the page. You can convert while Render Markdown is still installed, and you don't need it installed at all.

Open **Settings (⚙)** and choose **Markshift** under **Apps** in the sidebar. You need to be a Confluence administrator, and Markshift works as you: it finds only pages you can see and changes only pages you can edit.

## 1. Scan

Choose a scan and click **Scan**:

- **Quick scan** uses Confluence search to find pages and blog posts with the macro. It is fast and covers every space you can see.
- **Deep scan of one space** reads every page and blog post in the space you name. Use it if the quick scan seems to miss pages, for example right after a large import, before Confluence has indexed it.

Enter a space key to limit either scan to one space.

## 2. Check the dry run

Nothing changes until you click **Convert**. The dry run lists every page with the old macro:

| Status | Meaning |
|---|---|
| **Ready** | Every macro on the page converts |
| **Partly** | Some macros convert; the others are left for you (see the notes) |
| **By hand** | Nothing on the page can be converted automatically |

**What will differ** explains anything worth checking, macro by macro. Click **Preview** to see each macro's Markdown and how Markshift will show it.

Markshift leaves these alone and flags them for a person:

- a macro whose content is rich text instead of plain Markdown;
- a macro longer than 200,000 characters.

Some places change shape, because Markshift's macro is a block of its own:

| Where the old macro was | What happens |
|---|---|
| Inside a line of text | It moves onto its own line, and the paragraph splits around it |
| Inside a heading | It moves to just below the heading |
| Inside a quote | It moves just outside the quote. If the quote has text on both sides of it, the quote splits in two |
| Inside a task | The task holds it as a block. Check the task after converting |
| In a list, table, panel, layout or Expand macro | It stays exactly where it was |

## 3. Convert

Convert one page first with its **Convert** button, open it and check it. Then click **Convert N pages** for the rest. Markshift converts a few pages at a time and shows progress.

Each converted page gets one new version with the comment *Markshift: converted N Render Markdown macros*. Like any page edit, this can notify the page's watchers. If someone saves the page at the same moment, Markshift reads it again and retries once. If that also fails, the report says so and you can scan again.

## 4. Check the report

The **Last report** tab lists every page from the last run: converted, skipped or failed, with the reason and a link to the page and its history. Reports are kept for 90 days.

## Undo

Open the page, choose **⋯ › Version history**, and restore the version before Markshift's. Everything comes back exactly as it was, including the old macro.

## What renders differently

- Raw HTML shows as text. Markshift never runs scripts or embeds HTML.
- Images show as links to the image, because Markshift loads nothing from outside Atlassian.
- Code blocks use Confluence's highlighting colors instead of the old highlight style.
- Links work for web addresses, e-mail addresses, anchors and paths on your site. Other link types show as text.
