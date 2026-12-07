# Design Document: Cinematic Burger Website

> Status: **BUILT (demo, v2: photoreal).** All phases were run straight through for the course demo. The brand is **Emberline** ("Smashed after dark."), with home and /menu pages, deployed on Vercel. See [§11](#11-what-was-built) for what changed from the plan.

---

## 1. Goal

Build a cinematic, scroll-driven website for a burger restaurant. As you scroll, a short AI-generated film plays: the burger is built, the patty sizzles, the cheese melts. It should feel like a food commercial you control with your thumb, and it must still load fast and work on a phone.

**Success looks like:**
- People remember the site and share it (the "wow" moment in the first 3 seconds).
- Visitors can find the **menu, locations/hours and the Order button** within one scroll.
- Lighthouse scores of **90+** for Performance and Accessibility on mobile.
- Hosted on a public URL (Vercel), with every change deployed by pushing to GitHub.

## 2. Audience and use

| Who | What they want | Where they are |
| --- | --- | --- |
| Hungry locals | "What's on the menu, where are you, are you open?" | On a phone, often outside, on mobile data |
| First-time visitors from social media | Get hooked by the vibe and decide to visit | On a phone, arriving from Instagram or TikTok |
| Press / partners / job seekers | Story, contact, careers | Desktop |

**Design rule:** mobile comes first. The cinematic layer should never hide the practical information.

## 3. Brand concept (pick one in §10)

Three art directions to choose from. Each one would make a very different site.

### A. "Midnight Grill" (dark, moody, premium) ✅ CHOSEN
Black backgrounds, a single warm key light, smoke and embers. Shot like a luxury watch ad, but with a burger. Big condensed serif or grotesque type in off-white. Accent: **ember orange**.
*Feels like:* a late-night smash-burger spot with a cult following.

### B. "Sunday Diner" (warm, retro, playful)
Cream and tomato-red, film grain, a 1970s diner palette. Chunky rounded display type. The film is brighter and has a sense of humour, with ingredients bouncing into place.
*Feels like:* a nostalgic family burger joint, reimagined.

### C. "Raw Craft" (natural, honest, ingredient-led)
Butcher paper, kraft brown, deep green and charcoal. Editorial layout with lots of space. The film shows sourcing: the farm, the grind, the griddle.
*Feels like:* a premium "we grind our own beef daily" restaurant.

## 4. The scroll story (site structure)

The home page is one continuous scroll "film" broken into scenes. Separate pages hold the practical content.

| # | Scene | What happens on scroll | Content |
| --- | --- | --- | --- |
| 1 | **Hero: "The Build"** | Pinned full-screen film. Ingredients float in from darkness and stack into the hero burger. The headline reveals word by word | Brand name, one-line promise, **Order** button (always visible) |
| 2 | **The Sizzle** | Macro film: patty smashed on the griddle, crust forming, cheese draping | 2–3 short lines on the craft |
| 3 | **Signature Menu** | Horizontal pinned scroll of 4–6 signature burgers. Each one rotates in slightly as it enters | Name, one-line description, price → link to full menu |
| 4 | **Ingredients** | Split screen: ingredient close-ups paired with short facts that scrub with the scroll | Sourcing story (only true claims) |
| 5 | **The Place** | Film or photos of the restaurant interior, with parallax layers | Atmosphere, social proof (real reviews only) |
| 6 | **Find Us** | Calm, mostly static section: no heavy motion where people need information | Locations, hours, map link, phone |
| 7 | **Final CTA + Footer** | Last frame of the burger, big Order button | Order, socials, contact, careers |

**Other pages:** `/menu` (full menu, fast and searchable, no heavy motion) · `/locations` · `/about` (optional).

## 5. Visual system (finalized after the direction is chosen)

- **Type:** one display face with character plus one clean text face. Free web licences (Google Fonts or Fontshare).
- **Color:** 1 background, 1 text, 1 accent, 1 muted tone. Text must reach WCAG AA contrast.
- **Imagery:** the AI film and stills share **one consistent look** (same lighting, lens and color grade), set in a style guide before generating anything.
- **Avoid the "AI website" look:** no purple gradients, gradient text, glassy cards, identical card grids, or label text above every section.

## 6. Motion system

| Layer | Tool | Rules |
| --- | --- | --- |
| Smooth scroll | **Lenis** | Light, never sluggish. Native scroll on touch devices |
| Scroll scenes | **GSAP ScrollTrigger** | Pin → scrub → release. Scrub smoothing ~0.5 s |
| Film playback | **Canvas image sequence** | WebP frames drawn to `<canvas>`, synced to scroll progress |
| Text reveals | GSAP | Split lines/words, short stagger, ease-out. Only on headlines |
| Micro-interactions | CSS | Button hover and press states, magnetic Order button on desktop |

**Reduced motion:** if the visitor has "reduce motion" turned on, the film becomes a single still image, pinning turns off, and everything else fades in simply.

## 7. Technical architecture

```
Astro (static site)
├── src/pages/          index, menu, locations
├── src/components/     Hero, FilmScene, MenuReel, FindUs, OrderButton…
├── src/scripts/        lenis.ts, scroll-film.ts (canvas player), reveals.ts
├── src/content/        menu.json, locations.json  ← edit content here, not in code
└── public/film/        scene-01/0001.webp … (desktop 1920w + mobile 1080w sets)
```

- **Why Astro:** it outputs plain HTML, so the menu and locations pages load instantly, and JavaScript only loads where the film runs.
- **Film delivery:** about 120–180 frames per scene, WebP at quality ~70, with **separate mobile frames** (portrait crop, fewer frames). The first frame is preloaded as the poster, the first ~30 frames load right away, and the rest load in the background.
- **Performance budget:** page interactive in under 2.5 s on 4G. Hero frames under ~6 MB on desktop and ~3 MB on mobile, loaded progressively.
- **SEO:** real text in HTML (not baked into the video), Restaurant schema markup (address, hours, menu), Open Graph share image.
- **Hosting:** GitHub → Vercel. Pull requests get preview URLs, and `main` is production.

## 8. Asset pipeline (AI film)

1. **Style bible:** one page with the lens, lighting, palette, mood and 3 reference frames. This keeps every clip consistent.
2. **Shot list:** one row per scene: start frame, end frame, camera move, duration.
3. **Keyframes:** generate stills in the image tool and pick the best per shot.
4. **Clips:** image-to-video, 5–10 s each, with a locked camera or slow push-in (scrubbing looks best with slow, smooth motion).
5. **Edit:** FFmpeg joins the clips and trims the dead frames.
6. **Export:** FFmpeg → numbered WebP frames, desktop and mobile sets.
7. **Real-brand rule:** if this is a real restaurant, the logo, menu, prices and photos come from the owner. The AI film must show food that matches what they actually serve.

## 9. Build plan and approval gates

Each phase ends with something you look at and approve before we move on.

| Phase | Output | ✋ Your approval |
| --- | --- | --- |
| **0. Setup** | Tools installed ([SETUP.md](SETUP.md)), empty repo, Vercel project linked, a "hello world" deployed live | Site URL works |
| **1. Strategy & direction** | Brand choice, art direction moodboard, type and color, scene list locked | Direction approved |
| **2. Film assets** | Style bible → keyframes → clips → exported frames | Film approved |
| **3. Hero prototype** | Scene 1 only, fully built and polished, desktop and mobile | Hero "feel" approved |
| **4. Full build** | Remaining scenes plus the menu and locations pages, using the approved hero's system | Structure approved |
| **5. QA & polish** | Desktop and mobile screenshots, Lighthouse, accessibility, reduced motion, slow-network test | Checks pass |
| **6. Launch** | Production deploy, custom domain, share image, analytics | 🚀 Live |

Building the hero first (Phase 3) is deliberate: if the hero isn't impressive, more sections won't fix it.

## 10. Open decisions

**Decided (2026-12-01):**

1. ✅ **Brand:** fictional. We create the name, logo, menu and locations. It must not imitate an existing chain.
2. ✅ **Art direction:** **A: Midnight Grill** (dark, embers and smoke, ember-orange accent).
3. ✅ **Video route:** **Kling** image-to-video.

**Still open:**

4. **Image tool:** which one do you have access to?
5. **Ordering:** link out to an existing ordering service (recommended), or just a phone number and directions?
6. **Pages:** home + menu + locations, or a one-page site?
7. **Domain:** a custom domain, or the free `*.vercel.app` URL for now?

## 11. What was built

| Plan | Built |
| --- | --- |
| Fictional brand | **Emberline**, "Smashed after dark." Fonts: Big Shoulders Display + Instrument Sans (self-hosted). Colors: near-black `#0b0a09`, cream `#f3ede4`, ember `#ff6a1f` |
| AI film scrubbed on scroll | **Real photography + real film.** Codex CLI (signed in with ChatGPT, using its image generation) made 6 photoreal stills on one consistent set. **Kling 4.0** animated the "exploded" still into the "built" still (first and last frame), producing an 8 s 1080p clip for 120 credits. `tools/extract-frames.sh` turned that into 97 WebP frames (6.0 MB desktop / 3.0 MB mobile) |
| 1 Hero "The Build" | The Kling film, scrubbed by scroll: the floating ingredients fall into a finished burger |
| 2 The Sizzle | A slow camera push-in on the full-resolution built photo, down to the crust and the melting cheese. Beats: Smash, Sear, Melt |
| 3 Inside | The film runs **backwards**, the burger comes apart, then settles on the exploded photo with labels pinned to each real ingredient |
| 4 Signature menu | One photoreal still per burger (Ember, Blackout, Heatwave, Night Shift, Green Light), crossfading as you scroll |
| 5 After dark | The burger shrinks and dims into the night with drifting embers |
| 6 Find us, 7 Final CTA, /menu | Unchanged |

**How it renders:** a 2D canvas "stage" (`src/scripts/stage.ts`) draws the current film frame or photo with a virtual camera (focus point and zoom, with separate phone framing), feathers the photo edges into the page, and adds drifting embers. **One master GSAP timeline** whose time unit is scroll pixels drives the camera for the whole story, so long jumps (for example the "See the burgers" link) always land in the right state. Which picture is showing is chosen directly from the scroll position. Frames load progressively: the first frame first, then a coarse pass, then the gaps. Reduced motion shows the built photo with normal scrolling.

**Regenerating the media:** stills live in `assets-src/film/` (not committed). Replace the clip, then run `bash tools/extract-frames.sh assets-src/film/kling-build.mp4 12`.
