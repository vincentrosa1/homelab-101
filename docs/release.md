# Release notes
 
The final checks on the published site before submission. Everything
below ran on **https://vincentrosa1.github.io/homelab-101/** after the
last fixes were pushed. Screenshots and reports are in `evidence/`.
 
## What shipped
 
- **6 pages:** Home, Pick Your Hardware, Your First Project, Stay Safe,
    Glossary, and Resources
- **The pattern library** (`preview.html`), which isn't in the nav and is
    `noindex`
- **`sitemap.xml`** listing the 6 pages
- **No JavaScript.** Every core feature works with HTML and CSS only.
 
## 1. Validation
 
| Check | Result | Evidence |
|---|---|---|
| W3C Nu HTML Checker, by URL, all 7 pages | **0 errors.** The only messages are the known `role="list"` warnings, kept on purpose (see the README). | `release-nu-safety.png`, `release-nu-glossary.png`, `release-nu-resource.png`, `sprint-nu-hardware.png`, `sprint-nu-projects.png`, `seo-nu-home.png` |
| W3C CSS validator, `components.css` | **4 errors, all false results:** `container`, `@container`, `container-type`, and `cqi`. They're real CSS that every current browser supports, and the validator doesn't know them yet. | `sprint-css.png` |
| Sitemap | `sitemap.xml` loads and lists all 6 URLs | Written result |
 
## 2. Broken-link check
 
W3C Link Checker, starting from Home, recursive to depth 1. That covers
all 6 pages, `main.css`, and every outside link.
 
| Run | Result | Evidence |
|---|---|---|
| First run | **0 broken links**, all anchors valid on every page. 4 links on Resources redirected (301) to new addresses. | `link-checker-release.pdf` |
| Fix | Updated the 4 links to their final URLs | |
| Retest | **0 broken links, 0 redirects**, 8 documents checked | `link-checker-release.-retest.pdf` |
 
The 404s to unbuilt pages from Module 5 (A11Y-07) are gone.
 
## 3. Responsive regression
 
| Check | Result |
|---|---|
| All 6 pages at 320px | Pass. The page never scrolls sideways. Only the hardware table and code blocks scroll, inside their own boxes. |
| Pick Your Hardware at 320, 768, and 1280px and 200% zoom | Pass. The row names stay pinned, the photos go from 1 to 2 columns, and the Pi switches crops (`sprint-hardware-320.png`). |
| Glossary at 200% zoom | Pass. The term cards reflow to fewer columns. |
| CSS turned off (Stay Safe, Glossary, Resources) | Pass. The content reads in a logical order: skip link, nav, h1, then each section. |
 
## 4. Accessibility spot checks
 
| Check | Result |
|---|---|
| axe-core, all 7 pages at 1280px and 320px | **0 violations** on all 14 runs. The only review items are the known ones: the SVG labels' contrast (checked by hand) and the YouTube frame. |
| Lighthouse Accessibility, the three new pages | **100** on each (`release-lh-*.png`) |
| Keyboard, the three new pages | Pass. The skip link, nav, sidebar jump links with the heading highlight, code blocks, and all links show the amber focus ring. The NAS link in the Hardware table opens the Glossary with the term highlighted. |
| NVDA, the three new pages | Pass. The heading outlines are correct, the code blocks are read as "Commands: Turn on the firewall, region", and the Glossary is announced as a list of terms. |
| A11Y-01 recheck: pinned table in Firefox | Pass. The row names stay pinned at 320px. |
| A11Y-02 recheck: NVDA reads the table hint | Pass. Tabbing to the table reads "Scroll sideways to see every column." |
 
## 5. Performance diagnostic
 
Lighthouse, Mobile, in an Incognito window. A normal window let my Chrome
extensions add up to 690 ms of blocking time, even on pages with no
JavaScript, so only Incognito runs count.
 
| Page | Performance | LCP | CLS | Blocking time |
|---|---|---|---|---|
| Pick Your Hardware | 100 | 0.8 s | 0 | 0 ms |
| Your First Project | 100 | 0.9 s | 0 | 0 ms |
| Stay Safe, Glossary, Resources | 100 each | | | |
 
**Top remaining item:** render-blocking CSS. `main.css` loads the other 9
files with `@import`, so the browser fetches them after `main.css`
instead of all at once. Fixing it would mean a build step to bundle the
CSS, which would change how my cascade layers load. Every page already
scores 100 with LCP under a second, so I left it.
 
## 6. Compatibility notes
 
| Browser | Tested | Result |
|---|---|---|
| Chrome (Windows) | Everything in this document | Pass |
| Firefox (Windows) | Keyboard, zoom, jump links, and the pinned table | Pass |
| Safari (iPhone) | Nav, the Hardware table scroll, the Pi photo crop, the video, and the Glossary | Pass (`release-iphone-hardware.jpg`, `release-iphone-glossary.jpg`) |
| Safari (Mac), Edge, Chrome on Android | Not tested | I don't have a Mac or an Android phone. Edge uses the same engine as Chrome. |
 
**Newer CSS and its fallbacks:**
- **Container queries and `cqi`.** If they aren't supported, the callout
    stays stacked and the table caption scrolls with the table. Both are
    still usable.
- **Subgrid.** It's inside `@supports`, so without it the cards stay
    flex columns.
 
## 7. Fixes during the release
 
| Found by | Issue | Fix | Retest |
|---|---|---|---|
| Link Checker | 4 links on Resources redirected | Updated to the final URLs | Pass, 0 redirects |
| Manual review | Two Resources links ended up with the same text ("Ubuntu Server documentation") but went to different pages | Changed the firewall link back to "Ubuntu Server: Firewalls" | Pass |
| Module 7 sprint | Visible text errors, unlabeled code blocks in the pattern library, and README typos | Fixed in the sprint | Pass |
 
## 8. Known limitations
 
- **CSS validator false errors** for container queries (above).
- **`role="list"` warnings** on lists styled without bullets. They're
    kept on purpose so VoiceOver still announces them as lists.
- **NVDA reads the hardware table caption three times**, as the region
    name, the table name, and the caption. That's normal for this pattern.
- **Screen reader testing** was NVDA with Chrome only. VoiceOver on Mac,
    JAWS, and TalkBack weren't tested.
- **The YouTube player** is third-party. I can't test or change its
    controls.
- **No `robots.txt`**, because it only works at the root of the host. The
    pattern library uses `noindex` instead.
- **The `WebSite` markup won't set the site name in Google**, because the
    site is in a subfolder.
- **The render-blocking `@import` chain** (section 5).