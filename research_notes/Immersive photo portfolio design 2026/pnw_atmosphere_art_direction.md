# PNW atmosphere art direction: moody, rainy, eerie small-town toolkit for a photo portfolio

Research method note: about 17 web searches/fetches, December 2026. Direct page fetches failed because nofilmschool.com, gizmodo.com and tympanus.net (Codrops) are outside this session's allowed network, so several findings rely on search-result excerpts rather than full-page reads. Those findings are flagged. Hex palettes and contrast ratios were designed and computed here using the WCAG relative-luminance formula. They are original proposals, not values taken from a source.

## 1. What visual elements define the PNW-noir / Twin Peaks-ish mood, and how do cinematographers and photographers describe it?

### Takeaway
The mood comes from a limited, heavily contrasted palette: dark desaturated evergreens, cool slate and teal shadows, and wood and amber warmth, punctured by rare saturated red. It also comes from a "normal surface, uneasy underneath" tension. That tension shows up in the type and in the setting, where natural beauty is used to frame something unsettling. Photographers get there by desaturating and darkening greens, pushing them toward teal or brown, and cooling the shadows.

### Cited Findings
- Ron Garcia, ASC shot the Twin Peaks pilot and *Fire Walk with Me*, and earned an ASC Award nomination for the pilot — [ASC podcast](https://theasc.com/podcasts/twin-peaks-pilot-1990-ron-garcia-asc)
- Garcia credited Fuji film stock plus specific filters for the show's "vintage" look. Lynch's direction to him was deliberately vague ("Ron, too weird. Think mysterious") — [Gizmodo, search excerpt only; fetch blocked](https://gizmodo.com/twin-peaks-cinematography-ronald-victor-garcia-david-lynch-2000688097)
- Lynch used "a heavily contrasted, limited colour palette" to stage good versus evil. His brooding, limited palette is said to have influenced Wes Anderson and Jean-Pierre Jeunet — [Norman Rea Gallery essay](https://normanrea.com/blog/the-aesthetic-influence-of-twin-peaks); [Dazed](https://www.dazeddigital.com/artsandculture/article/35841/1/how-twin-peaks-set-the-standard-for-tv-aesthetics)
- No Film School has published a video breakdown of the show's colors and a regrade/color piece. Their contents could not be fetched for verification — [NFS: Breaking Down the Colors of Twin Peaks](https://nofilmschool.com/2017/05/watch-colors-twin-peaks); [NFS color grading](https://nofilmschool.com/twin-peaks-color-grading)
- Frederick Elmes shot *Eraserhead* and *Blue Velvet* for Lynch. Search results did not confirm him as a Twin Peaks DP, so don't attribute the show's look to him — [ASC Blue Velvet flashback](https://theasc.com/articles/flashback-blue-velvet); [Wikipedia: Fred Elmes](https://www.wikipedia.org/wiki/Fred_Elmes)
- Peter Deming, ASC shot the 2017 revival, a 141-day shoot — [Studio Daily](https://studiodaily.com/2018/07/emmy-nominated-cinematographer-peter-deming-asc-twin-peaks)
- AIGA Eye on Design argues that Lynch's typography sets up "something familiar only to destabilize it later." The title phrase "normality tinged with perversion" comes from scholar Anne Jerslev — [AIGA Eye on Design](https://eyeondesign.aiga.org/normality-tinged-with-perversion-david-lynchs-use-of-typography/)
- PC Gamer describes Alan Wake's Bright Falls as using "a place of stunning natural beauty to tell a grim, twisted horror story," the same contrast Twin Peaks uses — [PC Gamer](https://www.pcgamer.com/alan-wakes-bright-falls/)
- Moody landscape grading practice: greens "commonly desaturated and shifted toward blues, teals, or browns," with cool blue or teal shadows. Lightroom HSL and Color Grading wheels cover most of the work — [Mikko Lagerstedt](https://mikkolagerstedt.com/blog/cinematic-color-grading-landscape-photography); [Nature TTL](https://naturettl.com/?p=43139); [PetaPixel](https://petapixel.com/2018/11/29/6-lightroom-tips-to-create-moody-landscape-photos)
- A Tamron tutorial grades a Tofino, BC coastal scene of rocky shore and evergreens toward "a moody, cinematic atmosphere with rich tones and soft contrast" — [Tamron](https://tamron-americas.com/blog/five-tips-for-color-grading-digital-photography/)
- Firewatch, the forest-mystery game: depth comes from "bold" colors in "very distinct layers," plus custom color fog that changes hue with distance. The palette was modelled on New Deal-era National Park Service posters and leans on amber, rust and deep shadow — [Thumbsticks GDC 2015](https://www.thumbsticks.com/gdc-2015-the-art-of-firewatch); [Ulster student blog](https://blogs.ulster.ac.uk/bethbuchanan/2021/03/05/ixd104-further-looking-into-the-art-of-firewatch); [games.gg](https://games.gg/firewatch/)

### Inferences
- **The visual vocabulary to borrow** (generic regional and genre elements, not IP):
  - Layered atmospheric perspective: ridgelines and tree rows getting lighter and bluer with distance.
  - Low ceilings of overcast cloud.
  - Wet reflective surfaces: asphalt, windshields, puddles.
  - Tungsten and sodium-vapor light pools at dusk: diners, porch lights, gas stations.
  - Wood paneling and cedar warmth inside, against cold blue-green outside.
  - Fog lifting off water and logging roads.
  - Film grain and soft halation.
  - One saturated red element per composition at most, as an alarm or a secret.
- **Original palette proposals.** Hex values were designed here and contrast was computed with the WCAG formula (see Q6).

  **Palette A, "Understory" (dark default)**

  | Role | Name | Hex |
  |---|---|---|
  | Background | Understory | `#0F1512` |
  | Surface | Slate Night | `#161C21` |
  | Raised surface | Wet Asphalt | `#22282B` |
  | Deep fir (decorative only) | Douglas | `#2E4236` |
  | Mid green (decorative, large type) | Moss | `#5E7356` |
  | Sea-fog blue | Tidepool | `#6F8A92` |
  | Muted text | Drizzle | `#8A9590` |
  | Secondary text | Lichen | `#A9B3A6` |
  | Primary text | Fog Paper | `#E4E2DA` |
  | Warm accent | Sodium Amber | `#D9A55B` |
  | Wood | Cedar | `#8C5A3C` |
  | Alarm accent, used sparingly | Ember Red | `#B5453A` |
  | Red for text on dark | Lantern Red | `#D2604E` |

  **Palette B, "Overcast Daylight" (light mode / print feel)**

  | Role | Name | Hex |
  |---|---|---|
  | Paper | Fog Paper | `#E4E2DA` |
  | Ink | Ink Fir | `#1E2622` |
  | Green text | Deep Moss | `#3F5139` |
  | Red text | Ember Dark | `#8E2F27` |

  **Palette C, "Coastal Mist" (grey-blue variant):** Slate Night, Tidepool, Mist `#C9CCC6`, Fog Paper, plus Sodium Amber as the only warm note.
- **Ratio rule of thumb:** about 70% near-black greens and slates, 20% fog neutrals, 8% wood and amber, and at most 2% red.
- **Grading for the photographs themselves:**
  - Lift blacks slightly so they read as fog, not crushed.
  - Desaturate greens and shift them toward teal.
  - Cool the shadows and keep skin and artificial light warm.
  - Add fine grain.
  - This is consistent with the grading sources above.

### Gaps
- No Film School's and Gizmodo's full articles could not be read (network block). No primary source gave exact grading values (LUTs, hue numbers) for Twin Peaks.
- I found no American Cinematographer text beyond titles and the ASC podcast listing describing Garcia's lighting setups in detail.

## 2. Which websites, portfolios, brands or games evoke rain, fog or forest moods on the web?

### Takeaway
The strongest documented references are games: Alan Wake/Bright Falls by Remedy and Firewatch by Campo Santo. On the web side they are a handful of moody PNW photographers and award-winning immersive studios. Verified Awwwards examples of specifically fog-themed sites were thin in search, so the report writer should treat the web references as leads to check, not proven exemplars.

### Cited Findings
- **Alan Wake (Remedy).** Remedy scouted Astoria and North Bend, WA, where Twin Peaks was filmed, and took over 6,000 photos. Sam Lake named the small-town Washington setting as the most obvious Twin Peaks link. The *Bright Falls* prequel short is "clearly a homage" in look and sound — [PC Gamer](https://www.pcgamer.com/alan-wakes-bright-falls/); [Game Informer](https://gameinformer.com/2020/05/14/an-interview-with-sam-lake-about-alan-wakes-10-year-anniversary-and-what-comes-next-for); [Dread Central](https://www.dreadcentral.com/news/17738/exclusive-the-real-world-of-alan-wake); [Creative Bloq on Alan Wake 2 art](https://www.creativebloq.com/features/alan-wake-2-art-team-interview)
- **Broader influence.** Twin Peaks has influenced many games, not just TV — [PC Gamer](https://pcgamer.com/why-twin-peaks-is-a-powerful-influence-on-games-not-just-television); [Stevivor](https://stevivor.com/features/in-depth/twin-peaks-influence-video-games/)
- **Firewatch (Olly Moss art, Jane Ng environment art).** Layered flat shapes and colored distance fog, with Unity extensions built for "colour fog and procedural skies" — [Thumbsticks](https://www.thumbsticks.com/gdc-2015-the-art-of-firewatch); [PC Gamer on Firewatch trees](https://www.pcgamer.com/uk/why-less-is-more-when-it-comes-to-firewatchs-beautiful-trees/); [Threadless concept art](https://blog.threadless.com/the-stunning-concept-art-of-firewatch/)
- **Scott J Smith** (Vancouver, WA), [scottjsmith.photos](https://scottjsmith.photos/). His landscape portfolio is described as moody and minimal: fog and soft light across the Cascades, the Oregon Coast and the forests between, avoiding "postcard" scenes — [scottjsmith.photos](https://scottjsmith.photos/)
- **Vieri Bottazzini, "The Pacific Northwest: A Portfolio."** 80 black-and-white images, including Oregon coast fog, framing fog as mood rather than obstacle — [vieribottazzini.com](https://www.vieribottazzini.com/2024/09/the-pacific-northwest-a-portfolio.html)
- **Daniel Forster.** Black-and-white foggy Oregon forest prints and a PNW gallery — [danielforsterphotography.com](https://www.danielforsterphotography.com/product-page/moody-photo-of-forest-black-and-white)
- **Simon Donnelly, "Forest Fog Study."** A cool-toned print of a fog-covered fir forest — [simondonnelly.com](https://www.simondonnelly.com/product-page/forest-fog-study)
- **Immersive Garden, Rainforest Foods.** Uses dynamic camera moves, image distortion and parallax. It won Awwwards Site of the Month and Site of the Day plus FWA and CSSDA SOTD. Lush rather than foggy, but a good immersive-nature benchmark — [immersive-g.com](https://immersive-g.com/projects/rain-forest-food)
- **Merci Michel, "Gary and the endless forest."** Awwwards Site of the Day, 29 Sep 2025. Its visuals were not described in the search results, so the fog content is unverified — [Awwwards color listing](https://www.awwwards.com/websites/%23008626/?page=4)
- **Awwwards browse-by-color pages** for deep greens, a practical way to find mood matches — e.g. [#4F6F5C](https://www.awwwards.com/websites/%234F6F5C/?page=4), [#657A4B](https://www.awwwards.com/websites/%23657A4B/?page=4)
- **Codrops "Rain & Water Effect Experiments"** by Lucas Bebber (2015) is the canonical web rain-on-glass demo. WebGL refraction drops distort the background image, and the code may be used free in personal and commercial projects but not republished or sold as-is — [Codrops](https://tympanus.net/codrops/2015/11/04/rain-water-effect-experiments/) (fetch blocked; details from search excerpt); [mirror repo](https://github.com/megaes/RainEffect)
- **Related rain libraries:**
  - Raindrop FX (npm, WebGL2, inspired by the Codrops code) — [npm](https://www.npmjs.com/package/raindrop-fx)
  - A Three.js rain-on-window shader tutorial — [DEV](https://dev.to/nordicbeaver/making-rain-animation-with-webgl-shaders-in-threejs-4ic5)
  - A "Rain on Glass" shader with an optional fog layer that drops wipe clear — [par-term rain.glsl](https://docs.rs/crate/par-term/0.30.2/source/shaders/rain.glsl)

### Inferences
- The best transferable lessons:
  - **From Firewatch:** layered flat-color depth plus hue-shifted fog.
  - **From Alan Wake:** warm man-made light against cold dark forest.
  - **From the photographers:** restraint (minimal layouts, large images, little chrome).
- Other games commonly cited for fog and forest mood, such as Kentucky Route Zero, Oxenfree and Life is Strange, were not researched here. Verify before citing.

### Gaps
- I could not verify specific Awwwards, Godly or FWA sites built around fog or rain. Search returned only color-index pages, and Awwwards/Codrops pages could not be fetched.
- I found no sourced examples of outdoor brands (e.g. PNW apparel or gear makers) with atmospheric websites.

## 3. Typography: which fonts evoke this, and which pairings work?

### Takeaway
Pair a slightly uncanny, condensed or high-contrast serif for display with a quiet sans or a typewriter-style mono for captions and metadata. That gives a "small-town paperwork / case file" register without borrowing Twin Peaks' actual title faces (ITC Benguiat, ITC Avant Garde Gothic Condensed). Free options are Instrument Serif or Fraunces on Google Fonts and Zodiak or Gambetta on Fontshare.

### Cited Findings
- **Twin Peaks fonts to avoid.** The opening-titles credits are documented as Berthold's ITC Avant Garde Gothic Condensed with an outline. The logo is commonly attributed to ITC Benguiat, in a brown-and-acid-green outlined treatment. Sources disagree on details. Titles were by Pacific Title — [Fonts in Use](https://fontsinuse.com/uses/17063/twin-peaks-opening-titles); [Inverse](https://www.inverse.com/article/18426-itc-benguiat-stranger-things-netflix-stephen-king-cover-design-star-trek-twin-peaks); [Wikipedia: ITC Benguiat](https://wikipedia.com/wiki/ITC_Benguiat)
- **Instrument Serif:** a condensed display serif meant for large sizes, designed alongside Instrument Sans by the same designers — [Fontsource](https://fontsource.org/fonts/instrument-serif/about); [Made Good Designs](https://madegooddesigns.com/?p=152063)
- **Fraunces:** a soft-serif display face with optical sizing and "old-style charm." Suggested pairings include Inter, Newsreader, Epilogue and Instrument Sans — [Typewolf](https://www.typewolf.com/fraunces); [DEV pairing list](https://dev.to/web_dev-usman/10-font-pairings-so-good-they-feel-like-a-secret-8c3); [maxibestof](https://maxibestof.nuxt.dev/typefaces/fraunces/pairing/instrument-sans)
- **Fontshare** (Indian Type Foundry), about 100 families, free:
  - Gambetta: ink traps, high contrast.
  - Zodiak: high-contrast display serif.
  - Erode: contemporary serif.
  - Sentient: warm, calligraphic serif.
  - Supreme: sans.
  - Sources conflict on how restrictive the ITF license is about redistribution, so check fontshare.com — [Made Good Designs](https://madegooddesigns.com/fontshare/); [Abduzeedo](https://abduzeedo.com/node/89094); [Mantlr](https://mantlr.com/resources/fontshare)

### Inferences
- **Suggested pairings** (original recommendations; licensing to verify on each foundry site):
  1. **"Field Notes," all free on Google Fonts.** Instrument Serif (display, italic for place names) + Instrument Sans (UI) + IBM Plex Mono or Courier Prime (EXIF, coordinates, timestamps).
  2. **"Lodge," free.** Fraunces (variable; use the soft/"wonky" axes lightly at large optical size) + Newsreader (long captions and essays) + a mono for metadata.
  3. **"Coastal Gazette," free on Fontshare.** Zodiak or Gambetta display + Supreme or Satoshi UI. Check the ITF license.
  4. **Uncanny accent, used sparingly.** Set ordinary words in an old-style serif at huge size with tight tracking, or drop a single italic word into a mono line. This is the "familiar, then slightly wrong" device AIGA describes, done with original type rather than Lynch's fonts.
- **Premium options to verify** (from general knowledge; no sources were retrieved in this session):
  - Klim's Tiempos Headline or Domaine Display with Söhne/Söhne Mono.
  - Pangram Pangram's Editorial New and PP Neue Montreal.
  - Commercial Type's Canela.
  - Grilli Type's GT Sectra.
  - Pangram Pangram's free-for-personal-use trials need a commercial license for a live site.
- **Avoid:**
  - ITC Benguiat and close Benguiat-style revivals.
  - Outlined condensed geometric sans in green.
  - Brown-and-acid-green title color schemes.
  - Typewriter "Special Agent" pastiche that leans on the show's FBI-tape-recorder trope.

### Gaps
- Google Fonts and Fontshare pages could not be fetched directly to confirm current license text (OFL for the Google fonts; ITF FFL for Fontshare). Premium foundry pricing and licensing were not researched.

## 4. Motion and interaction metaphors: what works and what becomes gimmicky?

### Takeaway
Use motion as weather, not spectacle. Slow (8–30 s) fog drift, a one-time fog lift on image reveal, and an optional rain-on-glass treatment for a single hero or series intro all work. Scroll-jacking, persistent parallax, a flashlight cursor that hides the photographs, and rain over every image quickly become gimmicks and accessibility liabilities. All of it must respect `prefers-reduced-motion`.

### Cited Findings
- WCAG 2.3.3 Animation from Interactions (AAA): motion triggered by interaction should be possible to disable unless essential. The W3C calls parallax scrolling "often non-essential" — [W3C Understanding 2.3.3](https://w3.org/WAI/WCAG21/Understanding/animation-from-interactions)
- Sufficient techniques C39 and SCR40 use the `prefers-reduced-motion` query in CSS and JS — [W3C C39](https://w3.org/WAI/WCAG22/Techniques/css/C39)
- Parallax can trigger reactions in people with vestibular disorders. An on-page motion toggle is recommended in addition to the media query — [U-Michigan vestibular guidance](https://teamdynamix.umich.edu/TDClient/30/Portal/KB/PrintArticle?ID=14019); [web.dev motion](https://web.dev/learn/accessibility/motion.md.txt); [WebKit: Responsive Design for Motion](https://webkit.org/blog/7551/responsive-design-for-motion/)
- **Rain on glass:** the Codrops WebGL refraction technique distorts the image behind the drops. A fog variant blends toward a grey-blue fog color that drops and trails wipe clear, but it costs GPU and is disabled by default — [Codrops](https://tympanus.net/codrops/2015/11/04/rain-water-effect-experiments/); [par-term rain.glsl](https://docs.rs/crate/par-term/0.30.2/source/shaders/rain.glsl)
- **Film grain via SVG `feTurbulence`:**
  - It needs no asset download.
  - Desaturate it with `feColorMatrix` and keep opacity low.
  - Keep octaves at 3–4 or fewer, since cost rises with octaves.
  - Render at a reduced size and scale it up to save cost.
  - A WebKit bug reported scroll slowdowns with a turbulence filter on a pseudo-element.
  - Sources: [Frontend Masters](https://frontendmasters.com/blog/grainy-gradients/); [CSS-Tricks](https://css-tricks.com/?p=335760); [loke.dev](https://loke-dev-lokedevs-projects.vercel.app/blog/svg-grain-textures-performance); [xevion.dev](https://xevion.dev/projects/grain); [WebKit bug 287982](https://bugs.webkit.org/show_bug.cgi?id=287982)

### Inferences
- **What works for a photo portfolio:**
  - **Fog veil reveal.** Images enter under a soft white-grey gradient or blur mask that lifts over about 1.2 s, ease-out, once per image. Use `opacity` and `filter` transitions only.
  - **Ambient drifting fog layer.** One or two large, low-opacity (4–10%) blurred noise or PNG layers translating very slowly behind the content, never over the photo itself.
  - **Weather and time states.** A small "conditions" toggle (Overcast / Rain / Night) that swaps CSS custom-property palettes and the optional sound bed. It reads as atmosphere and gives the user control.
  - **Grain.** A static or 8–12 fps stepped grain overlay at about 3–6% opacity on UI surfaces, not baked over the photos.
  - **Typography motion.** Slow letter-spacing settles and caption typewriter reveals limited to metadata lines.
  - **Rain on glass, in one place only.** Reserve it for a single series intro or the home hero, with a "wipe the glass" pointer interaction. Pause it when off-screen.
- **What turns gimmicky:**
  - A flashlight or torch cursor that hides most of a photograph, since the work is the point. Reserve it for an "after dark" easter-egg series, with a keyboard-accessible "lights on" button.
  - Scroll-jacked fog that blocks reading.
  - Constant parallax on every image.
  - Lightning flashes, which also carry a seizure risk under WCAG 2.3.1 (three-flash threshold).
  - Autoplay sound.
  - Red used everywhere, which kills the "secret" quality.
- **Reduced motion:** under `prefers-reduced-motion: reduce`, replace drift and parallax with static fog gradients, swap rain WebGL for a still "rain-streaked" image, and keep grain static.
- **Motion character to set as tokens:**
  - Durations: 600 ms (UI), 1200 ms (reveals), 20–40 s (ambient loops).
  - Easing: long, soft `cubic-bezier(.22,.61,.36,1)`.
  - No bounce or elastic easing. Motion should feel like weather or the camera drifting, never like a toy.

### Gaps
- I found no sources specifically evaluating flashlight-cursor or fog-scroll reveals on portfolio sites (no UX studies). The gimmick assessment above is reasoned, not sourced.
- I did not find a fog-specific Codrops tutorial; Codrops could not be fetched.

## 5. Ambient sound design: royalty-free sources and best practice

### Takeaway
Rain, forest drip, distant surf and a low room tone or electrical hum work as a strictly opt-in bed, started from a visible "sound on" control. Browsers block unprompted audio anyway. Freesound CC0 clips need no attribution, but check each clip's license individually, because many are CC BY or CC BY-NC.

### Cited Findings
- Freesound's current license options are CC0, CC BY and CC BY-NC. Older clips were Sampling Plus — [Freesound FAQ](https://www.freesound.org/help/faq); [Wikipedia: Freesound](https://en.Wikipedia.com/wiki/Freesound)
- CC0 sounds don't require attribution. An uploader's description cannot add an attribution requirement to a CC0 sound. This comes from forum answers, not official policy. Freesound can auto-generate attribution lists for licenses that require credit — [Freesound forum](https://freesound.org/forum/legal-help-and-attribution-questions/42164/94303); [Wikipedia](https://en.Wikipedia.com/wiki/Freesound)
- Users have reported that Freesound's license filter is limited, for example that filtering CC0 hides CC BY — [Freesound forum](https://freesound.org/forum/bug-reports-errors-and-feature-requests/44129)
- Ambient Mixer pages reuse Freesound clips under Sampling Plus 1.0, which is not CC0. Don't rely on them for licensing — [Ambient Mixer](https://forest.ambient-mixer.com/rain-forest)
- **Chrome autoplay policy:**
  - An AudioContext created before a user gesture starts "suspended."
  - Call `resume()` from a click handler.
  - No site exemptions are granted.
  - The Web Audio policy shipped around Chrome 66–71.
  - Sources: [Chrome: Web Audio, Autoplay Policy and Games](https://developer.chrome.com/blog/web-audio-autoplay); [Chrome autoplay policy](https://developer.chrome.com/blog/autoplay); [Chromium design rationale](https://www.chromium.org/audio-video/autoplay/autoplay-policy-design-rationale)
- Alan Wake's sound designer said Twin Peaks was "first and foremost" on his mind, so sound is central to this mood — [Exclaim!](https://exclaim.ca/music/article/wake_quake)

### Inferences
- **Sound palette** (original):
  - Steady light rain on cedar or a roof.
  - Slow gutter drips.
  - Wind through Douglas fir.
  - Distant foghorn or buoy bell, used rarely.
  - Fluorescent or neon hum with a faint 60 Hz tone for interior or "night" states.
  - Occasional distant logging truck or train.
  - Avoid any melody resembling the show's score: jazzy vibraphone, finger-snap bass, dreamy synth-pad theme.
- **Implementation:**
  - Use a speaker toggle in the header, default off, with a label ("Rain: off").
  - Fade in over 2–3 s to about −24 LUFS, about 30–40% gain.
  - Persist the preference in localStorage.
  - Pause on `visibilitychange`.
  - Loop seamlessly with crossfaded buffers.
  - Keep files small (Opus/AAC, about 64–96 kbps, 30–90 s loops).
  - Add a different bed per weather state.
  - Optionally provide a credits page for CC BY clips.
- **Accessibility:** WCAG 1.4.2 Audio Control requires a way to pause any audio that plays longer than 3 s. Opt-in makes this trivial.

### Gaps
- I couldn't load Freesound's official help pages (they returned login walls), so the exact current license-filter UI is unconfirmed.
- Other CC0 or royalty-free sources (Sonniss GDC bundles, BBC Sound Effects RemArc license, Pixabay audio) were not researched here and need license verification. BBC's license is notably non-commercial.

## 6. Accessibility: keeping WCAG AA contrast while staying moody

### Takeaway
Keep the darkness in the backgrounds, images and decorative layers, not the text. Fog-toned off-whites and pale lichen greys pass easily on near-black green or slate. The moody mid-greens, cedar and deep red fail as text and should be decorative, large-text or non-text only.

### Cited Findings
- WCAG 1.4.3 (AA): 4.5:1 for normal text and 3:1 for large text (18 pt, or 14 pt bold). Do not round, since 4.499:1 fails — [W3C Understanding 1.4.3](https://w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [WebAIM](https://webaim.org/articles/contrast/)
- WCAG 1.4.11 (AA): UI components, focus and state indicators need 3:1 against adjacent colors — [W3C Understanding 1.4.11](https://w3.org/WAI/WCAG22/Understanding/non-text-contrast)
- Colored text on dark backgrounds can fail badly; brown on black is cited at 1.58:1 — [EU Publications Office web guide](https://op.europa.eu/web/webguide/color1)
- WebAIM's contrast checker is recommended for checking each theme — [WebAIM](https://webaim.org/articles/contrast/)

### Inferences
Contrast ratios computed here for the proposed palette, using the WCAG luminance formula.

| Foreground | on Understory `#0F1512` | on Slate Night `#161C21` | on Wet Asphalt `#22282B` |
|---|---|---|---|
| Fog Paper `#E4E2DA` | 14.25 | 13.25 | 11.51 |
| Mist `#C9CCC6` | 11.38 | 10.58 | 9.20 |
| Lichen `#A9B3A6` | 8.52 | 7.92 | 6.89 |
| Sodium Amber `#D9A55B` | 8.35 | 7.76 | 6.74 |
| Drizzle `#8A9590` | 5.97 | 5.55 | 4.82 |
| Tidepool `#6F8A92` | 5.04 | 4.69 | 4.07 (fails body text) |
| Lantern Red `#D2604E` | 4.86 | 4.52 | 3.93 (large text only) |
| Moss `#5E7356` | 3.58 (large/UI only) | 3.32 | 2.89 (fail) |
| Ember Red `#B5453A` | 3.41 (large/UI only) | 3.17 | 2.76 (fail) |
| Cedar `#8C5A3C` | 3.21 (large/UI only) | 2.98 (fail) | 2.59 (fail) |
| Douglas `#2E4236` | 1.71 (decorative only) | 1.59 | 1.39 |

Light mode: Ink Fir `#1E2622` on Fog Paper is 11.94, Ember Dark `#8E2F27` on Fog Paper is 6.26, and Deep Moss `#3F5139` on Fog Paper is 6.62.

- **Rules:**
  - Body text in Fog Paper or Mist.
  - Secondary text in Lichen.
  - Muted metadata in Drizzle, but only on the two darkest surfaces.
  - Links and focus in Sodium Amber (it passes everywhere).
  - Reserve Ember Red for non-text marks such as a single dot or rule, or for large display type on Understory. Use Lantern Red when red text is required.
- **Text over photos and fog:**
  - Never place text directly on a foggy, mid-grey area of a photo. Use a scrim gradient from `#0F1512` at 70–85% under captions, or set captions off-image.
  - Fog overlays must sit beneath text layers, or their opacity must be capped so the contrast is still measured as passing.
  - Grain overlays at 3–6% opacity minimally affect contrast, but test them.
- **Other safeguards:**
  - Offer a light "Overcast Daylight" theme and honor `prefers-color-scheme` and `prefers-contrast: more`. Under `more`, remove grain and fog and bump muted text to Lichen.
  - Don't rely on red alone for meaning (WCAG 1.4.1 Use of Color).
- **Original-aesthetic guardrails (IP avoidance):**
  - Do not use the show's name, logo, title fonts or brown/acid-green title colors, the red-curtain room, or black-and-white zig-zag chevron floors.
  - Do not use character names, quotes, owls, cherry pie and coffee motifs as obvious references, the "Welcome to Twin Peaks" sign layout, or Badalamenti-style music.
  - Do not make location shots staged to replicate iconic frames (e.g. the Snoqualmie/Salish Lodge or Twede's Cafe as signature imagery).
  - Generic PNW subjects (fog, firs, rain, diners, logging roads, sodium lights) are fair game. Frame the brand around the photographer's own place names and an invented visual system.

### Gaps
- I did not find authoritative guidance specific to "moody dark-theme design" beyond the WCAG criteria. The APCA (WCAG 3 draft) contrast model was not researched.
- No legal source was retrieved on trade-dress or trademark scope for Twin Peaks. The avoid list is a conservative design judgment, not legal advice.
