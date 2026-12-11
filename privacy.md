---
title: Privacy Policy
permalink: /privacy/
---

# Markshift Privacy Policy

*Effective 11 December 2026*

This policy explains how **Tweenfold** ("we") handles information in connection with **Markshift**, our Atlassian Marketplace app for Confluence Cloud, and with this website and our support desk.

**Who we are.** Tweenfold is a trading name of Joel Cherian Kovoor, ul. Jeziorki 7b, 02-863 Warszawa, Poland. Contact: [hello@tweenfold.com](mailto:hello@tweenfold.com).

## 1. Data the Markshift app processes

Markshift runs on **Atlassian Forge** and qualifies for Atlassian's **Runs on Atlassian** program. Its code runs, and its data is stored, in infrastructure operated by Atlassian. Tweenfold operates **no servers or databases** for the app and **cannot read** the data the app stores in your Atlassian site.

| Data | Why | Where | How long |
|---|---|---|---|
| The Markdown you write in a Markshift macro | To show it on the page | Inside the page itself, as part of the page's content, stored by Confluence | As long as the page keeps it. Confluence's version history and trash apply as usual |
| Page content read while an administrator scans, previews or converts pages | To find the Markdown macros to convert and replace them | Processed in memory, as that administrator, while the action runs. Markshift keeps no copy | Only while the action runs |
| The last conversion report: for each page, its ID, title (first 120 characters), link, result and reason, plus totals | So administrators can check what was converted | Forge app storage in your site | 90 days, at most 300 pages. Each new run replaces it |

**Search and export.** Confluence indexes the Markdown in Markshift macros so that page search finds it. Page exports, such as PDF, include the Markdown, drawn the same way as on the page. Both happen inside Confluence.

**Where data goes.** Nowhere outside Atlassian. Markshift has no permission to contact any other service, and its manifest declares no external hosts. Images in Markdown are shown as links and never loaded, so viewing a page makes no request to the image's host.

**What we do not do.** The app contains no analytics or tracking, and no advertising. It never sells or shares data. It sends nothing to Tweenfold.

**Logs.** Forge function logs, which we can see for troubleshooting, contain only fixed messages and error codes. They hold no page content, titles, names or Markdown.

**Uninstalling.** Atlassian deletes the conversion report under the Forge storage lifecycle when you uninstall Markshift. Your Markdown stays in your pages, because it is part of their content. Without the app the macros don't render, and reinstalling Markshift shows them again. Before you uninstall it, Markshift can turn its macros into [normal Confluence content](../docs/leaving/).

**Roles under data protection law.** For data the app processes inside your Atlassian site, you (the customer) are the controller. Because we have no access to that data, we don't process it as your processor beyond providing the app's code. Atlassian hosts the app under your agreement with Atlassian.

## 2. Data we process ourselves

- **Support requests.** When you contact support we receive what you send us: name, email address, organisation, the content of your request, and any attachments. We use it only to answer you and improve the product. We keep it for 24 months after the request is closed, then delete it. Support runs on Atlassian Jira Service Management, so Atlassian processes it on our behalf.
- **Marketplace information.** Atlassian may share information about the sites that install Markshift with partners, under the Atlassian Marketplace terms. We use it only to provide support and, where the law allows, send important product notices. We never sell it.
- **This website.** It is hosted on GitHub Pages and sets no cookies or analytics of its own. GitHub may log technical data such as IP addresses to operate and secure the service (see GitHub's privacy statement).

**Legal bases (GDPR).** Performance of a contract (support), legitimate interests (securing and improving the product, product notices), and legal obligations where the law requires us to keep records.

## 3. Your rights

Depending on where you live, you may have the right to access, correct, delete or export your personal data, to object to or restrict processing, and to complain to a data protection authority. Email [hello@tweenfold.com](mailto:hello@tweenfold.com) and we will reply within 30 days. For data inside your Atlassian site, contact your site administrator, who controls it.

## 4. Security

All transfers use HTTPS inside Atlassian's platform. Markshift reads and saves pages as the signed-in user, so Confluence's own permissions apply, and only Confluence administrators can use the converter. Report vulnerabilities to [hello@tweenfold.com](mailto:hello@tweenfold.com) (see our [security page](../security/)).

## 5. Changes

We will post changes here with a new effective date. If they are material, we will give notice in the app or by email.
