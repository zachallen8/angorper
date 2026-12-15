# Build a fog-soaked portfolio that still loads fast

The award-winning photography portfolios of 2025–2026 are restrained. They show large photographs with little interface around them, use an infinite or velocity-reactive index, and save the WebGL for one cinematic transition. Developer portfolios such as Bruno Simon's WebGPU rebuild, by contrast, are whole explorable 3D worlds. An AI engineer with a photography hobby can take both lanes: a quiet, photo-first gallery, plus a technical "Lab" where the site's own engineering is on show.

The technology has settled enough to commit to:

- **three.js r187** (30 Oct 2026), with `WebGPURenderer` and its node-based shader language, TSL. WebGPU now runs by default in Chrome, Safari 26 and Firefox on Windows and macOS.
- **React Three Fiber v9** for React 19.
- **GSAP**, now free for commercial use.
- **CSS scroll-driven animations**, which became cross-browser in October 2026.
- **Same-document View Transitions**, which have been Baseline since October 2025.

The plan below keeps the existing React + Vite repo. It upgrades to Vite 8, adds TypeScript and a router with static prerendering, and mounts one persistent WebGL canvas behind semantic, prerendered HTML. The look is an original "Understory" art direction: desaturated fir greens, sea-fog neutrals, sodium-amber light and a rare ember red. Rain-on-glass, a fog-lift reveal and a darkroom-style transition act as weather, not spectacle.

AI features (drafted alt text, "more like this", an embedding "constellation" map and client-side natural-language search) are where the owner's engineering identity shows. They should never compete with the photographs.

Many version numbers and dates in the research came from search snippets rather than primary pages. The final section lists every claim to verify before building.

## Award winners split into quiet photo sites and loud 3D worlds

### Photographer sites
Awwwards' 2025 headline prizes went to brand sites, not portfolios. Lando Norris by OFF+BRAND won Site of the Year with 43 jury votes, and Messenger by abeto is listed as Developer Site of the Year ([Awwwards winners](https://www.awwwards.com/annual-awards/winners)). The photographer tier is where the useful lessons sit. Garden Eight's site for **Motoyoshi Takamitsu** won Site of the Day (SOTD) on 19 Feb 2025 with a score of 7.64 ([Awwwards](https://www.awwwards.com/sites/takamitsu-motoyoshi)). It has two modes, an index and an expanded view. The transition into the expanded view is "reminiscent of film negatives", and the infinite index changes its behaviour with scroll velocity ([Codrops case study](https://tympanus.net/codrops/2025/03/17/case-study-motoyoshi-takamitsu/)).

The Blackpepper Studio made two similar sites:

- **Mark Clennon**: SOTD plus Developer Award in March 2025, and a 2026 Webby nominee for Best Use of Photography ([Awwwards](https://www.awwwards.com/sites/mark-clennon); [Webby 2026](https://winners.webbyawards.com/2026/websites-and-mobile-sites/features-design/best-use-of-photography/364976/mark-clennon)).
- **Dondre Green**: a letter-grid preloader that resolves into the name, and a grid↔gallery toggle for photographs ([Codrops](https://tympanus.net/codrops/2025/01/07/case-study-dondre-green/)).

### Developer portfolios
At the other pole, **Bruno Simon's rebuild for the WebGPU era** was Site of the Month for January 2026 with a score of 8.05 ([Awwwards case study](https://www.awwwards.com/brunos-portfolio-case-study.html)). Codrops documented several other 2026 developer portfolios:

- **R—K '26**: a Webflow + Barba.js site described as "led by presence" ([Codrops](https://tympanus.net/codrops/2026/04/07/r-k-26-the-thinking-and-code-behind-a-portfolio-led-by-presence/)).
- **Arnaud Rocca**: a GSAP motion system with a fluid WebGL simulation ([Codrops](https://tympanus.net/codrops/2026/03/31/arnaud-roccas-portfolio-from-a-gsap-powered-motion-system-to-fluid-webgl/)).

Juries reward a coherent motion system more than one-off effects.

### Patterns worth borrowing
Codrops published canonical tutorials for the dominant layout patterns:

- **Pannable infinite canvas** in React Three Fiber, using chunk-based rendering ([Codrops, Jan 2026](https://tympanus.net/codrops/2026/01/07/infinite-canvas-building-a-seamless-pan-anywhere-image-space/)).
- **Infinite parallax grid** with seamless tiling ([Codrops, Jun 2025](https://tympanus.net/codrops/2025/06/)).
- **Wavy infinite carousels** in GLSL ([Codrops, Nov 2025](https://tympanus.net/codrops/2025/11/)).

For photographs specifically, the classic lightbox has given way to a fullscreen "expanded view" reached through a shader transition. Displacement-map transitions date from 2018 but are still the reference technique ([Codrops](https://tympanus.net/codrops/2018/04/10/webgl-distortion-hover-effects/)). Current guidance pairs every such effect with a plain crossfade under `prefers-reduced-motion` ([hontran.dev](https://www.hontran.dev/blog/webgl-image-displacement-hover-effect)).

### Type, texture and friction
Typography trends converge on **expressive serif display type plus monospace for metadata**, with CSS or SVG film grain instead of heavy WebGL texture ([Fireart](https://fireart.studio/blog/the-best-web-design-trends/); [Gleam Studio](https://www.gleamstudio.design/blog-post/font-trends-2026)). These are agency marketing posts, not data. Still, the pairing suits a photographer-engineer: serif for the artist, mono for the engineer and the EXIF data.

On the downside, **scroll-jacking is the most criticised pattern** ([WebdesignerDepot](https://medium.com/@WebdesignerDepot/how-scrolljacking-breaks-ux-fundamentals-3534ccbc261e)). Long loaders also cost attention: recruiters spend roughly 30–90 seconds on a portfolio, and a loading delay "reads as friction" ([Payhip](https://payhip.com/ARTBYAONEKO/blog/portfolio-tools/what-a-recruiter-actually-sees-in-the-first-8-seconds)). That evidence is anecdotal, but it points one way: keep native scroll, keep any intro short and skippable, and make sound opt-in.

### Hybrid engineer-artist sites and the open niche
Hybrid sites tend to separate finished work from a lab of experiments, as Riley Shaw's "tiny experiments" lab does ([rileyjshaw.com](https://rileyjshaw.com/)). They also treat the build itself as proof of skill, as Bruno Simon and R—K did by publishing their case studies. **The research found no award-winning 2025–2026 portfolio that fuses AI/ML engineering with fine-art photography.** That looks like an open niche, though "no result found" is not proof that none exists.

## The 2026 stack converged on WebGPU, free GSAP and native scroll APIs

### Rendering: three.js, WebGPU and TSL
**three.js r187 (30 Oct 2026)** is the latest release confirmed on the official releases page, after r184 (April), r185 (July) and r186 (September) ([three.js releases](https://github.com/mrdoob/three.js/releases)). One analysis found that about **80% of changed core lines in r187 were in the WebGPU renderer and TSL** ([sirocco18.jp](https://sirocco18.jp/journal/en/threejs-r187.html)). Practical wins:

- r184 made `compileAsync()` non-blocking ([utsubo snippet](https://www.utsubo.com/blog/threejs-2026-what-changed)).
- r187 compiles pipelines in parallel, which protects interaction responsiveness (INP) during shader warm-up ([three.js releases](https://github.com/mrdoob/three.js/releases)).

Browser support for WebGPU:

| Browser | Status |
|---|---|
| Chrome / Edge | On by default |
| Safari 26 (macOS Tahoe, iOS 26, iPadOS 26, visionOS) | On by default ([kishan.design](https://www.kishan.design/read/webgpu-browser-support-2026); [web.dev](https://web.dev/blog/webgpu-supported-major-browsers)) |
| Chrome and Firefox on iOS | Follow Safari, because all iOS browsers use WebKit |
| iOS devices that cannot update to iOS 26 | No WebGPU in any browser |
| Firefox on Windows | Since 141 |
| Firefox on macOS | Since 145 (Apple Silicon on macOS 26), 147 (all macOS) |
| Firefox on Linux and Android | Pre-release builds only ([threejsresources snippet](https://threejsresources.com/webgpu/browser-support)) |

The catch is migration cost. **WebGPURenderer does not support `ShaderMaterial`, `RawShaderMaterial` or `onBeforeCompile`**, so every custom effect must be written in TSL ([utsubo migration snippet](https://www.utsubo.com/blog/webgpu-threejs-migration-guide)). Post-processing moves to TSL nodes such as `FilmNode` and `BloomNode` ([threejs.org manual](https://threejs.org/manual/en/webgpu-postprocessing.html)). pmndrs `postprocessing` shows no sign of WebGPU support ([GitHub](https://github.com/pmndrs/postprocessing)).

The automatic WebGL2 fallback inside WebGPURenderer is documented three.js behaviour, but the researchers did not re-read the docs to confirm it. That makes a one-day spike the first engineering task.

### React side: R3F and drei
**React Three Fiber v9 is the React 19 line** ([R3F v9 migration guide](https://r3f.docs.pmnd.rs/tutorials/v9-migration-guide)), and drei 10.x runs with React 19.1 ([drei #2430](https://github.com/pmndrs/drei/issues/2430)). R3F v10 exists only as an alpha, whose motivation is WebGPU support ([socket.dev](https://socket.dev/npm/package/@react-three/fiber/overview/10.0.0-alpha.5)). It is not for production.

### Motion and scroll
Motion tooling got simpler:

- **GSAP and every plugin, including ScrollTrigger and SplitText, have been free for commercial use since 30 Apr 2025** ([GSAP README](https://github.com/greensock/GSAP)). The licence is proprietary, not MIT, so its terms are worth reading ([zumkai](https://zumkai.com/en/post/gsap-free-license)).
- **CSS scroll-driven animations** reached cross-browser support when Firefox 159 shipped them on 27 Oct 2026 ([DEV](https://dev.to/richicodes/scroll-driven-animations-are-baseline-at-last-3c8g)).
- **Same-document View Transitions** have been Baseline since Firefox 144 (16 Oct 2025) ([web.dev](https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available?hl=en)).
- **Cross-document View Transitions** are still only partial in Firefox ([caniuse](https://caniuse.com/cross-document-view-transitions)).

That points to a client-routed app using same-document transitions, not a multi-page site.

### Frameworks around the existing repo
The repo today is React 19.1 + Vite 7. The surrounding versions:

| Component | State | Source |
|---|---|---|
| React 19.2 | Added `<Activity>`, which keeps hidden subtrees alive | [react.dev](https://www.react.dev/blog/2025/10/01/react-19-2) |
| React 19.3 | A post exists, possibly promoting `<ViewTransition>`; contents unverified | [react.dev](https://react.dev/blog/2026/09/09/react-19-3) |
| Vite 8 | Stable 12 Mar 2026, built on the Rust bundler Rolldown | [vite.dev](https://vite.dev/blog/announcing-vite8) |
| React Compiler 1.0 | Stable since Oct 2025 | [react.dev](https://de.react.dev/blog/2025/10/07/react-compiler-1) |
| TanStack Start 1.0 | Stable, supports static prerendering | [tanstack.com](https://tanstack.com/blog/tanstack-start-1-0); [Cloudflare changelog](https://developers.cloudflare.com/changelog/2025-12-19-tanstack-start-prerendering) |
| Next.js 16.4 | Current | [nextjs.org](https://nextjs.org/blog/next-16-4) |
| Astro 6 | Released; Astro is now Cloudflare-owned | [astro.build](https://astro.build/blog/astro-6); [InfoQ](https://www.infoq.com/news/2026/02/astro-v6-beta-cloudflare) |

With Vite 8, `@vitejs/plugin-react` v6 no longer bundles Babel, so the React Compiler is wired through `@rolldown/plugin-babel`. That comes from a third-party guide ([recca0120](https://recca0120.github.io/en/2026/04/14/react-compiler-vite-v6/)).

**The deciding architectural constraint is one persistent WebGL context across route changes, plus prerendered, indexable HTML for every photo.** Each option handles it differently:

- **React router (TanStack Start, React Router 7):** a root-layout `<Canvas>` does this trivially.
- **Next.js App Router:** a root layout does it natively, but adds the heaviest runtime and a caching model that is changing.
- **Astro:** can do it with `transition:persist`, but its docs warn that scripts and state must be reinitialised manually after navigation ([Astro docs](https://docs.astro.build/en/guides/view-transitions/)). Whether a WebGL context survives is undocumented.

**Staying on React + Vite 8 with TanStack Start's static prerender is the lowest-risk path from the current repo.** Astro 6 with a React island is the steelman alternative if writing (essays, field notes) ends up outweighing the gallery.

### Image formats
AVIF is the safe primary format, with a JPEG fallback. **Chrome shipped JPEG XL decoding by default in Chrome 155**, using a Rust decoder ([Chrome for Developers](https://developer.chrome.com/blog/jpeg-xl-in-chrome)). Reports conflict on Firefox ([corewebvitals.io](https://www.corewebvitals.io/pagespeed/jpeg-xl-core-web-vitals-support)), so JXL can only be an optional extra `<source>`.

sharp's default behaviour is a trap for photographers. It **converts to sRGB and strips all metadata, including ICC profiles**, unless told otherwise. `keepIccProfile()` preserves Display P3, and `withExif()` writes back only the fields you choose ([sharp API](https://sharp.pixelplumbing.com/api-output)).

### Hosting
Cloudflare's static assets cap each file at **25 MiB**, and a deployment version can hold 20,000 assets on the free plan or 100,000 on paid plans ([Cloudflare changelog](https://developers.cloudflare.com/changelog/2025-09-02-increased-static-asset-limits/)). Both limits are comfortable for a few hundred photos with derivatives, as long as camera originals stay out of the deployment.

## Original Pacific Northwest noir comes from palette, restraint and weather

### What the mood is made of
The mood to evoke has well-documented ingredients. Lynch staged good against evil with "a heavily contrasted, limited colour palette" ([Norman Rea Gallery](https://normanrea.com/blog/the-aesthetic-influence-of-twin-peaks)). His typography sets up "something familiar only to destabilize it later" ([AIGA Eye on Design](https://eyeondesign.aiga.org/normality-tinged-with-perversion-david-lynchs-use-of-typography/)).

Two games show how others have used this region without copying the show:

- **Alan Wake:** Remedy scouted Astoria and North Bend, Washington, and took over 6,000 reference photos. The result uses "a place of stunning natural beauty to tell a grim, twisted horror story" ([PC Gamer](https://www.pcgamer.com/alan-wakes-bright-falls/)).
- **Firewatch:** depth comes from bold colour in "very distinct layers", with custom fog that changes hue with distance ([Thumbsticks](https://www.thumbsticks.com/gdc-2015-the-art-of-firewatch)).

Landscape colour-grading practice adds the photographic layer: desaturate greens, push them "toward blues, teals, or browns", and cool the shadows ([Mikko Lagerstedt](https://mikkolagerstedt.com/blog/cinematic-color-grading-landscape-photography)).

Put together, the transferable vocabulary is generic to the region and the genre, not to the show:

- atmospheric layering, with tree rows getting lighter and bluer with distance;
- low overcast ceilings;
- wet, reflective asphalt;
- tungsten and sodium-vapour light pools at dusk;
- cedar warmth indoors against blue-green cold outside;
- fog lifting off water;
- film grain and halation;
- at most one saturated red per composition.

### The "Understory" palette
The research team designed an original palette and computed its WCAG contrast ratios. It is a proposal, not a sourced value set.

| Token | Hex | Role | Contrast on `#0F1512` |
|---|---|---|---|
| Understory | `#0F1512` | Page background | — |
| Slate Night | `#161C21` | Surface | — |
| Wet Asphalt | `#22282B` | Raised surface | — |
| Fog Paper | `#E4E2DA` | Body text | 14.25 |
| Lichen | `#A9B3A6` | Secondary text | 8.52 |
| Sodium Amber | `#D9A55B` | Links, focus | 8.35 |
| Drizzle | `#8A9590` | Muted metadata (darkest two surfaces only) | 5.97 |
| Tidepool | `#6F8A92` | Sea-fog accent | 5.04 |
| Lantern Red | `#D2604E` | Red text when required | 4.86 |
| Moss / Ember Red / Cedar | `#5E7356` / `#B5453A` / `#8C5A3C` | Large type or non-text only | 3.21–3.58 |
| Douglas | `#2E4236` | Decorative only | 1.71 |

The rule that makes it work: **the darkness lives in backgrounds, photographs and decorative layers, never in text.** WCAG AA requires 4.5:1 for normal text and 3:1 for large text and UI components ([W3C 1.4.3](https://w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [W3C 1.4.11](https://w3.org/WAI/WCAG22/Understanding/non-text-contrast)). The moody mid-greens, cedar and deep red therefore fail as body text by design.

Two further guides shape the palette's use:

- **Proportions:** roughly 70% near-black greens and slates, 20% fog neutrals, 8% wood and amber, and at most 2% red. Red only works if it stays a secret.
- **Light theme:** "Overcast Daylight", ink `#1E2622` on Fog Paper at 11.94:1, for people who prefer light mode or `prefers-contrast: more`.

### Typography
Twin Peaks' own typefaces are off limits: ITC Benguiat for the logo and outlined ITC Avant Garde Gothic Condensed for the credits ([Fonts in Use](https://fontsinuse.com/uses/17063/twin-peaks-opening-titles)). The recommended "Field Notes" pairing is free:

- **Instrument Serif** for display, a condensed serif built for large sizes ([Fontsource](https://fontsource.org/fonts/instrument-serif/about)), with italic for place names.
- **Instrument Sans** for interface text.
- **IBM Plex Mono** for EXIF data, coordinates and timestamps.

**Fraunces** is the warmer, "lodge" alternative ([Typewolf](https://www.typewolf.com/fraunces)). The uncanny note comes from the device AIGA describes, done with original type: an ordinary word set huge, or one italic word dropped into a monospace line.

### Motion as weather
Motion should behave like weather:

- slow ambient fog drift on 20–40 s loops, sitting behind content, never over a photograph;
- a fog-lift reveal of about 1.2 s, once per image;
- a "Conditions" toggle (Overcast / Rain / Night) that swaps palette tokens and the optional sound bed;
- grain at 3–6% opacity on interface surfaces, not baked over the photographs.

SVG `feTurbulence` grain needs no asset download, but keep it to 3–4 octaves. One WebKit bug reported scroll slowdowns when the filter sat on a pseudo-element ([Frontend Masters](https://frontendmasters.com/blog/grainy-gradients/); [WebKit 287982](https://bugs.webkit.org/show_bug.cgi?id=287982)).

Rain-on-glass is the signature effect and belongs in exactly one place. The canonical technique is Lucas Bebber's refraction-drop method on Codrops. Its licence allows commercial use but not resale as-is ([Codrops](https://tympanus.net/codrops/2015/11/04/rain-water-effect-experiments/)). An npm WebGL2 port also exists ([raindrop-fx](https://www.npmjs.com/package/raindrop-fx)).

Things to avoid, each for a reason:

- **Lightning flashes** risk breaching WCAG 2.3.1's three-flash threshold.
- **A flashlight cursor** that hides the photographs defeats the point of the site.
- **Persistent parallax**: the W3C calls parallax "often non-essential" under 2.3.3 ([W3C](https://w3.org/WAI/WCAG21/Understanding/animation-from-interactions)).

The judgement about what feels gimmicky is reasoned, not drawn from UX studies.

### Sound
Sound matters to this genre. Alan Wake's sound designer said Twin Peaks was "first and foremost" on his mind ([Exclaim!](https://exclaim.ca/music/article/wake_quake)). Browsers suspend any AudioContext created before a user gesture ([Chrome](https://developer.chrome.com/blog/web-audio-autoplay)), so sound must be opt-in.

A good bed: rain on cedar, gutter drips, wind in fir, a rare buoy bell, and a 60 Hz neon hum for "Night". Source CC0 clips from Freesound and check every clip's licence individually ([Freesound FAQ](https://www.freesound.org/help/faq)). Avoid anything resembling the show's vibraphone-and-synth score.

### Originality guardrails
Beyond the typefaces, avoid:

- the show's name and its brown-and-acid-green palette;
- red curtains and chevron floors;
- owls, pie and coffee motifs;
- recreations of iconic locations.

These guardrails are a conservative design judgement, not legal advice.

## The build plan: one canvas, a darkroom metaphor, and AI as navigation

### Stack decision
| Layer | Choice | Version guidance | Confidence |
|---|---|---|---|
| UI | React | Upgrade 19.1 → **19.2.x** (19.3 if `<ViewTransition>` is confirmed stable) | 19.2 sourced; 19.3 unverified |
| Language | TypeScript | Migrate now, while the repo is a template | Recommendation |
| Build | **Vite 8** + `@vitejs/plugin-react` v6 + React Compiler 1.0 via `@rolldown/plugin-babel` | Pin exact versions | Vite 8 sourced; compiler wiring from a third-party guide |
| Routing / SSG | **TanStack Start 1.x**, full static prerender (`@tanstack/react-start` ≥1.138.0) | Fallback: React Router 7 framework mode with `prerender` | Prerender sourced via Cloudflare; React Router 7 not researched |
| 3D | **three r187** (exact pin) + **@react-three/fiber 9.x** + **@react-three/drei 10.x** | Avoid R3F 10 alpha | Sourced |
| Renderer | `WebGPURenderer` from `three/webgpu`, effects in **TSL**, automatic WebGL2 fallback | Spike first; if R3F 9's async `gl` factory proves unreliable, use `WebGLRenderer` + GLSL + `@react-three/postprocessing` | Fallback behaviour and the R3F 9 WebGPU pattern unverified |
| Motion | **GSAP 3.x** (ScrollTrigger, SplitText) + **Lenis** + CSS scroll-driven animations + same-document View Transitions | Confirm GSAP minor (3.13–3.15) and Lenis 1.3.x on npm | GSAP licence sourced; versions unverified |
| Styling | Vanilla CSS with `@layer`, nesting, `@property` and custom-property tokens; CSS Modules per component | Tailwind v4 optional for interface chrome only | Recommendation |
| State | zustand for scene state shared between routes and canvas | — | Recommendation (background) |
| Audio | Tone.js 15.x for generative rain/hum, or Howler for loops | Opt-in only | 15.x last documented version |
| Perf tiering | `@pmndrs/detect-gpu` 6.x | — | Sourced ([README](https://cdn.jsdelivr.net/npm/@pmndrs/detect-gpu@6.0.15/README.md)) |
| Hosting | **Cloudflare Workers static assets**; originals in R2 or outside git | Wrangler ≥4.34 | Sourced |

The renderer choice is the one real bet. **WebGPURenderer with TSL is the direction almost all three.js development now takes.** It also lets the Lab honestly say "custom TSL shaders running on WebGPU", which is a genuine engineering signal.

The steelman for plain `WebGLRenderer` is strong. Nearly every rain, displacement and film-grain reference is written in GLSL, pmndrs postprocessing is WebGL-only, and the API is still moving: premultiplied alpha changed in r187, and the `PostProcessing`→`RenderPipeline` rename is unverified. Hence the gate: **if the spike (milestone 2) cannot get the rain shader and the final post-processing pass running under R3F 9 with WebGPU and a WebGL2 fallback in two days, ship on `WebGLRenderer`**. Keep the GLSL-to-TSL port as a later Lab write-up.

### Site structure
The site uses one persistent `<Canvas>` in the root layout, marked `aria-hidden`. Every route renders real, prerendered HTML in front of it, and the canvas enhances that HTML.

| Route | Purpose | Immersive layer | Lite / static fallback |
|---|---|---|---|
| `/` Threshold | Name, one-line dual identity, entry to the work | Rain-on-glass hero over one photograph; pointer or touch "wipes the glass"; fog drifts behind the type | A still "rain-streaked" render of the same photograph |
| `/work` Index | All series and photographs | Infinite, velocity-reactive grid with a **Grid / Contact sheet / Map** toggle | Responsive CSS grid with View Transitions |
| `/work/:series` Series | A sequenced set (e.g. "Logging Roads", "Sodium Hours") with a short essay | Horizontal drift with fog-lift reveals | Vertical list |
| `/p/:slug` Photograph | Fullscreen image plus a "field notes" panel: monospace EXIF, date, city-level place, caption, "more like this" | **Darkroom transition** in: the thumbnail inverts to a negative, then develops into the positive | Crossfade |
| `/map` Constellation | Photographs placed by embedding similarity and colour mood | 3D point cloud of thumbnails; drag, plus button and keyboard controls | Clustered HTML lists by mood |
| `/lab` Lab | AI/ML projects, experiments, and how the site itself was built | Monospace "systems" styling, live demos | Static write-ups |
| `/notes` Field notes (optional) | Essays and process notes | None | — |
| `/about`, `/colophon` | Bio; credits for fonts, sound and AI use; accessibility statement | Ambient fog only | — |

The Map toggle on `/work` and the `/map` route share one scene, so the AI layer doubles as navigation, not a separate gimmick. A header **Conditions** control (Overcast / Rain / Night) and a **Sound: off** toggle persist in localStorage. A **Lite mode** switch persists there too, and turns on automatically under `prefers-reduced-motion`, under `Save-Data`, for low GPU tiers, or when the WebGL context is lost.

### Signature interactions
The darkroom transition is the strongest original idea. It turns the analog "film negative" metaphor that won Takamitsu an SOTD into a process: invert, develop, fix. It is built as a TSL or GLSL uniform-driven pass and plays over about 1.2 s with the soft `cubic-bezier(.22,.61,.36,1)` easing.

The other signature interactions:

- **Rain-on-glass:** home hero only, paused when off-screen.
- **Fog-lift reveal:** each image enters under a blur-and-veil that lifts once.
- **Constellation:** the AI engineer's signature.
- **Small details:** a velocity-reactive index, a preloader under one second that resolves into the owner's name in Instrument Serif, and caption typewriter reveals limited to metadata lines.

Motion tokens: 600 ms for interface changes, 1,200 ms for reveals, 20–40 s for ambient loops. No bounce and no elastic easing.

### Image and content pipeline
1. **Export.** Export favourites from the photo app into `content/photos/originals/`, kept outside git or in Git LFS or R2, with location removed at export. On Apple Photos, a "Portfolio" album plus the `osxphotos` CLI allows scripted incremental exports. On Lightroom Classic, use an export preset that strips location data. Both workflows are background knowledge and unverified.
2. **Ingest.** `npm run ingest` is a custom Node + sharp script. It caches by content hash and emits widths of 480, 960, 1600 and 2560 px in AVIF and JPEG, with optional JXL, keeping the P3 ICC profile through `keepIccProfile()`. It also:
   - reads EXIF with exifr and writes back only camera, lens and exposure fields through `withExif()`, never GPS;
   - computes a ThumbHash and a k-means palette;
   - drafts alt text with a vision model, marked `reviewed: false`;
   - computes a CLIP or SigLIP image embedding;
   - writes `photos.json` with typed metadata, validated by a Zod schema.
3. **Curate.** The owner edits titles, captions, series, alt text and the `reviewed` flag directly in JSON or MDX. Keystatic can be added later if a UI helps.
4. **Build and deploy.** Prerender every route, generate an image sitemap and per-photo `ImageObject` JSON-LD with creator, copyright and licence ([Google image license metadata](https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata)), and use each photograph itself as its Open Graph image. Deploy to Cloudflare.

Before the photographs go in, grade them in the art direction: lift the blacks slightly, push greens toward teal, keep artificial light warm. The page should feel moody because the pictures are, not because the CSS darkens them.

### Accessibility budget
**WCAG 2.2 AA is the floor.** On top of that floor:

- 2.3.3 Animation from Interactions (AAA) is honoured through reduced motion and Lite mode.
- **2.5.7 Dragging Movements:** every drag in the canvas and map has button and keyboard equivalents.
- **2.4.11 Focus Not Obscured:** focus stays visible above fog and overlays.
- **1.4.2 Audio Control:** sound is off by default with a visible toggle.
- **2.3.1 Three Flashes:** no lightning.

These criterion numbers come from background knowledge of the WCAG 2.2 spec ([W3C](https://www.w3.org/TR/WCAG22/)).

Every 3D item is mirrored by a real link or button with an `<img alt>`. Arrow keys, Enter and Escape navigate. A polite live region announces photo changes, and focus returns to the thumbnail when a photograph closes.

`prefers-reduced-transparency` is an enhancement only, because Safari does not support it ([web-features](https://web-platform-dx.github.io/web-features-explorer/features/prefers-reduced-transparency)). Under `prefers-contrast: more`, remove grain and fog.

### Performance budget
The LCP element is a real `<img>` of the hero photograph. three.js, R3F and the shaders load lazily after first paint. The canvas size is reserved so it causes no layout shift.

| Metric (p75, mid-tier mobile) | Budget |
|---|---|
| LCP | ≤ 2.0 s |
| INP | ≤ 150 ms |
| CLS | ≤ 0.05 |
| Initial JS before the canvas loads | ≤ 90 KB gzip |
| 3D chunk (three + R3F + scene), lazy | ≤ 250 KB gzip |
| Hero image | ≤ 180 KB AVIF |
| Fonts | ≤ 2 families preloaded, subset |
| Device pixel ratio (DPR) | Capped at 2 on mobile; adapts down to 1 from measured FPS |
| Frame | 60 fps target; render on demand when idle; pause when off-screen or the tab is hidden |

These budgets are deliberately stricter than Google's "good" thresholds (LCP 2.5 s, INP 200 ms, CLS 0.1), which are background knowledge rather than a source checked here. The three.js size estimate of roughly 150–200 KB gzip is also background knowledge.

Capping DPR at 2 cuts fragment work by more than half compared with DPR 3 ([salivity](https://salivity.github.io/three.js/article/three-js-mobile-performance-limit-device-pixel-ratio)). Devices are sorted into GPU tiers with `@pmndrs/detect-gpu`. The fallback ladder is WebGPU → WebGL2 → static HTML with CSS scroll-driven animations.

### AI features, ordered by taste-to-effort
1. **Drafted alt text and captions**, reviewed by a human and labelled as such in the colophon.
2. **"More like this"** from precomputed nearest neighbours in embedding space. It needs no model at runtime.
3. **The Constellation map**, a UMAP of embeddings plus palette clusters, rendered as the 3D navigation.
4. **Natural-language search** ("fog over water", "red door at night"). Image embeddings ship as a float16 binary of about 1 KB per photograph. A quantized text encoder loads through Transformers.js only when the search box gets focus, since it runs to tens of MB. The browser-only approach is demonstrated in the wild ([DEV](https://dev.to/dev48v/i-built-a-text-to-image-search-engine-that-runs-entirely-in-the-browser-55n); [Observable](https://observablehq.com/d/bfb6ee531cab791f)).
5. **An "ask about my work" agent**, deferred. It is the most gimmick-prone and needs rate limits and cost caps.

The Lab write-up on how all of this was built is itself the engineering showcase.

### Ordered milestones
| # | Milestone | Exit criteria |
|---|---|---|
| 1 | **Foundation**: TypeScript, React 19.2, Vite 8, React Compiler, TanStack Start static prerender, ESLint, Cloudflare deploy of a "hello" page | Prerendered HTML deployed; CI green |
| 2 | **Renderer spike** (2 days, timeboxed): R3F 9 + WebGPURenderer + TSL with WebGL2 fallback; a persistent canvas across two routes; a toy rain pass and film-grain pass | Go / no-go on WebGPU vs WebGL recorded in an architecture note |
| 3 | **Design tokens and type**: the Understory and Overcast palettes as CSS custom properties, Instrument Serif/Sans + Plex Mono self-hosted, grain overlay, Conditions toggle | Contrast pairs automatically tested against the AA table |
| 4 | **Ingest pipeline** with 20 placeholder photographs: sharp derivatives, ICC retained, EXIF without GPS, ThumbHash, palette, Zod-validated manifest | `npm run ingest` is idempotent; no GPS in any output (verified with exiftool) |
| 5 | **Static site first**: all routes in Lite mode with View Transitions, image sitemap, JSON-LD, OG images | Lighthouse a11y 100; budgets met with no WebGL at all |
| 6 | **The owner's real photographs**: export, grade, write series essays, review alt text | Every photograph `reviewed: true` |
| 7 | **Persistent canvas and the index**: infinite velocity-reactive grid, keyboard and button parity, GPU tiering, adaptive DPR | INP ≤ 150 ms on a mid-tier Android device |
| 8 | **Signatures**: darkroom transition, fog-lift reveal, rain-on-glass hero, reduced-motion equivalents | Each effect has a documented static fallback |
| 9 | **AI layer**: embeddings and "more like this", then the Constellation map, then lazy natural-language search | Search works offline after the model loads; AI use disclosed |
| 10 | **Sound**: opt-in Tone.js or loop bed per Condition; CC0 clips with licences logged | Off by default; pauses on `visibilitychange` |
| 11 | **Hardening**: real-device testing across iOS 26, Firefox on Linux (WebGL2 path) and Android; screen-reader pass; budget audit | All budgets met; no console errors on fallback paths |
| 12 | **Launch and write-up**: Lab case study of the build, then optional submissions to Awwwards and Codrops | Published |

Building the static, accessible gallery before the canvas (milestones 5–6, before 7–8) is deliberate. It guarantees the site is complete and indexable even if the immersive layer slips. It also turns every later effect into progressive enhancement, which is exactly how the award-winning photographer sites behave.

## Claims to verify before committing code

Several load-bearing claims rest on search snippets or the researchers' prior knowledge rather than primary pages. Settle each with `npm view <pkg> version` or by reading the source before relying on it.

| Claim | Status | Why it matters |
|---|---|---|
| WebGPURenderer falls back automatically to WebGL2 and compiles TSL to GLSL | Background knowledge, not re-read | Basis of the single-codebase renderer plan |
| R3F 9 supports WebGPU through an async `gl` factory | Background knowledge | Spike gate in milestone 2 |
| `PostProcessing` was renamed `RenderPipeline` in r183 | Third-party doc only | Post-processing API calls |
| No three.js r188 by mid-December 2026 | Releases page showed r187 as latest | Version pin |
| React 19.3 made `<ViewTransition>` stable | Blog URL exists; contents unverified | Transition implementation |
| React Compiler wiring via `@rolldown/plugin-babel` on Vite 8 | Third-party guide | Build configuration |
| TanStack Start 1.0 stable date (Oct 2026 vs earlier) | Conflicting snippets | Low; it is stable either way |
| GSAP's current minor (3.13–3.15) and a non-compete clause in its licence | Secondary blogs | Licence review |
| Lenis 1.3.x, Motion 12.x/13, Tone.js 15.x, drei 10.x current minor | Unverified | Version pins |
| Firefox JPEG XL support (157 native vs flag) | Conflicting reports | Whether JXL is worth emitting |
| Firefox 159 shipped scroll-driven animations (27 Oct 2026) | News and DEV posts, not release notes | Low; `@supports` guards it anyway |
| Firefox WebGPU on macOS (145 vs 147) and on Linux/Android | Secondary snippet | Fallback test matrix |
| Unicorn Studio output of about 36 KB gzip | Single roundup | Not in plan |
| Meech213, Léo Parpeix SOTD dates, Messenger's exact award title | Search summaries | Context only |
| Fontshare ITF licence terms; Google Fonts OFL status | Pages not fetched | Licensing for self-hosting |
| osxphotos and Lightroom export workflows; Google Photos API restrictions | Background knowledge | Export step |
| Vercel Hobby non-commercial clause | Background knowledge | Relevant only if prints are sold |
| WCAG 2.2 criterion numbers cited above | Background knowledge of the spec | Audit checklist |
| "No AI-engineer and fine-art photography award winner exists" | Absence of search results | Positioning claim; don't state it publicly |

## Conclusion

The field's own evidence argues against maximalism for this owner. The 3D-world approach wins prizes for developer portfolios, but the photographer sites that win treat WebGL as punctuation. The fusion that appears unclaimed is a photo-first site whose immersive layer is built from the owner's actual expertise. Embedding space becomes the map, and the "darkroom" becomes a shader pipeline. Atmosphere then comes from coherent constraints (a 2% red budget, motion on weather timescales, fog that never sits over text) rather than from effects stacked on top.

The plan's riskiest dependency is the WebGPU-and-TSL bet, so it is timeboxed early with a clean exit to WebGL. Its most valuable sequencing choice is shipping the static, accessible gallery before any canvas exists. If every shader were removed, the site should still stand as a well-graded, well-captioned body of Pacific Northwest photography. Everything immersive is added on top of that.
