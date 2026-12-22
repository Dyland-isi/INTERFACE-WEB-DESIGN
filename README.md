# Interface — interfacecardiff.com

The public site for Interface, a Cardiff digital infrastructure and AI automation
studio. Static HTML, CSS and JS served from GitHub Pages. No build step, no
dependencies — edit a file, push, it's live.

Live at **https://www.interfacecardiff.com**

---

## Pages

### Studio

| File | Purpose |
|---|---|
| `index.html` | Home. Orb scroll stage → Interface Archive hero (CTA → the Archive waitlist) → product list, OS and Reach running in their own rows |
| `solutions.html` | Services. Anchored: `#agents` `#automation` `#software` `#infrastructure` |
| `work.html` | Case studies |
| `design.html` | Design offering |
| `about.html` | Bio, contact, skills |
| `contact.html` | Enquiry. 4-step project configurator. Accepts `?intent=workflow` |

### Product

One page per product in the Interface ecosystem:

| File | Product |
|---|---|
| `software.html` | Interface OS — "AI Operating System for Brands". Includes the pricing section |
| `download.html` | Interface OS — download |
| `archive.html` | Interface Archive — "Your Business Memory" |
| `reach.html` | Interface Outbound AI — "Turn Prospecting Into a System" |

### Redirect stubs

`quote.html` → `contact.html` and `services.html` → `solutions.html`.

Each is a six-line `noindex` page carrying a canonical link, a meta refresh and a
JS `location.replace`. Belt and braces, so old inbound links and anything already
indexed land in the right place instead of 404ing. Leave them in place.

---

## Layout

```
.
├── *.html                  # 12 pages (see above)
├── style.css               # Shared stylesheet
├── script.js               # Shared JS — see below
├── CNAME                   # www.interfacecardiff.com
├── .nojekyll               # Skip Jekyll processing on Pages
├── robots.txt              # Allow all, points at the sitemap
├── sitemap.xml             # 8 canonical URLs
└── assets/
    ├── orb.js              # Orb visual
    ├── systems.js          # Systems visual
    ├── img/                # logo.svg + 3 hero stills (webp/jpg)
    ├── video/              # hero-laptop, app-ui, topwell-hero (mp4)
    └── email/              # wordmark, heading, orb.gif — for email templates
```

### script.js

Every page loads the same `script.js`, so each section is guarded behind the
markup it needs actually existing on the page.

| Section | What it does |
|---|---|
| Mobile video autoplay fix | iOS Safari blocks autoplay. Starts each video when ready and retries on first touch/scroll |
| Contact configurator | 4-step wizard — multi-select chips, budget select, Enter advances rather than submitting early |
| Pricing | Plan selector and Individual/Team toggle (`software.html` only; the toggle tracks UI state, there is no Team pricing) |
| Loading screen | Mirrors the JARVIS app's own loading screen |
| Studio homepage | Decision cards, FAQ accordion, hero parallax |
| Nav | Systems / Solutions dropdowns |

---

## The homepage hero

The orb is pinned for the length of `.design-stage` and zooms toward the
viewer as you scroll; what it hands over to is `.hero-arch` — Interface
Archive, with `assets/video/hero-archive.mp4` behind it. The clip is one
full revolution of the device lying flat, so it loops with no seam.

There is no media box, no card and no frame, and the effect depends
entirely on one thing:

> **The page background and the clip's backdrop must be the same colour.**
> Both are `#f7f7f7`. One level apart and the video's edge shows as a seam
> straight across the hero.

That colour is the one the file *decodes to*, not the one it was graded to:
8-bit yuv420 chroma pulls a slightly tinted white back to neutral, so the
source was graded with `colorlevels` and the page was then matched to the
result. If you re-encode the clip, sample a background pixel out of the
decoded video and set `html, body` to that, rather than assuming.

### Sizing

Driven off the device, not the frame. The file is cropped to the band the
device occupies, so it is ~94% of the element's width. Width is the stable
dimension and the one to size on — over the loop the device's **height**
swings from ~85% of the element at the top-down point to ~11% edge-on, so
sizing on height would make it breathe. The caps are set so the top-down
view still clears the stage with air around it.

Worth knowing: the spin spends roughly five of its eight seconds edge-on,
where the device reads as a thin bar. The tall top-down view is only the
first and last second or so. If the hero wants more presence more of the
time, that is a question for the render, not the CSS — `Node-Orbit-4K`,
`Node-Arc-Return-4K` and `Node-Side-Turn-4K` hold a higher angle, and
`Interface-Node-4K-Max` is a one-shot entrance that ends face-on and large.

### Playback

The clip is `data-manual`, so the shared autoplay helper in `script.js`
ignores it. That helper force-plays every video it finds and re-plays
anything that pauses, which makes honouring `prefers-reduced-motion`
impossible; the inline script in `index.html` starts this one instead, or
holds it on the flat top view for anyone who has asked not to see movement.

---

## The live app previews

The product rows on `index.html` and the showcase on `software.html` embed the
real builds, not pictures of them: `assets/live/interface-os/` and `assets/live/reach/`,
vendored from the studio site. Markup is `.app-preview > .app-window--live >
.app-window-live > iframe.app-window-frame`.

The window is a **sibling** of the row's `<a>`, never inside it: an iframe
within a link is neither clickable nor keyboard-reachable, and the row has to
stay one honest link to the product page. Archive has no frame in its row on
purpose — it is the hero above, and there the thing to look at is the device.

### The scaling contract

The frame is laid out at **1440x900** and scaled down with a transform; it is
never reflowed. Reflowing a desktop app into a 980px box just shows its
tablet breakpoint, which is not the product. `script.js` sets `--pv-k` to
`container.clientWidth / 1440` and keeps it current with a `ResizeObserver`.

If you ever change the source size, change it in **three** places or the box
letterboxes: the `width`/`height` on `.app-window-frame`, `SRC_W` in
`script.js`, and the `aspect-ratio` on `.app-window-live` (1440x900 is 16/10).

### Why the windows are dark

Each build ships an embed shim that hides its own backdrop layer and paints a
flat `rgba(255,255,255,0.055)` instead, so its glass panels refract whatever
is behind them. Put one of these on a white card and it collapses into grey
slabs — that is not a bug in the build. The dark `.app-window--live` behind it
is what the panels are sitting on, so do not lighten it much past `0.46`.

### Don't re-add a wash behind them

`backdrop-filter: blur()` only reads as glass when the backdrop has variation
in it. The page is a flat `#f7f7f7`, so blurring it returns `#f7f7f7` and the
blur does nothing at any radius — the tint is doing all the work. A soft
charcoal wash was tried behind each window to give the blur something to
carry; against a flat page it reads as a grey rectangle parked behind the
window rather than as atmosphere, and it was removed. Tint, edge and rim are
what this backdrop honestly supports.

A seamless light version was tried too — both builds re-inked for a light
surface, running directly on the page with no window at all. It was rejected:
these are meant to read as dark glass windows.

### Why Reach has a panel override

The two previews sit one above the other, so any difference in tone between
them is obvious, and at first Reach read noticeably lighter and busier than
OS. The cause is structural, not colour: **both builds already use identical
values** (`--glass-1` at `0.10` for cards, the same window tint), but the OS
build puts one `.panel` across about 70% of its window, so nearly everything
you see is backed by glass, while Reach's cards floated straight on the window
with bare gaps between them.

`main.os-main` is Reach's equivalent of that panel — same place in the layout,
same size — it had simply never been given a fill. The override at the end of
`assets/live/reach/index.html` applies the OS build's own panel treatment to
it, so the cards stack on it exactly as the OS cards stack on theirs.

If the two ever drift apart again, check this before touching any colour: it
is almost certainly coverage, not the values.

### Local edits to the vendored builds

Both are near-verbatim copies. The deliberate differences, all commented in
place: the OS build's "drag panels to rearrange" hint is hidden, because the
frame is `pointer-events: none` and the hint would be inviting an interaction
the page cannot allow; the greetings have had the name taken out of them; and
Reach's surface variables are retuned to the OS build's.

That last one is worth knowing about. Both builds expose the **same variable
names**, but they were drawn to different generations of the same language:

| | `--glass-1` | `--glass-2` | `--glass-3` | `--ink-2` |
|---|---|---|---|---|
| OS (as shipped) | 0.10 | 0.16 | 0.28 | 0.86 |
| Reach (as shipped) | 0.62 | 0.72 | 0.86 | 0.72 |

Reach's near-opaque fills meant its panels covered the window instead of
sitting in it, so in the product list the two read as two different products.
The embed block sets Reach to the OS values. The ink steps come up with the
fills: on a lighter card the text needs more of itself to hold contrast.

**The builds carry the `?v=` token too.** Their `index.html` is loaded by an
iframe `src`, so without the token a changed build stays cached for anyone who
has seen the old one. Bump it with everything else.

---

## The hero and the full-bleed stage

`.design-stage` deliberately escapes the page column (`width: 100vw` plus
`margin-left: calc(-50vw + 50%)`) so the orb's blur fades at the true screen
edge rather than being cut inside it. But `html, body { overflow-x: clip }`
and `body { max-width: 1440px }` mean the page clips everything back to that
1440px box.

So on a viewport **wider than 1440px** the stage is drawn full-viewport-width
and then clipped to the narrower body. Anything positioned against the stage
sits outside the visible box and is silently cut off — which is exactly what
happened to the hero: the copy lost its left edge and the device its right.

`.hero-arch` is therefore centred on the page column, not the stage:

```css
left: 50%; transform: translateX(-50%); width: min(100%, 1420px);
```

and everything inside it is sized in **percentages of that column**, never
`vw`. If you add anything to the hero, size it the same way, or it will look
right up to 1440px and break above it.

---

## The Archive waitlist

Archive is in development, so the homepage hero's CTA goes to
`archive.html#waitlist` rather than to the product page generally.

That form reuses the site's one Formspree endpoint and the **same element IDs**
as the waitlist on `download.html` and `software.html` (`waitlistForm`,
`waitlistSuccess`, `w-email`, `w-replyto`), so `handleWaitlistSubmit` in
`script.js` picks it up with no new JS. A hidden `_subject` tells the three
apart in the inbox. If the endpoint ever stops resolving, that handler already
falls back to a `mailto:` to the same address.

The one thing it needs of its own is colour: the `.hero-signup-*` controls are
drawn for a dark card, with `--ink-inv` text on a white translucent fill,
because everywhere else they sit inside one. On the Archive page they sit on
the light page, where that renders as near-white on near-white. The `#waitlist`
block in `style.css` is that light variant.

---

## The contact form

`contact.html` posts to Formspree. The endpoint is already configured in the
form's `action`.

`script.js` falls back to a pre-filled `mailto:` if the endpoint is ever
unconfigured, so the form still does something useful rather than silently
failing.

---

## Deploying

Push to the deployment branch. GitHub Pages serves the repo root.

- **Repo** — `Dyland-isi/INTERFACE-WEB-DESIGN`
- **Domain** — `CNAME` holds `www.interfacecardiff.com`; DNS points at GitHub's
  Pages IPs
- **`.nojekyll`** must stay, or Pages will try to run the site through Jekyll

### When you add a page

1. Add it to `sitemap.xml` if it should be indexed.
2. Add it to the nav in every page that links to it — the nav is markup in each
   file, not a shared include.
3. If it replaces an existing URL, leave a redirect stub behind rather than
   deleting the old file.
