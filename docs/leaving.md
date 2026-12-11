---
title: Leave Markshift
permalink: /docs/leaving/
---

# Leave Markshift

Your content is never locked in. If you stop using Markshift, it can turn its macros into normal Confluence content: the same headings, lists, tables, task lists and code blocks, which you then edit like the rest of the page.

**Do this before you uninstall Markshift.** Without the app, its macros can't show their Markdown.

1. Open **Settings (⚙)** and choose **Markshift** under **Apps** in the sidebar. You need to be a Confluence administrator.
2. Open the **Leave Markshift** tab and click **Scan**. It lists every page and blog post with a Markshift macro that you can see.
3. Check **What will differ**, and click **Preview** to see a page's new content. Nothing changes yet.
4. Convert one page first and check it. Then convert the rest.
5. When a new scan finds nothing, you can uninstall Markshift.

Each page gets one new version with the comment *Markshift: turned N Markdown macros into normal content*. To undo it, restore the earlier version from the page's version history. That brings the macro back, so Markshift has to be installed to show it.

## What can differ

Confluence can't hold everything everywhere. Where something doesn't fit, it becomes simpler, and the dry run says so first:

| Where the macro is | What changes |
|---|---|
| In a table cell, or in an Expand macro inside another one | Tables become lines of text |
| In a panel | Quotes become plain text |
| In a list or a quote | Headings become bold text, quotes become plain text, tables become lines of text, task lists become bullet lists, and dividers are left out |
| Inside a line of text or a heading | The content moves onto its own lines, and the text splits around it |
| In a task | One line of text stays in the task. Anything longer is left for you to convert by hand |

Markshift changes published pages and blog posts. Macros in page templates, drafts and archived pages stay as they are, so check the ones you still use.
