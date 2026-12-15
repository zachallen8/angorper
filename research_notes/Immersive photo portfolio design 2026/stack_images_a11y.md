# Stack, image pipeline, content workflow, hosting, accessibility and AI for an immersive WebGL photo portfolio (as of Dec 2026)

Method note: WebFetch could not reach astro.build, nextjs.org, vite.dev or developer.chrome.com from this session (DNS blocked by the sandbox network policy), so findings below come from search-result snippets of primary sources (official blogs and docs) plus secondary coverage. Claims marked "[background]" come from the researcher's prior knowledge (cutoff mid-2026) and were not re-verified this session; the report writer should treat them as lower confidence. The URLs given for them are the canonical spec or docs pages.

## 1. Framework comparison: React 19 + Vite SPA (optionally TanStack Start or React Router 7) vs Next.js 16 vs Astro 6

### Takeaway
All three main options are on mature, stable releases in Dec 2026: React 19.2/19.3, Vite 8 (Rolldown), Next.js 16.x (16.4 is current), Astro 6 (Cloudflare-owned since Jan 2026), and TanStack Start 1.0. For a WebGL-heavy portfolio, the deciding factor is keeping one persistent `<canvas>`/WebGL context across route changes while still emitting prerendered, indexable HTML per photo. The candidates differ like this:
- **Next.js App Router:** a persistent root layout does this natively.
- **React SPA plus a router:** this does it trivially but needs prerendering added for SEO.
- **Astro:** it can do this with `<ClientRouter />` + `transition:persist`, with some caveats.

Given the existing React 19 + Vite 7 codebase, the lowest-friction path is to stay on React + Vite 8, add a router with static prerendering (TanStack Start 1.x or React Router 7 framework mode with `prerender`), and mount a single R3F canvas in the root layout.

### Cited Findings
- **React 19.2** shipped Oct 1, 2025 and added `<Activity>` (visible/hidden modes that hide UI while preserving the state of its children). This is useful for keeping gallery/WebGL subtrees alive offscreen. — [React 19.2 blog](https://www.react.dev/blog/2025/10/01/react-19-2); [InfoQ](https://www.infoq.com/news/2025/10/meta-ships-react-19-2)
- **`<ViewTransition>` status is unclear.**
  - In April 2025 it was canary-only. — [React Labs: View Transitions, Activity](https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more)
  - A React 19.3 post dated Sept 9, 2026 covers ViewTransition, so it may be stable in 19.3. I could not verify this; confirm on react.dev before relying on it. — [React 19.3 blog](https://react.dev/blog/2026/09/09/react-19-3)
- **React Compiler 1.0** went stable Oct 7, 2025 and is "battle tested on major apps at Meta". — [React Compiler v1.0](https://de.react.dev/blog/2025/10/07/react-compiler-1); [InfoQ](https://www.infoq.com/news/2025/12/react-compiler-meta)
- **Vite 8:**
  - Beta came out Dec 2025 and stable on Mar 12, 2026. Rolldown, a Rust bundler, replaces the esbuild+Rollup pair. — [Vite 8 announcement](https://vite.dev/blog/announcing-vite8); [Vite 8 beta](https://vite.dev/blog/announcing-vite8-beta); [InfoQ](https://infoq.com/news/2026/05/vite-v8-rust/)
  - Rolldown 1.0 went stable in May 2026 after an RC in Jan 2026. — [VoidZero: Rolldown 1.0](https://voidzero.dev/posts/announcing-rolldown-1-0)
- **React Compiler on Vite 8:** `@vitejs/plugin-react` v6 dropped its built-in Babel, so the compiler is wired via `@rolldown/plugin-babel` plus a `reactCompilerPreset` helper. This comes from a third-party guide, so verify against official docs. — [recca0120 guide, Apr 2026](https://recca0120.github.io/en/2026/04/14/react-compiler-vite-v6/); [DEV](https://dev.to/recca0120/react-compiler-10-vite-8-the-right-way-to-install-after-vitejsplugin-react-v6-drops-babel-p0i)
- **Next.js 16:**
  - Stable Oct 21, 2025. Turbopack is the default for `next dev` and `next build` (webpack via `--webpack`), and Cache Components (`use cache` + PPR) were introduced. — [Next.js 16 blog](https://nextjs.org/blog/next-16); [upgrade guide](https://nextjs.org/docs/app/building-your-application/upgrading/version-16); [heise](https://heise.de/-10794114)
  - Next.js 16.1 added Turbopack filesystem caching for dev. — [Next.js 16.1](https://nextjs.org/blog/next-16-1)
  - Next.js 16.4 (Nov 2026) recommends Cache Components for every app and says they will become the default in Next.js 17. — [Next.js 16.4](https://nextjs.org/blog/next-16-4); [InfoQ Nov 2026](https://infoq.com/news/2026/11/nextjs-16-4-cache-components)
- **Astro 6:**
  - Release date: stable around Feb–Mar 2026; sources disagree.
    - Netlify's changelog says "out today" on Mar 10, 2026. — [Netlify changelog](https://netlify.com/changelog/2026-03-10-astro-6/)
    - A third-party guide says Feb 10, 2026. — [noqta.tn](https://noqta.tn/en/blog/astro-6-content-first-web-framework-developer-guide-2026)
  - Contents: a redesigned `astro dev` server, Node 22+ required, Vite 7 / Zod 4 / Shiki 4, stable Live Content Collections and CSP API, a built-in Fonts API, and an experimental Rust `.astro` compiler. — [Astro 6 blog](https://astro.build/blog/astro-6); [AlternativeTo](https://alternativeto.net/news/2026/3/astro-6-0-brings-new-astro-dev-built-in-fonts-api-live-content-collections-and-csp-api); [heise](https://heise.de/-11207142)
  - Astro was acquired by Cloudflare in Jan 2026 and remains open source. — [InfoQ](https://www.infoq.com/news/2026/02/astro-v6-beta-cloudflare)
- **Astro view transitions:**
  - `<ClientRouter />` in a shared layout enables client-side routing. `transition:persist` keeps an island's state across navigations, and `transition:persist-props` (Astro ≥4.5) also stops re-render with new props.
  - The docs warn that you must "manually reinitialize scripts or state after navigation" and that CSS animation restarts and iframe reloads cannot be avoided.
  - A persisted `<video>` keeps playing across pages. No doc statement covers WebGL canvases specifically.
  - — [Astro docs: View transitions](https://docs.astro.build/en/guides/view-transitions/)
- **TanStack Start:**
  - 1.0 is stable. — [TanStack Start 1.0 blog](https://tanstack.com/blog/tanstack-start-1-0)
  - One search summary dated it Oct 13, 2026, but RC status was Sept 2025, so the exact stable date is uncertain.
  - It supports SSR, static prerendering (Cloudflare notes this requires `@tanstack/react-start` ≥1.138.0), and SPA/selective-SSR modes per route. — [Cloudflare changelog 2025-12-19](https://developers.cloudflare.com/changelog/2025-12-19-tanstack-start-prerendering)
  - Older Router docs called prerendering a Nitro feature "still exploring best practices". — [TanStack Router static prerendering docs](https://tanstack.com/router/v1/docs/framework/react/start/static-prerendering)
- **What creative devs use:**
  - Awwwards' Portfolio winners listing shows next.js, React, GSAP and Three.js among the most common technology tags. 2026 Portfolio SOTDs include Adcker (May 1, 2026), MERSI (Apr 10, 2026) and Gavin Schneider Productions (Mar 4, 2026), and Bruno Simon's portfolio was Site of the Month, Jan 2026.
  - The listing does not map tags to individual sites. — [Awwwards portfolio winners](https://www.awwwards.com/inspiration_search/winner_category_portfolio/)

### Inferences
- **WebGL persistence:**
  - In any React router (TanStack, React Router 7, Next App Router), put one R3F `<Canvas>` in the root layout outside `<Outlet/>`/`children`. Route components then drive scene state (via zustand or R3F portals/`tunnel-rat`/`View` from drei) instead of remounting the canvas. This is the well-established pattern.
  - In Astro, the equivalent is a `client:only="react"` island with `transition:persist` in the layout. The context and render loop should survive because the DOM node is moved, not recreated, but this is not documented for WebGL. Prototype it before committing.
- **SEO / OG:**
  - A pure Vite SPA serves an empty shell, which is bad for indexability and OG previews on per-photo URLs.
  - TanStack Start static prerender, React Router 7 `prerender`, Next.js `generateStaticParams`/`output: 'export'`, and Astro default SSG all fix this.
  - Next has the most turnkey OG image generation (`opengraph-image.tsx` with `next/og`). Astro and Vite stacks can use satori/`@vercel/og` at build time.
- **Bundle size:**
  - Astro ships zero JS for non-island content. The WebGL island (three.js is roughly 150–200 KB gz [background]) dominates in every framework, so framework overhead differences matter less than lazy-loading three.js after first paint.
  - Next's runtime is the heaviest of the three.
- **Recommendation basis:**
  - (a) Keep React + migrate Vite 7→8, add TanStack Start 1.x (or React Router 7 framework mode) with full static prerender. This gives the least rewrite, full control, and a persistent canvas.
  - (b) If the content/blog side grows, Astro 6 + React island is the most "content-first" choice, with the best default performance and the best image tooling (`astro:assets`).
  - (c) Next.js 16 if deploying to Vercel and wanting built-in OG/image/ISR. Its caching model is in flux (it becomes the default in 17).

### Gaps
- Could not fetch the full release posts. Exact Astro 6 GA date, Astro 6 image/ClientRouter changes, Next 16.4 details, and React 19.3 contents are unverified.
- Was Astro 7 or Next 17 released by Dec 2026? Not found.
- Found no 2026 Codrops case study that names a specific portfolio stack, and no first-hand report confirming WebGL context survival under Astro `transition:persist`.
- React Router 7 framework mode status in late 2026 was not researched.

## 2. TypeScript, Tailwind v4 vs vanilla CSS/CSS Modules, React Compiler

### Takeaway
React Compiler 1.0 is stable and production-ready; enable it. Under Vite 8 it requires the separate Rolldown Babel plugin. No Tailwind 2026 data was retrieved.

### Cited Findings
- React Compiler v1.0 stable (Oct 7, 2025). — [react.dev](https://de.react.dev/blog/2025/10/07/react-compiler-1)
- On Vite 8, use `@rolldown/plugin-babel` + `reactCompilerPreset`, since plugin-react v6 no longer bundles Babel. — [recca0120](https://recca0120.github.io/en/2026/04/14/react-compiler-vite-v6/)
- Astro 6 adopted Zod 4 for content schemas. — [heise](https://heise.de/-11207142)

### Inferences
- Migrate to TypeScript. It is cheap at this stage, and every framework/CMS here (Keystatic config, Astro content schemas, TanStack typed routes) is TS-first. Typed photo metadata schemas (EXIF fields, alt, tags, palette) catch content errors at build time.
- **Tailwind v4 [background]:** released Jan 2025 with an Oxide engine, CSS-first `@theme` config and a first-party `@tailwindcss/vite` plugin. It is fine for UI chrome.
- **Styling split:** for a motion-heavy art site, much styling is bespoke (shaders, GSAP timelines, view-transition CSS). Vanilla CSS with modern features (nesting, `@layer`, container queries, `@property`, scroll-driven animations) or CSS Modules is a reasonable choice. A hybrid (Tailwind for layout/UI, plain CSS for art direction) is common.

### Gaps
- Tailwind's current version (4.x minor) and any 2026 changes were not retrieved.
- No data on React Compiler interplay with R3F's `useFrame` mutation patterns (R3F mutates refs, which the compiler generally tolerates, but unverified).

## 3. Image pipeline: formats, responsive generation, placeholders, color, EXIF, CDNs

### Takeaway
- **Formats:** serve AVIF with a JPEG fallback via `<picture>`/srcset. JPEG XL is now a real option in Chrome (shipped by default in Chrome 155 with a Rust decoder) and Safari, but Firefox support is unclear, so it can only be an additional `<source>`.
- **Processing:** do it at build time with sharp.
  - By default, sharp converts to sRGB and strips everything. Use `keepIccProfile()` to retain Display P3.
  - Use `withExif`/`withExifMerge` to write back only the camera/lens/exposure fields, never GPS.
  - Extract the display metadata into JSON separately, using exifr/exiftool.

### Cited Findings
- **JPEG XL in Chrome:**
  - Chrome is "shipping decoding support for JPEG XL starting from Chrome 155".
  - Chrome 145 earlier had it behind `chrome://flags/#enable-jxl-image-format`.
  - The decoder is jxl-rs, in Rust.
  - JPEG XL was an Interop "investigation area".
  - — [Chrome for Developers: Shipping JPEG XL in Chrome](https://developer.chrome.com/blog/jpeg-xl-in-chrome); [Phoronix Chrome 145](https://phoronix.com/news/chrome-145-released); [The Register, Jan 14 2026](https://www.theregister.com/2026/01/14/google_rekindles_relationship_with_jilted/); [Neowin Chrome 155](https://www.neowin.net/news/google-chrome-155-brings-support-for-jpeg-xl-jxl)
- **JPEG XL in Firefox:** one report says Firefox 157 shipped it natively; another says Firefox still needs a flag. This conflicts. — [corewebvitals.io](https://www.corewebvitals.io/pagespeed/jpeg-xl-core-web-vitals-support)
- **sharp metadata behaviour:**
  - Default is to "convert to the device-independent sRGB colour space and strip all metadata, including any ICC profile".
  - `keepIccProfile()` retains P3/CMYK profiles and avoids colour transformation where possible.
  - `withExif()` sets EXIF and ignores the input's.
  - `keepExif()` keeps the input EXIF.
  - — [sharp output API](https://sharp.pixelplumbing.com/api-output); [sharp changelog](https://sharp.pixelplumbing.com/changelog); [sharp PR #3856](https://github.com/lovell/sharp/pull/3856)
- **Vercel image optimization:**
  - New opt-in pricing is $0.05 per 1K transformations, $0.40 per 1M cache reads and $4.00 per 1M cache writes; the legacy model was $5 per 1,000 source images.
  - Exceeding included usage no longer pauses deployments.
  - — [Vercel changelog](https://vercel.com/changelog/faster-transformations-and-reduced-pricing-for-image-optimization); [Vercel limits & pricing](https://vercel.com/docs/image-optimization/limits-and-pricing)
- Cloudflare Images defaults all users to an Images Free plan. Rate figures were not retrieved. — [Cloudflare Images pricing](https://developers.cloudflare.com/images/pricing)

### Inferences
- **AVIF [background]:** Baseline "widely available" (Chrome 85+, Firefox 93+, Safari 16.4+ fully). Ship it as the primary format; ~50% smaller than JPEG at equal quality is typical.
  - AVIF and JXL both support wide gamut/HDR. Encode with the P3 ICC retained, or tag the color space (nclx).
  - Verify that P3 output actually renders as P3 in Safari/Chrome on wide-gamut displays. This is a common pitfall; test it.
- **Build-time tooling:**
  - **Vite/React:** `vite-imagetools` ([background], query-param directives like `?w=400;800;1600&format=avif;jpg&as=picture`). Or, preferable for a photo library, a custom Node script using sharp. The script reads `/photos/originals`, emits widths (e.g. 480/960/1600/2560) in AVIF + JPEG (and optionally JXL), and writes a manifest JSON with dimensions, ThumbHash, dominant palette, EXIF display fields and alt text. This decouples heavy processing from `vite build` and caches by content hash.
  - **Astro:** `astro:assets` `<Picture>` handles srcset/formats natively.
  - **Next:** `next/image` relies on a runtime optimizer (Vercel billing above), or `unoptimized` with a static export.
- **Placeholders [background]:**
  - ThumbHash (Evan Wallace, 2023) is ~25 bytes, encodes aspect ratio and alpha, and gives better color fidelity than BlurHash. That makes it the better choice for photos.
  - BlurHash needs a canvas decode.
  - Alternatively, use a 16–32 px base64 AVIF/WebP LQIP.
  - In a WebGL gallery, the ThumbHash can also be decoded into a tiny texture for instant shader placeholders.
- **EXIF strategy:** read with exifr/exiftool at ingest → store camera, lens, focal length, aperture, shutter, ISO and date in the manifest → output images either fully stripped plus ICC, or with a minimal EXIF via `withExif`. Never emit GPS (IFD3).
- **Large originals:**
  - Keep camera originals out of git, or use Git LFS / object storage such as R2/S3. Commit only the manifest and, optionally, a 2560–3000 px master. Generated derivatives can be build artifacts or uploaded to R2.
  - Cloudflare's 25 MiB per-file static asset limit (section 5) also argues against deploying originals.
- **CDN vs static:**
  - For a solo portfolio of a few hundred photos, static build-time derivatives on a CDN host is cheapest and fully under control.
  - Image CDNs (Cloudflare Images/Transformations, imgix, Cloudinary, Bunny Optimizer) pay off when the photo count is large, or when you want on-the-fly crops for WebGL texture sizes.

### Gaps
- Exact caniuse percentages for AVIF/JXL in Dec 2026 and Safari's JXL status (Safari 17+ supported JXL as of 2023 [background]) were not fetched.
- Cloudflare Images, imgix, Cloudinary and Bunny current prices were not retrieved.
- vite-imagetools current version not verified.

## 4. Getting photos in: export workflows and CMS options

### Takeaway
For a solo photographer-developer, a git/folder-based workflow is simplest and most robust: export favorites, run an ingest script, commit the manifest. Optionally add Keystatic (git-based, TS config, good with Astro/Next) for a UI to edit captions/alt/tags. Sanity or Payload are overkill unless collaboration or a hosted asset pipeline is wanted.

### Cited Findings
- **Comparisons:** these come from vendor-biased comparison sites (Lucky Media sells Sanity/Tina services; Wisp sells its own CMS). — [Lucky Media: Keystatic vs Tina](https://www.luckymedia.dev/compare/keystatic-vs-tina-cms); [Lucky Media: Sanity vs Keystatic](https://www.luckymedia.dev/compare/sanity-vs-keystatic); [Wisp: Tina vs Keystatic](https://www.wisp.blog/compare/tina/keystatic)
  - **TinaCMS:** strong click-to-edit visual preview, but needs dev setup, is single-user per document, and Tina Cloud is a SaaS dependency.
  - **Keystatic:** good developer control, TypeScript config, strong fit for Astro/Next, but no live preview.
  - **Sanity:** most flexible, real-time collaboration, but its Studio can overwhelm and the setup is heavier.
- Astro 6 Live Content Collections are stable (runtime-fetched content), alongside build-time Content Layer collections. — [AlternativeTo](https://alternativeto.net/news/2026/3/astro-6-0-brings-new-astro-dev-built-in-fonts-api-live-content-collections-and-csp-api)

### Inferences
- **Export paths [background, not verified this session]:**
  - **Apple Photos:** use a "Portfolio" album plus Export Unmodified Original or Export as JPEG/HEIC with location info unchecked. Or use the open-source `osxphotos` CLI (`osxphotos export --album Portfolio --exiftool`) for scripted incremental exports with keywords/captions. A macOS Shortcut can automate the album export to a repo folder.
  - **Lightroom Classic:** an Export preset (sRGB or Display P3, long edge ~3000 px, "Remove Location Info" checked, metadata "All except camera raw & location"). Publish Services can sync to a hard-drive folder inside the repo.
  - **Lightroom (cloud):** has an API; Google Photos API access was restricted in 2025 (Library API scopes limited to app-created content; Picker API for user selection). Google Photos is the weakest automation source: use Google Takeout or manual download.
- **Recommended pipeline:**
  1. Export to `content/photos/originals/<slug>.jpg`.
  2. `pnpm ingest` runs sharp for derivatives, exifr for metadata, ThumbHash, a palette, a vision-model alt-text draft and a CLIP embedding, and writes `photos.json` (or a per-photo `.json`/`.mdx`) for human review.
  3. Commit, which triggers a CI build and deploy.
  4. Keystatic or a simple local admin page can edit the JSON fields.
- **Payload 3** (Next-native, self-hosted) suits you only if you also want Next.js and a DB. Not needed here.

### Gaps
- Did not verify current osxphotos version, Google Photos API 2025/2026 restrictions, or Lightroom API status.
- Keystatic/Tina/Payload current versions not retrieved.

## 5. Hosting: Vercel, Netlify, Cloudflare

### Takeaway
A static/prerendered portfolio fits all three. Cloudflare (Workers static assets/Pages, now also Astro's owner) has the most generous free egress and R2 for originals, but caps individual files at 25 MiB. Vercel is the best fit for Next.js and charges for runtime image optimization.

### Cited Findings
- **Cloudflare Workers static assets:**
  - 25 MiB max per file, Free and Paid.
  - Since Sept 2, 2025, 100,000 assets per version on paid plans (20,000 on free); requires Wrangler ≥4.34.0.
  - — [Cloudflare changelog 2025-09-02](https://developers.cloudflare.com/changelog/2025-09-02-increased-static-asset-limits/); [Workers limits](https://developers.cloudflare.com/workers/platform/limits)
- **Cloudflare Pages:**
  - 25 MiB per asset.
  - Up to 100,000 files on paid plans with `PAGES_WRANGLER_MAJOR_VERSION=4`; an older page still says 20,000.
  - — [Pages limits](https://developers.cloudflare.com/pages/platform/limits)
- Vercel image optimization pricing: see section 3. Hobby usage is included within limits. — [Vercel docs](https://vercel.com/docs/image-optimization/limits-and-pricing)
- Netlify supports Astro 6 out of the box (Mar 10, 2026). — [Netlify changelog](https://netlify.com/changelog/2026-03-10-astro-6/)

### Inferences
- **File counts:** 300 photos × 4 widths × 3 formats = 3,600 files, well within limits. At ~1,500+ photos with JXL added, the free Cloudflare 20k cap becomes relevant. Then use R2 or an image CDN.
- **Commercial use:** Vercel Hobby is for non-commercial use only [background]. A personal portfolio is fine; selling prints is arguably commercial.
- **Bandwidth:** image-heavy sites burn it. Cloudflare's no-egress-fee model is the safest for unexpected traffic, e.g. going viral on HN.

### Gaps
- Netlify's current credit-based pricing and bandwidth limits, and Vercel Hobby bandwidth caps, were not retrieved.

## 6. Accessibility and SEO for an immersive WebGL portfolio

### Takeaway
- **Motion and modes:** honor `prefers-reduced-motion` everywhere, including shaders, GSAP and Lenis/smooth scroll. Provide a persistent "lite/static mode" toggle that renders the same prerendered semantic HTML gallery without WebGL. Treat that HTML as the canonical, indexable content, with WebGL as progressive enhancement.
- **`prefers-reduced-transparency`:** works only in Chromium (Chrome 118+). Safari doesn't support it and Firefox has it behind a flag, so use it as an enhancement only.
- **SEO:** use image sitemaps plus ImageObject/license structured data.

### Cited Findings
- **`prefers-reduced-transparency` support:**
  - Chrome shipped it in Chrome 118.
  - Safari doesn't support it (WebKit position "unknown (concerns: privacy)").
  - Firefox has it implemented but "off by default".
  - — [Chrome blog](https://developer.chrome.com/blog/css-prefers-reduced-transparency); [web-features explorer](https://web-platform-dx.github.io/web-features-explorer/features/prefers-reduced-transparency); [Bugzilla 1736914](https://bugzilla.mozilla.org/show_bug.cgi?id=1736914); [caniuse](https://caniuse.com/wf-prefers-reduced-transparency)
- **Google image SEO:**
  - Image sitemaps can be separate or combined, with up to 1,000 `<image:image>` per `<url>`.
  - License metadata uses ImageObject `license` + `acquireLicensePage` (or IPTC Licensor URL) and must be added for every instance of an image.
  - Validate with the Rich Results Test; sitemaps can be submitted via the Search Console Sitemap API.
  - — [Google image SEO best practices](https://developers.google.com/search/docs/appearance/google-images); [Image sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps); [Image license metadata](https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata)
- Astro's ClientRouter cannot avoid CSS animation restarts during transitions, which is relevant for reduced-motion design. — [Astro docs](https://docs.astro.build/en/guides/view-transitions/)

### Inferences
- **WCAG 2.2 [background]:** criteria directly relevant, from the [W3C WCAG 2.2 spec](https://www.w3.org/TR/WCAG22/):
  - 2.2.2 Pause, Stop, Hide (A) for auto-moving content longer than 5 s.
  - 2.3.3 Animation from Interactions (AAA, but best practice) for parallax/scroll-driven motion.
  - 2.3.1 Three Flashes (A) for shader effects.
  - 2.1.1 Keyboard (A) and 2.1.2 No Keyboard Trap.
  - 2.4.7 Focus Visible.
  - 2.4.11 Focus Not Obscured (new in 2.2, AA), which matters with fixed overlays/cursors.
  - 2.5.7 Dragging Movements (new in 2.2, AA): any drag-to-explore WebGL gallery needs a single-pointer/button alternative.
  - 1.1.1 Non-text Content (alt text).
- **Canvas a11y pattern:**
  - Mark the WebGL `<canvas>` as decorative/`aria-hidden="true"`.
  - Mirror each 3D item with a real DOM element (a `<a>`/`<button>` with `<img alt>` or a label) positioned in a visually hidden or overlay layer, in a logical tab order.
  - Map Arrow keys/Enter/Escape to gallery navigation.
  - Announce photo changes via an `aria-live="polite"` region.
  - On route change, move focus to the new page `<h1>` or main region, and restore focus to the thumbnail on close.
  - `@react-three/a11y` exists for R3F [background; maintenance status unverified].
- **Lite mode:**
  - Auto-enable when `prefers-reduced-motion: reduce`, on `navigator.hardwareConcurrency`/`deviceMemory` heuristics, on `Save-Data`, or when the WebGL context fails or is lost.
  - Persist the user's choice in localStorage.
  - Default to lite and hydrate WebGL after LCP, so LCP is a real `<img>` (good for Core Web Vitals).
- **AI alt text:**
  - Generate drafts at ingest with a vision model. Store them with a `reviewed: false` flag and have the human review them.
  - For art photography, the photographer's intent matters, so the AI draft is a starting point. Keep alt concise (≈125 chars) and put the longer description in a caption/`aria-describedby`.
- **SEO:**
  - Per-photo prerendered pages with a unique title/description.
  - OG image = the photo itself, at a 1200 px derivative.
  - `ImageObject` JSON-LD with `creator`, `creditText`, `copyrightNotice`, `license`, `contentLocation` (city-level only, if any), `exifData` optional.
  - An image sitemap generated from the manifest.

### Gaps
- Did not fetch the WCAG 2.2 text or MDN pages this session; SC numbers are from background knowledge.
- No 2026 survey on how award-winning WebGL portfolios score on accessibility.

## 7. Tasteful AI features for an AI engineer's portfolio

### Takeaway
Fully client-side semantic search is feasible:
1. Precompute CLIP/SigLIP image embeddings at build time.
2. Ship them as a small binary or JSON file.
3. Encode only the text query in-browser with a quantized text encoder via Transformers.js (ONNX Runtime Web/WebGPU), or via a tiny serverless endpoint.

Combined with AI-drafted alt text and color/mood clustering that drives the WebGL layout, this showcases the owner's skill without gimmickry.

### Cited Findings
- **In-browser search examples:**
  - A text-to-image search engine running entirely in a browser tab with Transformers.js on ONNX Runtime. — [DEV: text-to-image search in the browser](https://dev.to/dev48v/i-built-a-text-to-image-search-engine-that-runs-entirely-in-the-browser-55n)
  - An Observable notebook computes CLIP image and text embeddings in-browser with Transformers.js. — [Observable](https://observablehq.com/d/bfb6ee531cab791f)
  - The older openai-clip-js project notes the float32 model files are ~4× larger than needed, and recommends Transformers.js with quantized models. — [openai-clip-js](https://github.com/josephrocca/openai-clip-js)
- Personal photo semantic search on ~30k photos exported at 480 px long edge. — [W&B: Semantic search engine for my photos](https://wandb.ai/pcuenq/photo-finder/reports/Creating-a-Semantic-Search-Engine-for-My-Photos--VmlldzoyMDE2NzQ3)
- Server-side variant: CLIP via Transformers.js + Postgres vector search with cosine distance, also enabling near-duplicate/"more like this". — [Neon CLIP image search guide](https://neon.com/guides/clip-image-search.md)

### Inferences
- **Feature ideas, in order of taste-to-effort:**
  1. AI-drafted, human-edited alt text and captions.
  2. "More like this" using precomputed embedding nearest neighbours. This needs no runtime model.
  3. Color/mood map: k-means palettes or a UMAP of embeddings laid out as a 3D WebGL constellation, so the AI becomes the spatial navigation itself.
  4. Natural-language search ("foggy mornings", "red doors"), with the query encoded client-side or by an edge function.
  5. An "ask about my work" agent grounded on the manifest (EXIF, captions, essays) via a small serverless LLM call. It needs rate limiting and cost caps, and is the most gimmick-prone.
- **Hosting AI pieces:** for a few hundred photos, 512-d float16 embeddings ≈ 1 KB each, so it is trivially shippable. A query-side text encoder (quantized CLIP text tower) is tens of MB [background], which is acceptable only when lazy-loaded on search focus. Otherwise use an edge function with an embedding API.
- **Labeling:** label AI-generated content transparently, e.g. "alt text drafted by a vision model, reviewed by me".

### Gaps
- Did not find specific named 2025–2026 photography portfolios that ship semantic search or an "ask my work" agent. Current examples remain unverified.
- Current Transformers.js version (v3 with WebGPU as of 2024–2025 [background]) and SigLIP2/MobileCLIP2 ONNX availability not verified.
