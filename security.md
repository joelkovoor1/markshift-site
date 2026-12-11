---
title: Security
permalink: /security/
---

# Markshift security overview

## Architecture

- Markshift is an **Atlassian Forge** app that qualifies for Atlassian's **Runs on Atlassian** program. Its code runs and its data is stored on infrastructure operated by Atlassian.
- Tweenfold runs **no servers, databases or third-party processors** for the app.
- Markshift uses only Forge modules and Forge authentication. It has no Connect components, no remote back end and **no egress**: its manifest declares no external hosts, so it can't send data outside Atlassian.

## Data flow

**The Markdown macro**

1. An editor writes Markdown in the macro's dialog. Confluence stores it in the page, as a parameter of the macro.
2. When someone views the page, Markshift turns the Markdown into Atlassian's document format and draws it with Atlassian's own renderer. Nothing is fetched from outside Atlassian.
3. Confluence's search indexes the Markdown. For PDF and Word exports, a Forge function returns the same document so the export can include it.

**The converter**

1. A Confluence administrator opens **Settings (⚙) › Apps › Markshift** and scans. Markshift finds pages with Render Markdown macros through Confluence's search, or by reading every page in one space, as that administrator.
2. The dry run shows what will change. Nothing is saved until the administrator clicks **Convert**.
3. Converting reads each page, replaces the old macros with Markshift's macro holding the same Markdown, and saves a new version of the page as that administrator.
4. Markshift stores a report of the run (page IDs, titles, links and results) in Forge app storage for 90 days.

The **Leave Markshift** tab works the same way. It replaces Markshift's own macros with normal Confluence content.

## Controls

| Area | Control |
|---|---|
| Access | The converter lives on Confluence **admin pages**. On every action, Markshift checks that the request comes from one of those pages and asks Confluence, as the signed-in user, whether they are a **Confluence administrator**. If Confluence can't confirm it, the action is refused. |
| Permissions | All Confluence calls are made **as the signed-in user**, never as the app, so they find only pages that user can see and change only pages that user can edit. The app asks only for the scopes it needs: read and write pages and blog posts, search, read the current user, and its own storage. |
| Safe rendering | Markdown is drawn with Atlassian's renderer, never as HTML. Raw HTML shows as text, so pages can't carry scripts or hidden content. Links work only for web addresses, e-mail, anchors and paths on your site; `javascript:`, `data:` and other kinds show as text. Images show as links and are never loaded, so they can't track viewers. |
| Safe conversion | Nothing changes until an administrator clicks Convert. Markshift edits only the macros it converts, plus the paragraph, heading or quote around one where it has to move out; the rest of the page's content is sent back unchanged. If someone else saves the page at the same moment, Markshift re-reads it and retries once, then stops. Every conversion is a normal page version that can be restored from the page's history. |
| Limits | A macro shows at most 200,000 characters. Rich-text or oversized Render Markdown macros are flagged for a person instead of being converted. |
| Data minimisation | Markshift stores only the last conversion report, for 90 days, with at most 300 pages. The Markdown itself stays in your pages. |
| Logging | Function logs contain fixed messages and error codes only. They hold no page content, titles, names or Markdown. |
| Change management | Every release runs the unit test suite, `forge lint`, a full bundle build and a dependency audit before it is deployed. A known high or critical vulnerability blocks the release. |

## Data residency

Markshift stores data only in Atlassian services that follow your site's data residency location. If you pin Confluence to a location, or move it, Atlassian moves Markshift's data with it.

| Data | In scope for data residency | Where it is stored |
|---|---|---|
| The Markdown in Markshift macros | Yes | In your Confluence pages, as part of their content |
| The last conversion report: page IDs, titles, links and results | Yes | Forge hosted storage in your site |
| Page content processed while a request runs | No | Not stored: it is only processed in memory. Atlassian may sometimes run a request outside your location |
| Function logs | No | Atlassian's logging. They hold no page content, titles, names or Markdown |

## Vulnerability disclosure

Email [hello@tweenfold.com](mailto:hello@tweenfold.com) with the details and steps to reproduce. We acknowledge reports within 2 business days and keep you updated until they are fixed. Please don't access data that isn't yours, and don't degrade service while testing. We won't take action against good-faith research that follows these rules. We also follow Atlassian's Marketplace security requirements.

## Security fixes and incidents

- **Fix deadlines** follow Atlassian's Security Bug Fix Policy for cloud apps:
  - critical vulnerabilities within 10 days;
  - high within 4 weeks;
  - medium within 12 weeks;
  - low within 25 weeks.
- **Incidents:** if customer data may have been exposed, we notify Atlassian within 24 hours. Where possible, we notify affected customers within 72 hours with what happened, what data was involved and what to do.
