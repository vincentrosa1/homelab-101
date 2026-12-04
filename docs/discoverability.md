# Discoverability and structured content
Module 6 notes. This builds on the Module 5 accessibility 
work. The same headings, link text, and alt text that helps 
screen reader users also help search engines and link previews 
understand the pages. 
 
## 1. Metadata inventory
 
 
| Page | Purpose | Title | Canonical | Primary heading (h1) | User task |
|---|---|---|---|---|---|
| Home (`index.html`) | Explains what a homelab is and points to where to start | Homelab 101 \| A Beginner's Guide to Home Servers | `https://vincentrosa1.github.io/homelab-101/` | Run your first home server | Understand what a homelab is and pick where to start |
| Pick Your Hardware (`hardware.html`) | Compares the three starter hardware options | Pick Your Hardware \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/hardware.html` | Pick Your Hardware | Compare an old laptop, a mini PC, and a NAS, then choose one |
| Your First Project (`projects.html`) | Step-by-step guides for two first projects | Your First Project \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/projects.html` | Your First Project | Set up a Jellyfin media server or a game server |
| Stay Safe (`safety.html`) | Habits that keep a homelab safe before anything goes online | Stay Safe \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/safety.html` | Stay Safe | Lock down the server and router before opening a port |
| Glossary (`glossary.html`) | Plain definitions of the terms the guide uses | Glossary \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/glossary.html` | Glossary | Look up a term |
| Resources (`resources.html`) | Next steps, official docs, price sources, and credits | Resources and Credits \| Homelab 101 | `https://vincentrosa1.github.io/homelab-101/resources.html` | Resources and Credits | Find trusted next steps and see where everything came from |
| Pattern Library (`preview.html`) | Shows every component in one place, for testing | Pattern Library \| Homelab 101 | None, it's `noindex` (see section 4) | Pattern Library | Not for visitors. It's for me and my instructor. |
 
The meta descriptions are in section 2.
 
Stay Safe, Glossary, and Resources were added for the release, with the
same title pattern, a description, and a self-referencing canonical.
 
## 2. Titles and descriptions
 
**Titles.** The pattern is page name first, then the site name, so a tab or
a search result says what the page is before who it's from. Home leads with
the site name because it is the site. All seven titles are unique and under
60 characters. They didn't need to change.
 
**Descriptions.** The old descriptions were accurate but short, and they left
out details that are right there on the page. Each new one only uses things a
visitor can see on that page.
 
| Page | Before | After | Where it comes from on the page |
|---|---|---|---|
| Home | Learn what a homelab is, pick starter hardware, and set up your first home server project. (90) | Learn what a homelab is, see how a home server fits on your network, and pick your hardware and first project. No Linux experience needed. (138) | The intro paragraphs, the network diagram, the "Where to start" cards, and "You don't need Linux or networking experience to follow along." |
| Pick Your Hardware | Compare an old laptop, a mini PC, and a NAS for your first homelab by price, power use, and noise. (98) | Compare an old laptop, a mini PC, and a NAS for your first homelab by price, power use, and noise, with US prices checked November 2026. (136) | The table columns and the caption "Starter hardware (US prices, checked November 2026)" |
| Your First Project | Set up a Jellyfin media server or host a game server for friends, step by step. (79) | Set up a Jellyfin media server in about an hour, or host a game server for friends by forwarding one router port, step by step. (127) | "Difficulty: Easy - Time: about 1 hour", the "Forward one port" step, and the numbered steps |
| Stay Safe | New page | Keep your homelab safe with strong passwords, updates, a firewall, one forwarded port, a private router admin page, and backups. (128) | The seven section headings |
| Glossary | New page | Plain-English definitions of the homelab terms used in this guide, like NAS, container, VM, port forwarding, and reserved IP address. (133) | The intro and the term list |
| Resources | New page | Official docs for every tool in this guide, the sources behind the hardware prices, and credits for the photos and video. (121) | The section headings |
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
 
**Fixed for the release:** the Stay Safe, Glossary, and Resources links used
to go to pages that didn't exist yet (A11Y-07). Those pages are built now, and
the release Link Checker run found 0 broken links (`docs/release.md`). The new
pages also link back into the guide: Stay Safe links to the project steps, the
Glossary links each term to where it comes up, and the Hardware table links
Mini PC and NAS to their Glossary entries.
 
## 4. Canonical, robots, and sitemap
 
| Item | Applies | Decision |
|---|---|---|
| Canonical | **Now** | A self-referencing canonical on all six pages |
| Robots meta | **Now** | `noindex` on `preview.html` only |
| `robots.txt` | **Not at all** | Not possible on a project site (reasons below) |
| Sitemap | **Now** (added for the release) | `sitemap.xml` lists the six pages |
 
**Canonical (now).** The site is already published, so each real page
points to its own full URL.
- Home uses the folder URL (`/homelab-101/`), not `/homelab-101/index.html`.
    Both addresses load the same page, and my nav links use `index.html`, so
    the canonical tells search engines which one to keep.
- Every canonical is an absolute URL.
- `preview.html` doesn't get one, since it's `noindex`.
 
**Robots meta (now).** 
`preview.html` gets
`<meta name="robots" content="noindex">`. It repeats content from the real
pages with sample values. It isn't in the nav, but the README links to it,
so a crawler could still find it. The real pages don't need a robots tag,
because indexing is the default.
 
**robots.txt (not at all).** 
Google's docs say a robots.txt file
[has to be at the root of the host](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt)
and can't go in a subdirectory. My site lives at `vincentrosa1.github.io/homelab-101/`,
so the root would be `vincentrosa1.github.io/robots.txt`, which this repo
doesn't control. A `robots.txt` inside `homelab-101/` would just be ignored.
The same page says that if you can't reach the site root, you should use
meta tags instead, which is exactly what the `noindex` on the pattern library
does.
 
**Sitemap (now).** Google's
[sitemap docs](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
say a small site whose pages link to each other might not need one, so I
waited until all six pages were published. `sitemap.xml` in the project
folder now lists them. It leaves out `preview.html`, since that page is
`noindex`. There's no root `robots.txt` to list the sitemap in, so the way
to hand it to Google is Search Console.
 
## 5. Social metadata
 
**Shareable page: Home.** It's the link I'd actually send someone, and
it points to everything else. The Open Graph tags are on lines 12–26 of
`index.html`.
 
| Tag | Value |
|---|---|
| `og:title` | Homelab 101 \| A Beginner's Guide to Home Servers |
| `og:description` | Same as the meta description |
| `og:url` | `https://vincentrosa1.github.io/homelab-101/` (same as the canonical) |
| `og:type` | website |
| `og:site_name` | Homelab 101 |
| `og:image` | `https://vincentrosa1.github.io/homelab-101/images/og-home-1200x630.jpg` |
| `og:image:width` / `height` | 1200 / 630 |
| `og:image:alt` | A Raspberry Pi 4 in a black case on a hard drive dock with a 4 TB drive. |
 
**The image.**
- It's a 1200 x 630 JPG cropped from my own Pi photo, so there's no
    license question. It's a JPG because WebP previews don't show up on
    every platform.
- My first export was squashed to fit instead of cropped, and the round
    stickers came out as ovals. I redid it with Photoshop's crop tool set
    to 1200 x 630, so the shape is right.
- It's exported with no metadata. I checked it, and there's no GPS or
    location data in the file.
- The image isn't on Home itself. It's the same photo as the NAS tier on
    Pick Your Hardware, and it represents what the guide helps you build.
 
**What I decided not to add.**
- `twitter:card`. X falls back to the Open Graph tags without it. It
    just shows a smaller card.
- A shorter description. opengraph.xyz warned that 138 characters is
    over the ~125 some previews show. I kept it matching the meta
    description, because the worst case is that the last couple of words
    get cut off.
 
## 6. Structured data
 
Home has one JSON-LD `WebSite` block (lines 29–43 of `index.html`).
Every value matches something you can see on the page:
 
| Property | Value | Where it shows on Home |
|---|---|---|
| `name` | Homelab 101 | The site name in the header |
| `url` | `https://vincentrosa1.github.io/homelab-101/` | Same as the canonical |
| `description` | Same as the meta description | The intro paragraphs |
| `inLanguage` | en | `<html lang="en">` |
| `author` | Person: Vincent Rosa | "Built by Vincent Rosa" in the footer |
 
**What I left out on purpose:**
- `SearchAction`, because the site has no search box.
- `alternateName`, because the site doesn't go by any other name.
- Markup on Pick Your Hardware and Your First Project. Those pages are a
    comparison and a set of guides, not the site itself, so `WebSite`
    doesn't fit them. I'd rather have no markup than markup that
    describes something that isn't there.
**What it won't do.** 
Google uses `WebSite` markup mostly to pick the
site name it shows in results, but its
[site name docs](https://developers.google.com/search/docs/appearance/site-names)
say that only works for a home page at the root of a domain or
subdomain, not a subdirectory. My site is at `github.io/homelab-101/`,
so this markup won't set my site name. It's still valid, and it
describes the page accurately.
 
## 7. Image discoverability
 
Every filename says what's in the picture, plus the crop or width
where it matters. Every `<img>` has `width` and `height`, and the alt
text comes from Module 4.
 
| Image | File(s) and dimensions | Alt decision | Surrounding text | Why it's on the page |
|---|---|---|---|---|
| Network diagram (Home) | Inline SVG, `viewBox` 400 x 420 | `role="img"` with the `<title>` "How a basic home network connects". It's short on purpose, because the caption describes it in full. The labels are real text, so they can be read and searched. | The figure caption explains the Ethernet and Wi-Fi lines and the private network. It sits next to the h1 "Run your first home server". | Shows where a home server fits on a network, which is the first thing Home explains |
| ThinkPad laptop (Hardware) | `thinkpad-t420-480.webp` (480 x 360), `-800.webp` (800 x 600), `-1200.webp` (1200 x 900) | Informative: "An older Lenovo ThinkPad T420 laptop, open and running Ubuntu Linux." The credit goes in the caption, not the alt. | Caption "Old laptop tier. Photo by Sven, CC BY 2.0, via Wikimedia Commons." It's under the h2 "What they look like". | Shows the Old laptop row of the comparison table |
| Raspberry Pi NAS (Hardware) | `pi-nas-wide-800.webp` (800 x 600), `-1200.webp` (1200 x 900), `pi-nas-tall-480.webp` (480 x 600), `-800.webp` (800 x 1000) | Informative: "A Raspberry Pi 4 in a black case sitting on a hard drive dock that holds a 4 TB Western Digital drive." Both crops use the same alt, since they show the same thing. | Caption "NAS tier: my Raspberry Pi 4 with a 4 TB drive in a USB dock. Photo by Vincent Rosa." | Shows the NAS row of the table |
| Router screenshot (Projects) | `router-port-forward-988.webp` (988 x 491) | Functional, because it's inside a link: it describes the NAT/Gaming page and the one rule, and ends with "Opens the full-size screenshot." | It's under the h3 "Forward one port", after the paragraph that says where the setting is. Caption: "My AT&T gateway's NAT/Gaming page." | Shows where the one setting in that step lives |
| Share image (not on a page) | `og-home-1200x630.jpg` (1200 x 630) | `og:image:alt`: "A Raspberry Pi 4 in a black case on a hard drive dock with a 4 TB drive." | Only appears in link previews, next to the Home title and description | Gives the shared Home link a real photo of a homelab |
 
## 8. Validation evidence
 
Every check ran on the live site after the last fixes were pushed.
Screenshots are in `evidence/`.
 
| Check | Tool | Result | Evidence |
|---|---|---|---|
| Source inspection | View source (Ctrl+U) | Home: description on lines 8–9, canonical 10–11, Open Graph 12–26, JSON-LD 29–43. Hardware and Projects: canonical on 10–11. Preview: `noindex` on line 10. | `seo-source-home.png` |
| HTML | W3C Nu HTML Checker, by URL | 0 errors on all four pages. The only messages are the known `role="list"` warnings (Home 3, Hardware 2, Projects 2, Preview 5). I keep those on purpose, as explained in the README Known gaps. | `seo-nu-home.png` |
| Structured data | Schema Markup Validator (validator.schema.org), by URL | One `WebSite` item, 0 errors, 0 warnings. Every property was read correctly, including the author. | `seo-schema-home.png` |
| Social preview | opengraph.xyz | The card shows the Pi image and the title. 0 errors, 10 passed, and 3 warnings: conversion text, description length, and no `twitter:card`. Those are decisions, explained in sections 5 and 9. | `seo-og-preview.png` |
| SEO basics | Lighthouse SEO (Chrome DevTools) | **100** on Home, Pick Your Hardware, and Your First Project. They pass a valid `rel=canonical`, descriptive link text, crawlable links, a meta description, and not blocked from indexing, plus image `alt` on the two pages that have images. | `seo-lighthouse-home.png`, `seo-lighthouse-hardware.png`, `seo-lighthouse-projects.png` |
| `noindex` | Lighthouse SEO on `preview.html` | **63**, with "Page is blocked from indexing" flagged. That's the expected result, because it proves the `noindex` works. | `seo-lighthouse-preview.png` |
 
**Rechecked after the rest of the site was published** (`docs/release.md`):
0 HTML errors on all 7 pages, 0 broken links site-wide, Lighthouse SEO 100
on Stay Safe, Glossary, and Resources, and `sitemap.xml` lists the six URLs.
 
## 9. Ranking-claim limits
 
These are claims I'm not making, because my evidence doesn't support
them.
 
1. **"Lighthouse scores 100, so the pages will rank well."** Lighthouse
    itself says on the report that there are many factors it doesn't
    score that can affect ranking. A 100 means the basics are in place:
    a title, a description, a canonical, crawlable links, and alt text.
    It doesn't say anything about where the pages show up.
2. **"The structured data will get me a rich result, or make Google show
    'Homelab 101' as the site name."** The validator only proves the
    markup is valid. `WebSite` isn't a rich result type, and Google's
    site name feature
    [doesn't support subdirectory home pages](https://developers.google.com/search/docs/appearance/site-names)
    like mine.
3. **"Adding a headline or call to action to the share image will get
    more clicks."** opengraph.xyz suggested this. I don't have any data
    on how people click my links, and changing the image to chase clicks
    would make it less honest about what's on the page.
What I can say is that every page now describes itself accurately: the
titles, descriptions, headings, link text, and alt text match what's
actually there. That makes the site easier to understand for people,
screen readers, and crawlers. What search engines do with that is up to
them.
 
## AI Disclosure
No AI used