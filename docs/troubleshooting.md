---
title: Troubleshooting
permalink: /docs/troubleshooting/
---

# Troubleshooting

**A page shows "Error loading the extension" where Markdown used to be.**
The page still has a Render Markdown macro, and Render Markdown is no longer installed or no longer works. Your Markdown is still stored in the page. Scan with Markshift and convert the page: the converter doesn't need Render Markdown installed.

**The quick scan misses pages I know use Render Markdown.**
The quick scan relies on Confluence's search index, which can lag behind large imports or restores. Run a **deep scan** of that space, which reads every page directly. The scans only show pages you have permission to view.

**A page says "By hand" or "Partly".**
Open the notes in the dry run. A macro whose content is rich text, rather than plain Markdown, or one longer than 200,000 characters, is left for a person. Copy its content into a new Markshift macro yourself, or leave it as it is.

**The report says "You don't have permission to edit this page."**
Markshift saves pages as you. Ask someone who can edit the page to convert it, or have a space administrator give you edit access, then scan and convert again.

**The report says "Someone else changed the page at the same time."**
Someone saved the page while Markshift was converting it, twice in a row. Scan again and convert the page.

**Confluence says Markshift is blocked in this space, or a scan finds nothing in one space.**
Your organization may use a data security policy with an **app access rule**, which blocks apps in the spaces it covers. In those spaces Confluence shows a warning instead of the macro, and Markshift can't read the pages to convert them. An organization admin can review the policy in Atlassian Administration (admin.atlassian.com). Your Markdown stays in the page either way.

**An image shows as a link.**
That's by design: Markshift loads nothing from outside Atlassian, so images become links to the image. To show an image on the page, attach it and insert it with Confluence's own image tool.

**HTML in my Markdown shows as text.**
Also by design. Markshift never runs or embeds HTML, so pages can't carry scripts or hidden content.

**A wide table runs past the edge of the preview.**
In the editor dialog and the converter's preview, Atlassian's renderer can draw tables wider than the dialog. Scroll sideways to see the rest. On the page itself, tables fit the page.

**I uninstalled Markshift, and its macros don't show any more.**
Your Markdown is still stored in the pages. Install Markshift again and the macros come back. Then follow [Leave Markshift](../leaving/) to turn them into normal Confluence content before you uninstall it.

**I want to undo a conversion.**
Open the page's version history and restore the version before Markshift's. See [Undo](../converting/#undo).

Still stuck? [Contact support](../../support/).
