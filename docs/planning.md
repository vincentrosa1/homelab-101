# Planning
 
My Module 1 planning work, summarized, and how the finished site
compares to it. The original files are in `docs/planning/`:
 
- `Capstone Topic and Scope Check.pdf`: the site idea, audience, tasks,
    likely pages, and content risk
- `Homelab 101 Planning Package.pdf`: the project brief, content
    inventory, site map and page requirements, wireframe summary,
    behavior annotations, and acceptance criteria
- `Homelab 101 Wireframes.pdf`: the Figma wireframes for Home and Your
    First Project at 375px, 768px, and 1280px
    ([Figma file](https://www.figma.com/design/1BqocGvoHCqnt782HRDF7i/Homelab-101-Wireframes?node-id=0-1&t=jZi5uL9h2xMkYaCk-1))
 
## 1. Project brief
 
**Purpose.** A beginner's guide to building a homelab: what it is, what
hardware you need to get started, a few easy first projects, and how to
stay safe before exposing anything to the internet. One clear place to
start instead of forum noise.
 
**Audience.** Two groups:
- **Tinkerers** who already flash firmware or change router settings and
    want a clear next step into running their own services.
- **First-timers** who've heard about self-hosting and want to know where
    to start without digging through forum threads.
 
Both are comfortable with a computer, and neither should need Linux or a
networking background.
 
**User tasks.**
1. Understand what a homelab is and whether it's worth it.
2. Compare starter hardware by cost, power use, and noise.
3. Pick a first project and follow a walkthrough.
4. Learn basic network safety before going online.
5. Look up unfamiliar terms and find trusted next steps.
 
**Constraints.**
- HTML and CSS only.
- Six static pages, with no logins, accounts, payments, databases, or
    live data.
- My own photos and SVG diagrams. Any outside media has to be public
    domain or Creative Commons and credited on Resources.
- Screenshots are scrubbed of IP addresses, MAC addresses, and network
    names.
- Prices are ranges with an "as of" date.
- The ad blocking project (C11) is optional, and the first thing cut if
    time gets tight.
 
## 2. Content architecture
 
The site is flat. Home is the hub, and the other five pages sit one level
below it. Every page shares the same header nav and footer.
 
| Page | File | User task it serves |
|---|---|---|
| Home | `index.html` | 1: what a homelab is, and where to start |
| Pick Your Hardware | `hardware.html` | 2: compare and choose hardware |
| Your First Project | `projects.html` | 3: follow a first project |
| Stay Safe | `safety.html` | 4: safety before going online |
| Glossary | `glossary.html` | 5: look up terms |
| Resources | `resources.html` | 5: trusted next steps and credits |
 
**Suggested path for a first-timer:** Home, then Pick Your Hardware, then
Your First Project, then Stay Safe. The intro links and buttons follow
that order, so you don't have to rely on the nav alone.
 
**What happened to the risky content items:**
 
| Item | Risk in the plan | What I did |
|---|---|---|
| C4: forum hardware recommendations | Mixed and possibly out of date | I didn't use forum advice. The table uses current prices with named, dated sources. |
| C5: price ranges | Prices change fast | Shown as ranges, with "checked November 2026" in the caption |
| C6: manufacturer photos and logos | Copyrighted | Replaced with my own Pi photo and a CC BY 2.0 laptop photo, credited on the page and on Resources |
| C12: commands | A wrong command can break a setup | Kept to standard Ubuntu commands (`apt` and `ufw`), and the install step links to the official Jellyfin docs |
| C13: router screenshots | Could expose IP addresses, MAC addresses, or network names | The port and device are blacked out, and the metadata is stripped |
| C11: ad blocking project | Optional | Cut, as planned |
 
## 3. Wireframes and behavior annotations
 
The wireframes cover the two key page types, **Home** and **Your First
Project**, at narrow (375px), medium (768px), and wide (1280px).
Pick Your Hardware, Stay Safe, Glossary, and Resources reuse the article
template.
 
Main annotations from the plan, all built:
- **Mobile first.** Base styles are the narrow layout, and nothing
    scrolls the page sideways at 320px. Only the table and code blocks
    scroll inside their own boxes.
- **Nav.** On phones it wraps into two rows with 44px tap targets, and
    no hamburger menu, so no JavaScript. On wider screens it's one row
    next to the site name. The current page is bold and underlined
    (`aria-current="page"`), not marked by color alone.
- **Skip link** first, showing on focus.
- **Section cards.** A heading, one sentence, and a link. Only the link
    is clickable, to keep the focus order simple.
- **Callouts.** A bordered box with a text label, not color alone.
- **Table.** A caption, `thead`, and `th` with `scope`, in a scrolling
    container with a label at narrow widths.
- **Media.** `srcset` and `sizes`, width and height, lazy loading below
    the first screen, and screenshots in `figure` with a `figcaption`.
- **States.** Hover matches focus, visited links stay readable, and the
    content still reads in order if CSS fails to load.
 
## 4. Acceptance criteria and results
 
The 8 criteria from section 6 of the planning package, checked against
the final site.
 
| # | Criterion (short) | Result | Evidence |
|---|---|---|---|
| 1 | At 320px, the hardware table scrolls inside its own box and the page doesn't scroll sideways | **Pass.** The row names also stay pinned (A11Y-01). | `a11y-01-table-after.png`, `sprint-hardware-320.png` |
| 2 | The Home section cards are 3 columns at 64rem and up, and 1 column below 40rem, in source order (tested at 375, 768, and 1280px) | **Pass.** Built with an intrinsic grid instead of breakpoints (see section 5). | README "Layout testing" |
| 3 | The skip link, every nav link, and each details/summary toggle show visible focus in reading order | **Pass, with a change in scope.** Every link and control on all 6 pages passes. The details/summary toggles weren't built (see section 5). | `a11y-kbd-*.png`, `docs/release.md` |
| 4 | The network diagram has a title and a text description in the accessibility tree | **Pass.** It's announced by its `<title>`, and the visible caption gives the description. | `docs/accessibility-testing.md` (NVDA sampling), `docs/media-and-type.md` |
| 5 | Same layout and content in the latest Chrome and Firefox, and readable in order with working links when CSS fails | **Pass.** Tested in the current Chrome and Firefox, plus Safari on iPhone. With CSS off, the pages read in order. | README "Browser checks", `docs/release.md` |
| 6 | Hardware stays under 1 MB, each photo is under 200 KB, and every image has width and height | **Pass.** The largest photo is 189 KB, the heaviest page is about 350 KB of images, and CLS is 0. | `docs/media-and-type.md`, `sprint-lh-hardware-incognito.png` |
| 7 | Unique titles in the "Page Name \| Homelab 101" format, and descriptions under 160 characters | **Pass, with one planned exception.** Home leads with the site name because it is the site. Every description is under 140 characters. | `docs/discoverability.md` |
| 8 | 0 W3C HTML errors on every page, and no broken links on Resources | **Pass.** 0 errors on all 7 pages, and 0 broken links site-wide. | `release-nu-*.png`, `link-checker-release.-retest.pdf` |
 
## 5. Design-to-code comparison
 
What changed between the plan and the build, and why:
 
| Planned | Built | Why |
|---|---|---|
| Home h1 "What is a homelab?" with a "Start here" button | h1 "Run your first home server" with a "Pick your hardware" button | It names the goal, and the button names the actual first step instead of a vague "start here". |
| Home cards switch columns at 40rem and 64rem breakpoints | An auto-fit grid that goes 1, 2, then 3 columns with no breakpoints | Same result with less CSS, and it adapts to the space it's in (Module 3) |
| Hardware: a section per tier with "best for", "pros", and "watch outs" | A comparison table with a "Best for" column, plus a photo grid | A table compares options side by side. I don't own a mini PC, so there are two photos: a CC-licensed laptop and my own Pi. |
| 3 projects, with ad blocking optional | 2 projects: the media server and the game server | Ad blocking was the planned first cut |
| Each project lists "what you need" | Each project shows its difficulty and time, and links back to Pick Your Hardware | The hardware page already covers what you need |
| details/summary troubleshooting toggles with a rotating marker | Not built | Each step is short, and "Test from outside" plus Stay Safe cover troubleshooting. It also drops the one interactive control from the plan. |
| Sticky "On this page" sidebar | Built. It's up to 14rem wide, and sticky only when the screen is tall enough. | A sticky sidebar would cover content on short screens or when zoomed. |
| SVG diagram with `title`, `desc`, and a visible description | `title` plus a visible caption | A `desc` would make screen readers hear the description twice (Module 4). |
| Stay Safe as a styled checklist | Seven short sections with an "On this page" sidebar | Each habit needed a reason and, for two of them, commands, which didn't fit in a checklist item. |
| Stay Safe links to the Glossary for port forwarding instead of repeating it | Stay Safe links to the "Forward one port" step, and the Glossary defines the term and links to the same step | The step is more useful than a definition at that point, and the explanation still lives in one place. |
| Glossary terms: NAS, container, VM, static IP, reverse proxy, port forwarding | 16 terms. "Reserved IP address" replaces static IP, and reverse proxy is left out. | The Glossary only defines terms the site actually uses. The project uses a router reservation, and nothing uses a reverse proxy. |
| Glossary alphabet jump links | Not built | 16 short terms fit on one or two screens in a grid, so jump links would add clutter. |
| Keywords on every page link to the Glossary | Mini PC and NAS in the Hardware table link to their terms, and terms with their own step or page link back to it | I linked the terms people are most likely to look up, without turning every paragraph into a wall of links. |
| All images my own or CC | Yes, plus one embedded YouTube video | It plays in YouTube's own player and is credited on Resources. It isn't downloaded or re-hosted. |
| Prices as ranges with "as of" dates, scrubbed screenshots, and a description-list glossary | Same | As planned |