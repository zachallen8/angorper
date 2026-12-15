# Immersive web tech for a WebGL/WebGPU photo/art portfolio (state as of Dec 2026)

Method note: about 17 tool calls (web searches plus 2 successful primary-source fetches). The three.js GitHub releases page was fetched directly. Two secondary sites (threejsresources.com, utsubo.com) could not be fetched because they are outside this cloud session's allowed network domains, so claims from them come only from search snippets. Many search results were 2026 blog posts from small sites that I could not verify. Where a claim rests on prior knowledge (before mid-2026) and not on a source checked this session, it is labelled as such under Inferences or Gaps.

## 1. Three.js version, WebGPURenderer + TSL, WebGPU browser support, WebGL2 fallback

### Takeaway
The latest three.js is **r187, released 30 Oct 2026**. Almost all active development now goes into WebGPURenderer and TSL. WebGPU ships by default in Chrome/Edge, in Safari 26 (macOS, iOS and iPadOS), and in Firefox on Windows and macOS. Firefox on Linux and Android is still partial. Custom GLSL `ShaderMaterial` code does not carry over to WebGPURenderer and has to be rewritten in TSL.

### Cited Findings
- Recent releases (from the official GitHub releases page): **r184 (16 Apr)**, **r185 (1 Jul)**, **r186 (24 Sep)** and **r187 (30 Oct)**. r187 is the latest. — [three.js GitHub releases](https://github.com/mrdoob/three.js/releases)
- r187 WebGPURenderer changes: parallel pipeline compilation in `compileAsync()`, depth-only render targets, and fixes for ArrayCamera with reversed depth. — [three.js releases](https://github.com/mrdoob/three.js/releases)
- r186: `compileComputeAsync()`, a DirectRenderPipeline, blend color and alpha for materials, shared depth textures across passes, dynamic swapping of the lighting system, and TSL `updateBefore`/`updateAfter` for compute stages. — [three.js releases](https://github.com/mrdoob/three.js/releases)
- r185: WebGPURenderer gains rendering to texture arrays and WebXR support, better surfacing of GPU errors and WGSL diagnostics, and a TSL `storageTexture3D`. — [three.js releases](https://github.com/mrdoob/three.js/releases)
- r183 (0.183.0, Feb 18 2026). r184 made `compileAsync()` non-blocking on WebGPURenderer and lets node materials run on WebGLRenderer through a compatibility layer. r187 added clustered lighting and changed premultiplied alpha in WebGPURenderer. — search snippet of [utsubo "Three.js Latest Version: r187"](https://www.utsubo.com/blog/threejs-2026-what-changed) (secondary, not fetched)
- One analysis of r187 found that about 8 in 10 changed core lines were in the WebGPU renderer and TSL code. — [sirocco18.jp r187 analysis](https://sirocco18.jp/journal/en/threejs-r187.html)
- **Migration cost:** WebGPURenderer does not support `ShaderMaterial`, `RawShaderMaterial` or `onBeforeCompile` on either backend. Custom shaders must be rewritten in TSL, imported from `three/tsl`. — [utsubo migration checklist (snippet)](https://www.utsubo.com/blog/webgpu-threejs-migration-guide)
- In the WebGPU path, post-processing is done with TSL nodes such as `FilmNode` and `BloomNode` (in `three/addons/tsl/display/`). The official manual has a page "Post-Processing with WebGPURenderer". — [threejs.org manual](https://threejs.org/manual/en/webgpu-postprocessing.html)
- A secondary source says `PostProcessing` was renamed **`RenderPipeline` in r183**, with the old name kept as a deprecated wrapper. Treat this as unverified. — [third-party TSL doc on jsDelivr](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/webgpu-threejs-tsl/docs/post-processing.md)
- A claim that "Three.js 1.0" has shipped does not match the official r-numbering and should be treated as unreliable. — [multiwaresolutions blog](https://multiwaresolutions.com/blog/3d-web-webgpu-threejs-2026) vs [GitHub releases](https://github.com/mrdoob/three.js/releases)
- **WebGPU browser support:**
  - web.dev announced that "WebGPU is now supported in major browsers". — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers)
  - **Safari 26** (Sep 2025) enabled WebGPU by default on macOS Tahoe, iOS 26, iPadOS 26 and visionOS. All iOS browsers use WebKit, so Chrome and Firefox on iOS follow Safari. Devices that cannot update to iOS 26 get no WebGPU in any browser. — [kishan.design WebGPU support 2026](https://www.kishan.design/read/webgpu-browser-support-2026); [threejsresources (snippet)](https://threejsresources.com/webgpu/browser-support)
  - **Firefox:** Windows since **141**, Apple Silicon on macOS 26 since **145**, and all macOS versions since **147** (one source). Linux and Android only in pre-release builds per the latest reports. — [threejsresources (Nov 2026, snippet)](https://threejsresources.com/webgpu/browser-support); [Wikipedia WebGPU](https://en.wikipedia.org/wiki/WebGPU)
  - Chrome/Edge: on by default on desktop since Chrome 113 (2023) and on Android since Chrome 121. — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers) (the version numbers are prior knowledge consistent with this page; not re-checked this session)

### Inferences
- For a portfolio started in Dec 2026, the sensible choice is **three r187 with `WebGPURenderer` from `three/webgpu`**, writing all custom effects in TSL. When WebGPU is unavailable (older iOS, Linux/Android Firefox, blocklisted GPUs), WebGPURenderer falls back automatically to a WebGL2 backend, and TSL compiles to both WGSL and GLSL, so one codebase covers both. (The automatic fallback is documented three.js behaviour known from before mid-2026. The r184 note about node materials running on WebGLRenderer supports it, but I did not re-read the docs this session.)
- If the team already has a lot of GLSL (Shadertoy ports, Codrops demos, pmndrs postprocessing), staying on `WebGLRenderer` is still fully valid and is the lower-risk option. The trade-off is giving up the direction most new three.js work is taking.
- Expect API churn. Changes like premultiplied alpha (r187) and the RenderPipeline rename show WebGPURenderer is not frozen, so pin the exact `three` version.

### Gaps
- I could not fetch caniuse for exact global WebGPU coverage percentages.
- I could not confirm whether three.js has published an r188 in Nov or Dec 2026. The releases page showed r187 as the latest when fetched.

## 2. React Three Fiber / drei with React 19; alternatives

### Takeaway
R3F **v9 pairs with React 19**. The latest 9.x appears to be **9.6.x**, and **v10 is in alpha or canary**, with WebGPU support as the motivation. drei v10 is the React 19 line. Outside the React stack, the alternatives sort by job: OGL and Pixi for lightweight 2D or image shaders, Babylon for a full engine, and Unicorn Studio, Spline and Rive for designer tools with no code.

### Cited Findings
- `@react-three/fiber@8` pairs with React 18 and `@react-three/fiber@9` pairs with React 19. — [R3F v9 migration guide](https://r3f.docs.pmnd.rs/tutorials/v9-migration-guide); [R3F installation](https://r3f.docs.pmnd.rs/getting-started/installation)
- A release tracker for 9.5.0 lists 9.6.0 and 10.0.0 canaries as newer releases. — [newreleases.io @react-three/fiber 9.5.0](https://newreleases.io/project/npm/@react-three/fiber/release/9.5.0)
- `@react-three/fiber@10.0.0-alpha.5` exists on npm as a pre-release. — [socket.dev](https://socket.dev/npm/package/@react-three/fiber/overview/10.0.0-alpha.5)
- drei 10.x is in use with React 19.1. — [drei issue #2430](https://github.com/pmndrs/drei/issues/2430)
- Unicorn Studio is a layer-based WebGL design tool, closer to Figma or Photoshop than to node editors. More layers mean more draw calls, texture reads and GPU cost. One roundup cites about 36 KB gzipped output (unverified). — [Codrops "WebGL for Designers" (4 Mar 2026)](https://tympanus.net/codrops/2026/03/04/webgl-for-designers-creating-interactive-shader-driven-graphics-directly-in-the-browser/); [uxtools](https://uxtools.kit.com/posts/webgl-for-software-designers)
- Spline is a browser-based, collaborative 3D design tool that needs no code. Rive is built for state-machine-driven interactive animation. — [toolradar Spline vs Rive](https://toolradar.com/compare/spline-vs-rive); [LottieFiles motion tools 2026](https://lottiefiles.com/blog/design-guides-and-tips/best-motion-design-tools-ranked-by-use-case)
- Three.js vs Babylon.js vs PlayCanvas 2026 comparison. — [utsubo comparison (not fetched)](https://www.utsubo.com/blog/threejs-vs-babylonjs-vs-playcanvas-comparison)

### Inferences
- **R3F v9 with WebGPU:** in v9, WebGPU is used through an async `gl` factory that returns `new WebGPURenderer(...)`, and support is expected to improve in v10. This is prior knowledge, not re-verified. A production portfolio in Dec 2026 should use v9 stable unless the team accepts alpha risk.
- When each alternative fits (prior knowledge, not re-verified):
  - **OGL** suits a minimal, about 30 KB WebGL library for full-screen image shaders and flowmap distortions. Codrops has used it for "Mouse Flowmap Deformation with OGL". — [Codrops author page](https://tympanus.net/codrops/author/robin)
  - **PixiJS v8** suits 2D sprite and filter work (displacement filters on photos) and has its own WebGPU and WebGL renderers.
  - **Babylon.js** suits teams that want a full engine with an inspector and mature WebGPU support. It is heavier than a portfolio needs.
  - **curtains.js** is no longer actively developed. Its author's successor, **gpu-curtains** (WebGPU-only), maps DOM images to planes. Treat its maturity as unverified.
  - **Unicorn Studio and Spline** suit hero sections a designer owns. Embed them, then lazy-load.
  - **Rive** suits interactive UI and illustrated motion, not photo shaders.

### Gaps
- Exact current versions of drei, PixiJS v8.x, OGL, Babylon.js (9.x?) and Spline runtime were not confirmed. Run `npm view <pkg> version`.
- I did not confirm the status of gpu-curtains or curtains.js this session.

## 3. Shader techniques: rain on glass, fog, grain/halation, chromatic aberration, displacement transitions, post-processing

### Takeaway
These effects are well established and many open-source references exist. Most are GLSL or WebGL. For WebGPURenderer they must be ported to TSL, where three.js already ships film and bloom nodes. pmndrs `postprocessing` remains WebGL-only.

### Cited Findings
- **Rain on glass:** Codrops "Rain & Water Effect Experiments" (Lucas Bebber, Nov 2015) is the classic technique. Drops are rendered to a separate canvas as normal-map-like textures and used to refract a background photo. Large and small drops are drawn on separate canvases and trails erase condensation. Its license allows personal and commercial use but not resale as-is. — [Codrops article](https://tympanus.net/codrops/2015/11/04/rain-water-effect-experiments/)
- `raindrop-fx` is an optimised rain-on-glass effect for WebGL2 on npm, inspired by the Codrops repo. — [npm raindrop-fx](https://www.npmjs.com/package/raindrop-fx)
- There is a small three.js rain-on-window fragment shader walkthrough on DEV. — [DEV / NordicBeaver](https://dev.to/nordicbeaver/making-rain-animation-with-webgl-shaders-in-threejs-4ic5)
- **Displacement and ripple image transitions:**
  - Codrops "WebGL Distortion Hover Effects" (2018) blends between images through a displacement map. — [Codrops 2018](https://tympanus.net/codrops/2018/04/10/webgl-distortion-hover-effects/)
  - Codrops covers motion hover effects with image distortions and RGB shift (2019). — [Codrops ?p=44003](https://tympanus.net/codrops/?p=44003)
  - Codrops "Interactive WebGL Hover Effects" (2020). — [Codrops 2020](https://tympanus.net/codrops/2020/04/14/interactive-webgl-hover-effects/)
  - Codrops "Liquid Distortion Effects". — [Codrops ?p=32454](https://tympanus.net/codrops/?p=32454)
- A TSL rewrite of a hover ripple (z-displacement centred on the cursor), with source on GitHub. — [DEV / zenoplex "Learning shader effect with three.js TSL"](https://dev.to/zenoplex/learning-shader-effect-with-threejs-tsl-4d93)
- **Film grain and bloom in WebGPU:**
  - `FilmNode` (intensity, grayscale option) and `BloomNode` are TSL addons. — [threejs.org WebGPU post-processing manual](https://threejs.org/manual/en/webgpu-postprocessing.html)
  - Users have reported visible granulation in the WebGPU BloomNode. — [three.js forum](https://discourse.threejs.org/t/how-to-remove-webgpu-bloomnode-grain/72711)
  - Forum thread on three.js and WebGPU post-processing effects. — [three.js forum](https://discourse.threejs.org/t/three-js-webgpu-post-processing-effects/87390.md)
- **pmndrs postprocessing:** merges multiple effects into a single shader pass and should not be mixed with three's `EffectComposer`. I found no evidence of WebGPU support. — [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing); [react-postprocessing](https://github.com/pmndrs/react-postprocessing)

### Inferences
- These recipes are standard practice and come from prior knowledge, not re-verified this session.
  - **Rain on glass:** a modern approach uses a procedural drop field (Shadertoy "Heartfelt" by BigWings is the common reference), computes per-pixel UV offset from the drop normal, and samples a blurred mip of the photo for fogged areas and a sharp sample inside drops.
  - **Fog/mist:** over 2D photos, screen-space fog is usually layered fbm noise scrolling over time, masked by an (optional) depth map, which can come from a depth-estimation model output stored as a texture. In 3D scenes, use `scene.fog` or height fog. True raymarched volumetric fog is expensive on mobile.
  - **Grain:** add hash or blue-noise grain in a final pass after tone mapping, at about 0.03 to 0.08 amplitude, re-seeded per frame.
  - **Halation:** threshold the highlights, blur them, tint red-orange and add them back. This is a bloom variant.
  - **Light leaks:** composite pre-rendered video or textures additively, or use animated gradient noise.
  - **Chromatic aberration:** apply a radial RGB channel offset scaled by distance from centre.
  - **Order:** combine all of these into one final pass (an uber-shader) to save fill-rate.
- For the WebGL path in R3F, `@react-three/postprocessing` provides Noise, Bloom, ChromaticAberration and Vignette out of the box.

### Gaps
- I found no 2025-26 Codrops tutorial specifically on rain-on-glass or fog with TSL or WebGPU. Searching Codrops for "TSL" might surface newer pieces.
- I found no source on whether pmndrs postprocessing v7 or later has a WebGPU branch.

## 4. Scroll and motion: CSS scroll-driven animations, View Transitions, GSAP, Lenis, Motion

### Takeaway
CSS scroll-driven animations reached **cross-browser support with Firefox 159 (Oct 2026)**. Same-document View Transitions are Baseline (Oct 2025). Cross-document View Transitions are still only partial in Firefox. **GSAP and all its plugins, including ScrollTrigger and SplitText, are free for commercial use since 30 Apr 2025**, under a proprietary no-charge licence, not MIT. Motion is on v12.x, and a v13 upgrade section exists in its docs.

### Cited Findings
- **CSS scroll-driven animations:**
  - Firefox 159 (released 27 Oct 2026) enabled them by default, after years behind `layout.css.scroll-driven-animations.enabled` (since Firefox 111). The core feature is now Baseline. — [lavx news](https://news.lavx.hu/article/firefox-159-enables-css-scroll-driven-animations-completing-baseline-support-across-major-browsers); [DEV "Baseline at last"](https://dev.to/richicodes/scroll-driven-animations-are-baseline-at-last-3c8g)
  - Safari shipped them in Safari 26 (Sep 2025). One source says Safari 26.4 moved them to the compositor thread. — [cssawwwards guide 2026](https://cssawwwards.com/blog/css-scroll-driven-animations-guide-2026)
  - Chrome has supported them since Chrome 115 (2023). This is prior knowledge, not re-verified.
  - Authoring caveats: use `@supports (animation-timeline: scroll())`, put `animation-timeline` after the `animation` shorthand, and give Firefox a non-zero `animation-duration`. `timeline-scope` support may be less consistent. — [whoooop.co.uk](https://whoooop.co.uk/blog/css-scroll-driven-animations); [cssawwwards](https://cssawwwards.com/blog/css-scroll-driven-animations-guide-2026)
- **View Transitions:**
  - Same-document View Transitions became Baseline Newly Available on 16 Oct 2025, when Firefox 144 shipped them. — [web.dev](https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available?hl=en)
  - Cross-document (MPA) View Transitions: Chrome since 126 and Safari since 18.2 (prior knowledge). In Firefox, caniuse shows partial support from 144 through about 161, and Mozilla bug 1860854 tracks MPA support. — [caniuse cross-document](https://caniuse.com/cross-document-view-transitions); [Mozilla bug](https://bugzilla.mozilla.org/show_bug.cgi?id=2001878)
  - Firefox's initial same-document implementation lacked view transition types. — [Mozilla bug 1985809](https://bugzilla.mozilla.org/show_bug.cgi?id=1985809)
  - The Chrome team summarised the 2025 changes. — [Chrome blog](https://developer.chrome.com/blog/view-transitions-in-2025)
- **GSAP:**
  - The GitHub README says "100% free, including every plugin… even for commercial use." — [greensock/GSAP](https://github.com/greensock/GSAP)
  - It became free on 30 Apr 2025 after the Webflow acquisition. — [motionkit](https://motionkit.io/blog/gsap-is-free-what-it-means-for-wordpress)
  - Webflow integrates GSAP interactions natively, including SplitText and ScrollTrigger. — [gsap.com/resources/Webflow](https://gsap.com/resources/Webflow/)
  - **Licence caveat:** the licence is a proprietary "no charge" standard licence, not MIT. Webflow retains the IP and you cannot remove branding notices. It reportedly includes a non-compete clause barring use in a competing visual animation builder. — [zumkai (Aug 2026)](https://zumkai.com/en/post/gsap-free-license)
  - Version: one source says 3.15 shipped in 2026, and another references the SplitText rewrite in 3.13. — [zumkai](https://zumkai.com/en/post/gsap-free-license); [artofstyleframe](https://artofstyleframe.com/blog/gsap-2026-free-license-whats-new/)
- **Motion (formerly Framer Motion):**
  - A tracker lists 12.31.3, and unpkg shows `motion@12.42.2`. — [releasealert](https://releasealert.dev/github/motiondivision/motion); [unpkg motion@12.42.2](https://unpkg.com/motion@12.42.2/README.md)
  - The upgrade guide contains a 13.0 section that deprecates internal APIs. — [motion.dev upgrade guide](https://motion.dev/docs/upgrade-guide)
  - Motion has over 10M monthly npm downloads. — [motion.dev](https://www.motion.dev)
- A 2026 opinion piece argues for an immersive stack of Lenis and GSAP. — [Adamarant](https://adamarant.com/en/blog/immersive-web-stack-in-2026-lenis-gsap-and-what-to-skip)

### Inferences
- Recommended split:
  - Use **CSS scroll-driven animations** for simple DOM reveals and parallax. They run off the main thread and degrade gracefully behind `@supports`.
  - Use **GSAP ScrollTrigger** (or Lenis scroll progress) to drive WebGL uniforms, because shader uniforms need JS-side scroll values.
  - Use **View Transitions** for gallery-to-detail navigation. In SPAs use same-document transitions. In MPAs, cross-document transitions work in Chrome and Safari and are a no-op fallback in Firefox.
- Lenis (darkroom.engineering) remains the de-facto smooth-scroll library and syncs with GSAP's ticker. Its current version (1.3.x as `lenis` package) is prior knowledge and unverified. Respect `prefers-reduced-motion` and keep native scroll for accessibility.
- Motion 13 may have shipped or may be about to. Check npm.

### Gaps
- I could not confirm the exact latest GSAP version (3.13, 3.14 or 3.15) or the Lenis version.
- I could not confirm whether Firefox has shipped cross-document View Transitions in a stable release by Dec 2026.

## 5. Ambient/generative audio and autoplay policies

### Takeaway
Every major browser blocks Web Audio until a user gesture. The pattern is a "sound on" toggle that calls `AudioContext.resume()` or `Tone.start()` inside a click or keypress handler, with audio off by default.

### Cited Findings
- Create or resume the AudioContext inside a user-initiated event. A context created earlier starts `suspended` and must be resumed after interaction. — [MDN Web Audio best practices](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices); [MDN Autoplay guide](https://developer.mozilla.org/en-US/Web/Media/Autoplay_guide)
- Chrome: call `context.resume()` after the first gesture. You can detect whether audio is allowed by checking if a new context is `running` or `suspended`. — [Chrome blog: Web Audio, Autoplay Policy and Games](https://developer.chrome.com/blog/web-audio-autoplay); [Chromium autoplay policy](https://www.chromium.org/audio-video/autoplay)
- Tone.js: `Tone.start()` must be called from a click or keydown handler (docs for v15.0.4). — [Tone.js docs](https://tonejs.github.io/docs/15.0.4/functions/start.html)
- Firefox tracks Web Audio autoplay blocking in a meta bug. — [Bugzilla 1511117](https://bugzilla.mozilla.org/show_bug.cgi?id=1511117)

### Inferences
- **Tone.js** suits generative or ambient synthesis (pads, filtered noise for rain sounds, randomised events). **Howler.js** suits playing looped audio files with sprites and fades. Its HTML5 Audio fallback is mostly legacy now. **Raw Web Audio** suits small custom graphs. This is prior knowledge.
- On iOS, the hardware silent switch can mute Web Audio. Pause audio on `visibilitychange` to save battery. (Prior knowledge, unverified.)

### Gaps
- Current Tone.js and Howler versions were not confirmed. 15.x is the last documented Tone version found.

## 6. Performance practices: GPU tiering, adaptive DPR, KTX2, battery/thermal, Core Web Vitals

### Takeaway
Tier devices with `@pmndrs/detect-gpu`, cap and adapt DPR, compress textures with KTX2/Basis, and keep WebGL off the critical rendering path so LCP and INP are not hurt.

### Cited Findings
- `detect-gpu` has moved to **`@pmndrs/detect-gpu`** (v6.x README). `getGPUTier()` returns a tier, estimated FPS and whether the device is mobile. Benchmarks come from gfxbench, and benchmark data can be self-hosted. — [@pmndrs/detect-gpu README](https://cdn.jsdelivr.net/npm/@pmndrs/detect-gpu@6.0.15/README.md); [GitHub](https://github.com/gsimone/detect-gpu)
- Cap DPR at 2 on mobile. Going from DPR 3 to 2 cuts fragment work by more than 55%. — [salivity tutorial (secondary)](https://salivity.github.io/three.js/article/three-js-mobile-performance-limit-device-pixel-ratio)
- Changing pixel ratio based on measured FPS is discussed on the three.js forum. — [three.js forum](https://discourse.threejs.org/t/changing-pixelratio-based-on-fps-good-or-bad-idea/34563)
- Unicorn Studio and similar layered tools cost more GPU work with each layer added. — [Codrops 2026](https://tympanus.net/codrops/2026/03/04/webgl-for-designers-creating-interactive-shader-driven-graphics-directly-in-the-browser/)

### Inferences
- These practices are prior knowledge, not re-verified this session.
  - **Adaptive DPR:** in R3F, drei `<PerformanceMonitor>` with `<AdaptiveDpr>` or a manual `dpr={[1, 1.5]}` range. In vanilla three, step `renderer.setPixelRatio` based on a rolling frame-time average.
  - **Textures:** encode photos as KTX2 (UASTC for hero images, ETC1S for secondary ones) and load with `KTX2Loader` and the Basis transcoder. This saves GPU memory, which matters on iOS. For display-only photos, AVIF or WebP plus mipmaps is often enough.
  - **Battery and thermal:**
    - Render on demand (R3F `frameloop="demand"`) when nothing animates.
    - Pause when the canvas is offscreen (IntersectionObserver) or the tab is hidden.
    - Lower DPR or effect count on mobile tiers.
    - Honour `prefers-reduced-motion`. Low-tier devices get a static image fallback.
  - **Core Web Vitals:**
    - Make the LCP element a real `<img>` (the photo) with the WebGL canvas layered on after load.
    - Lazy-import three, R3F and shaders.
    - Avoid long main-thread shader compiles during interaction (three r184 made `compileAsync` non-blocking and r187 parallelised it, which helps INP).
    - Reserve canvas size to avoid CLS.
- A fallback ladder for a portfolio: WebGPU (TSL) → WebGL2 (automatic fallback) → static images plus CSS scroll-driven animations for low-tier devices, reduced motion or no WebGL.

### Gaps
- I did not verify drei `PerformanceMonitor` docs or three.js `KTX2Loader` docs this session.
- I found no measured data on the Core Web Vitals impact of WebGL sites, or on mobile thermal throttling for WebGPU vs WebGL.
