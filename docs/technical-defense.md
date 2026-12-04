# Technical defense
 
A short explanation of what I built, why it fits, how I tested it, what
I fixed, and what's still limited. Each claim points to the doc or
screenshot that backs it up.
 
## What I built
 
Homelab 101 is a six-page beginner's guide to running a home server:
- **Home:** what a homelab is
- **Pick Your Hardware:** comparing an old laptop, a mini PC, and a NAS
- **Your First Project:** setting up a Jellyfin media server or a game server
- **Stay Safe:** habits to follow before opening anything to the internet
- **Glossary:** the terms the guide uses
- **Resources:** next steps, official docs, and credits
 
It's plain semantic HTML and layered CSS, with no JavaScript, published
on GitHub Pages.
 
## Why it fits the audience and the task
 
The site is for tinkerers who want a next step and first-timers who
don't know where to start (`docs/planning.md`). That shaped these
choices:
- **One path, in order.** Home, then Hardware, then a project, then
    safety. The nav, the intro links, and the buttons all follow that
    order.
- **Plain language.** No Linux or networking experience is assumed. Any
    term that needs it is defined in the Glossary and linked from where
    it comes up.
- **Real, checkable info.** The prices are ranges with dates and sources,
    the photos are my own gear, and the screenshot is from my own router,
    with the private details blacked out.
- **Safety where it matters.** The project that opens a port links to
    Stay Safe first, and Stay Safe explains why the media server should
    never be forwarded.
 
## How it's built
 
| Decision | Why | Evidence |
|---|---|---|
| Cascade layers (`reset` through `print`) with single-class selectors | A later layer always wins, so nothing needs IDs or `!important`. That keeps the CSS predictable. | README "Layer and order strategy", `docs/refactoring-notes.md` |
| Two tiers of tokens (primitives and roles) | A color changes in one place, and print and high-contrast modes just swap tokens | README "Token decisions" |
| Intrinsic layout: an auto-fit grid, a fit-content sidebar, subgrid, and a container query | Layouts adapt to the space they're in, with few breakpoints, and each one has a fallback | README "Responsive layout system" |
| Responsive images with `srcset`, `sizes`, and art direction, all with width and height | Phones get smaller files and a tighter Pi crop, and nothing shifts while loading (CLS 0) | `docs/media-and-type.md` |
| ARIA used only where HTML can't do the job | Named regions for focusable scroll areas, `aria-current` for the nav, and `aria-describedby` for the table hint | `docs/accessibility-testing.md` |
| Metadata that matches the visible page | Unique titles and descriptions, canonicals, Open Graph on Home, `WebSite` JSON-LD, and `noindex` on the pattern library | `docs/discoverability.md` |
 
## What I tested
 
| Area | Tools | Result |
|---|---|---|
| Accessibility (WCAG 2.2 AA) | axe-core, keyboard only, NVDA, zoom and reflow, text spacing, forced colors, reduced motion | 0 axe violations on every page. 7 issues found by testing, all fixed. |
| Validation | W3C Nu HTML Checker, W3C CSS validator | 0 HTML errors on all 7 pages. The CSS errors are the validator's false results for container queries. |
| Links | W3C Link Checker | 0 broken links site-wide after the release fixes |
| Performance and SEO | Lighthouse in Incognito | 100 Performance and 100 SEO on every page tested |
| Devices and browsers | Chrome, Firefox, Safari on iPhone, DevTools device modes | Pass at 320, 768, and 1280px and at 200–400% zoom |
 
The full results are in `docs/accessibility-testing.md`,
`docs/discoverability.md`, and `docs/release.md`.
 
## What I fixed
 
- **The hardware table** lost its row names when scrolled on phones. They
    pin now (A11Y-01).
- **Code blocks** were unnamed Tab stops for screen readers. They're
    labeled now (A11Y-03), and they show an outline in high contrast mode
    (A11Y-05).
- **A broken `aria-labelledby`** on Home (A11Y-06), plus two smaller
    landmark and description issues (A11Y-02 and A11Y-04).
- **Links to unbuilt pages** (A11Y-07). I built Stay Safe, Glossary, and
    Resources.
- **4 redirected outside links** and a duplicate link name, both found in
    the release check.
- **Thin meta descriptions**, missing canonicals, and pages that didn't
    link to each other in order (Module 6).
 
## What's still limited
 
- Screen reader testing was NVDA only. I didn't have VoiceOver on Mac,
    JAWS, or TalkBack.
- I can't test or change the YouTube player's own controls.
- The CSS loads through an `@import` chain. It's fine at 100 Performance,
    but bundling it would need a build step.
- The W3C CSS validator doesn't know container queries yet, so it reports
    4 false errors.
- No `robots.txt`, and no Google site name, because the site lives in a
    GitHub Pages subfolder.
 
The full list is in `docs/release.md`, section 8.

## AI Disclosure
No AI used