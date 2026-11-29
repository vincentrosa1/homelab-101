# Discoverability and structured content

## 1. Metadata inventory


| Page | Purpose | Title | Canonical | Primary heading (h1) | User task |
|---|---|---|---|---|---|
| Home (`index.html`) | Explains what a homelab is and points to where to start | Homelab 101 \| A Beginner's Guide to Home Servers | `https://vincentrosa1.github.io/homelab-101/` | Run your first home server | Understand what a homelab is and pick where to start |
| Pick Your Hardware (`hardware.html`) | Compares the three starter hardware options | Pick Your Hardware \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/hardware.html` | Pick Your Hardware | Compare an old laptop, a mini PC, and a NAS, then choose one |
| Your First Project (`projects.html`) | Step-by-step guides for two first projects | Your First Project \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/projects.html` | Your First Project | Set up a Jellyfin media server or a game server |
| Pattern Library (`preview.html`) | Shows every component in one place, for testing | Pattern Library \| Homelab 101 | None, it's `noindex` (see section 4) | Pattern Library | Not for visitors. It's for me and my instructor. |

The meta descriptions are in section 2.
 
**Not built yet:** Stay Safe (`safety.html`), Glossary (`glossary.html`), and
Resources (`resources.html`). They get added to this table when they have
real content.

## 2. Titles and descriptions
 
**Titles.** The pattern is page name first, then the site name, so a tab or
a search result says what the page is before who it's from. Home leads with
the site name because it is the site. All four titles are unique and under
60 characters. They didn't need to change.
 
**Descriptions.** The old descriptions were accurate but short, and they left
out details that are right there on the page. Each new one only uses things a
visitor can see on that page.

| Page | Before | After | Where it comes from on the page |
|---|---|---|---|
| Home | Learn what a homelab is, pick starter hardware, and set up your first home server project. (90) | Learn what a homelab is, see how a home server fits on your network, and pick your hardware and first project. No Linux experience needed. (138) | The intro paragraphs, the network diagram, the "Where to start" cards, and "You don't need Linux or networking experience to follow along." |
| Pick Your Hardware | Compare an old laptop, a mini PC, and a NAS for your first homelab by price, power use, and noise. (98) | Compare an old laptop, a mini PC, and a NAS for your first homelab by price, power use, and noise, with US prices checked November 2026. (136) | The table columns and the caption "Starter hardware (US prices, checked November 2026)" |
| Your First Project | Set up a Jellyfin media server or host a game server for friends, step by step. (79) | Set up a Jellyfin media server in about an hour, or host a game server for friends by forwarding one router port, step by step. (127) | "Difficulty: Easy - Time: about 1 hour", the "Forward one port" step, and the numbered steps |
| Pattern Library | Every pattern in the Homelab 101 CSS system in one place. | No change | It's `noindex`, so it won't show in search anyway |
 
The numbers in parentheses are character counts. Every description stays
under about 140 characters so it won't get cut off in results.

## 3. Semantic headings and crawlable links
 
**Headings.** Each page has one `h1` that matches its title, and no
heading levels are skipped. I checked this in Module 5 with NVDA's
Elements List (`evidence/a11y-sr-headings-projects.png`).
 
| Page | Outline |
|---|---|
| Home | h1 Run your first home server > h2 Who this is for (h3 Tinkerers, First-timers) > h2 Where to start (h3 for each of the 5 sections) |
| Pick Your Hardware | h1 Pick Your Hardware > h2 Compare starter hardware > h2 What they look like > h2 Older gear works too |
| Your First Project | h1 Your First Project > h2 On this page > h2 Media server (3 h3 steps) > h2 Game server (3 h3 steps) |
 
**Crawlable links.** Every link is a plain `<a href>`, so crawlers can
follow all of them. None of them need JavaScript or `onclick`. The link
text says where each one goes. There's no "click here" or "read more"
anywhere.

| Page | Links that support the user task |
|---|---|
| Home | "Pick your hardware" button and "See starter hardware" card to `hardware.html`. "Pick a first project" card to `projects.html`. |
| Pick Your Hardware | **New:** "what a homelab is" in the intro, back to `index.html`. "Pick a first project" button to `projects.html`. |
| Your First Project | **New:** "Pick your hardware" in the intro, to `hardware.html`. 8 "On this page" jump links to each project and step. |
 
**What changed.** My Readiness plan found that nothing in the Hardware
content linked back to Home, and the Projects page didn't send people who
skipped ahead back to Hardware. Both now have a link in the intro
paragraph, so the three pages link to each other in the order you'd
actually use them, not just through the nav.
 
**Known gap:** the Stay Safe, Glossary, and Resources links still go to
pages that don't exist yet (A11Y-07 in `docs/accessibility-testing.md`).
A crawler that follows them gets a 404. They get fixed when those pages
are built.

## 4. Canonical, robots, and sitemap
 
| Item | Applies | Decision |
|---|---|---|
| Canonical | **Now** | A self-referencing canonical on Home, Pick Your Hardware, and Your First Project |
| Robots meta | **Now** | `noindex` on `preview.html` only |
| `robots.txt` | **Not at all** | Not possible on a project site (reasons below) |
| Sitemap | **After publication** of the remaining pages | Not needed yet |
 
**Canonical (now).** The site is already published, so each real page
points to its own full URL.
- Home uses the folder URL (`/homelab-101/`), not `/homelab-101/index.html`.
    Both addresses load the same page, and my nav links use `index.html`, so
    the canonical tells search engines which one to keep.
- Every canonical is an absolute URL.
- `preview.html` doesn't get one, since it's `noindex`.
**Robots meta (now).** `preview.html` gets
`<meta name="robots" content="noindex">`. It repeats content from the real
pages with sample values. It isn't in the nav, but the README links to it,
so a crawler could still find it. The real pages don't need a robots tag,
because indexing is the default.
 
**robots.txt (not at all).** Google's docs say a robots.txt file
[has to be at the root of the host](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt)
and can't go in a subdirectory. My site lives at `vincentrosa1.github.io/homelab-101/`,
so the root would be `vincentrosa1.github.io/robots.txt`, which this repo
doesn't control. A `robots.txt` inside `homelab-101/` would just be ignored.
The same page says that if you can't reach the site root, you should use
meta tags instead, which is exactly what the `noindex` on the pattern library
does.
 
**Sitemap (after publication).** Google's
[sitemap docs](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
say you might not need one if the site is small (about 500 pages or fewer)
and its pages are linked to each other. Homelab 101 has three real pages,
and they all link to each other through the nav and the new intro links.
Once Stay Safe, Glossary, and Resources are published, I'll add a
`sitemap.xml` in the project folder and submit it through Search Console,
since there's no root `robots.txt` to list it in.