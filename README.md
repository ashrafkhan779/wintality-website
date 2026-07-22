# Wintality Real Estate — Website

Static, dependency-free build. No frameworks, no build step, no CDN JavaScript.
Everything is relative-path, so the folder works unchanged from `file://`,
a subfolder, GitHub Pages, or any host.

## Files
Everything lives in this single flat folder — no subfolders, so every image and
video reference is just a filename. Nothing breaks if you move or rename the folder.

```
index.html              entire site (5 views, CSS + JS inlined)
.nojekyll               tells GitHub Pages to serve the folder as-is
bg-1440.mp4             background video, large/retina screens (21 MB)
bg-1080.mp4             background video, laptop/tablet (14 MB)
bg-720.mp4              background video, mobile (6 MB)
xp-*.jpg / xp-*.webp    Expertise page imagery + poster / OG image
logo-*.png              20 developer logos, white on transparent
robots.txt, sitemap.xml
```

## Publish on GitHub Pages
1. Create a repo and copy **everything in this folder** to the repo root
   (`index.html` and all images/videos sit side by side at the top level).
2. `git add . && git commit -m "Wintality site" && git push`
3. Repo → **Settings → Pages** → Source: `Deploy from a branch`,
   Branch: `main`, Folder: `/ (root)` → Save.
4. Live in ~1 minute at `https://<user>.github.io/<repo>/`.

Nothing needs changing between local and Pages — there are no absolute paths.

Note on repo size: the three videos total ~41 MB. That is under GitHub's
100 MB per-file limit and fine for a normal repo, but if you expect to
re-upload them often, track them with Git LFS:
`git lfs track "*.mp4"`.

## Run locally
Open `index.html`, or serve it: `python3 -m http.server 8080`

## Routes
Hash-based client router: `#/` `#/about` `#/expertise` `#/developers` `#/contact`
For maximum organic SEO, split the five views into real `.html` files later —
the markup is already separated by `<div class="view">`.

## Contact form
Validates client-side, then hands off to `mailto:info@wintality.ae`.
To capture leads properly, point it at Formspree / Web3Forms or your CRM
webhook — replace the `mailto` block at the end of the inline script.
Bitrix24: use the CRM webhook endpoint so leads land as CRM leads directly.

## Imagery
- **Expertise page** — supplied renders (`a`, `1`–`5`, `r`, `c`, `i`), exported as
  WebP with JPEG fallback via `<picture>`. Ratios: 2:1 head banner,
  3:2 service cards, 4:3 sectors, 4:5 process.
- **Developer logos** — vector-traced from the company profile PDF, converted to
  white-on-transparent PNG on a shared 600×200 canvas so every mark carries the
  same optical weight in the wall and the marquee.
- To swap any image, drop a replacement in this folder using the same filename
  and aspect ratio. Sizes and alt text are already set in the markup.

## Video
- Rendition chosen in JS from CSS width × devicePixelRatio: 1440p large/retina,
  1080p from 820px, 720p on mobile, data-saver or 2G.
- Playback rate 0.55 for a slow cinematic drift, reapplied on `ratechange`.
- Loop point is crossfaded in the encode (1.2s dissolve) — no visible cut.
- One fixed layer shared by all five pages; it never reloads on navigation.
- Watchdogged on `ended` / `pause` / `stalled` plus a 4s heartbeat; starts on
  first user gesture if autoplay is blocked; pauses while the tab is hidden.

## Entrance & interaction system
- Cinema-curtain entrance: counter runs to 100, a red seam draws across the
  midline, then the two panels open onto the already-playing video (~2.2s total,
  hard-capped at 2.6s so nobody is ever trapped on a loader).
- Headline builds character by character with a blur settle, then a single light
  sweep passes across it.
- Custom cursor (red dot + trailing ring that expands over interactive elements)
  and magnetic buttons — fine pointers only, never on touch.
- Mouse-tracked depth on the hero: background and foreground shift on opposite
  axes, driven by the same single rAF loop as scroll.
- Kinetic tagline strip under the hero (outlined display type, brand line filled).
- All of it is disabled under `prefers-reduced-motion`, where the site renders
  instantly with no loader, no cursor, and no animation.

## Performance & accessibility
- Zero third-party JS. Google Fonts is the only external request (self-host to remove it).
- One rAF loop drives every scroll animation; transforms and opacity only.
- Images below the fold are lazy-loaded with explicit dimensions (no layout shift).
- `prefers-reduced-motion` disables video, canvas and all motion.
- Visible keyboard focus, semantic headings, alt text on every image.

## Content source
All copy is derived from the Wintality Real Estate company profile PDF.
No company facts were invented.
