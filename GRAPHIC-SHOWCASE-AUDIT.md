# Graphic Design showcase audit

**Recommendation.** Replace the expanding-panel galleries with four editorial artwork groups in normal page flow. Give each client a named section, present the logos on controlled neutral surfaces, and let the poster formats determine their layout. Keep all 20 artworks, both client marks, and the seven website projects. Establish a dedicated graphic-showcase wrapper before replacing any shared selectors.

## Repository and audit scope

The inspection started on branch `portfolio-ui-refresh` at `0fdcba1` with a clean working tree. The branch was zero commits ahead and behind its local tracking ref, `origin/portfolio-ui-refresh`. No remote fetch was performed. The audit covers source, selectors, event handling, and local assets. I inspected the artwork in a temporary contact sheet and read dimensions directly from the PNG headers. `node --check script.js` passed. Live viewport behavior, assistive technology, and browser transfer timings remain unverified. This report is the only project file added.

## Current structure and findings

| Priority | Area | Finding and impact |
| --- | --- | --- |
| High | Client galleries | “Client #1” and “Client #2” links sit above separate Z Sonic Technologies and Ichthus Technology galleries. Each contains five artworks and repeats a client logo on every slide overlay. The second panel starts hidden, so native fragment navigation alone cannot expose it without JavaScript. The implementation previews one artwork at a time and collapses the rest behind overlays. [Client controls and Z Sonic](index.html#L119) · [Ichthus](index.html#L192) |
| High | Artwork selection | The four sliders initialize with their third artwork marked `square active`; the other 16 artworks use `oblong`. Selection is bound to clicks on non-focusable `div` elements. There are no keyboard-equivalent controls, meaningful selection labels, or programmatic selected state. Generic “Image 1” alt text gives no way to distinguish artworks, and collapsed originals use `visibility: hidden`. [Artwork states](index.html#L143) · [Selection handler](script.js#L1) · [Collapsed CSS](style.css#L800) |
| High | Fragment identity and switching | The Logo and Poster groups both use `id="section-gallery-4"` and both use `.slider4`. The client switcher maps anchors to panels by query result index instead of reading their fragment targets or `data-index`. Its selector also references an absent `#section-gallery-3`. The two existing controls currently match their two panels in document order. Reordering, adding or moving panels can silently switch the wrong one or throw when calling `classList` on a missing panel. Native hash scrolling also runs on click because the handler does not cancel it. Loading a saved Ichthus fragment directly does not select that panel. [Client targets](index.html#L126) · [Logo ID](index.html#L258) · [Poster ID](index.html#L326) · [Switcher](script.js#L43) |
| High | Logo gallery | Five separately authored marks share the same expanding panels. The generic overlay structure contributes five `img.client-logo` elements without a source or alt, so collapsed items provide no meaningful artwork preview. The Z Sonic mark has dark lettering that recedes against a dark surface, while Grandma Khorz and Zeus already include strong background treatments. Give marks a consistent optical scale and choose a neutral backdrop that preserves each mark's contrast. [Logo markup](index.html#L249) · [Image styling](style.css#L768) |
| High | Poster gallery | Three portrait formats sit alongside one square and one landscape composition. The same fixed box and expanding rail treat every format alike. At thumbnail scale, fine print and product details become difficult to read. Show the full composition and offer a direct way to inspect the original at a larger size. The five repeated logo placeholders here also lack sources and alt text. [Poster markup](index.html#L317) · [Slider sizing](style.css#L750) |
| Medium | Hierarchy and responsive layout | Category headings are bordered pill paragraphs, while group wrappers use up to 1400px rather than the approved `.site-grid` maximum of 77.5rem with fluid gutters. Posters use `.project-categ-4`, which is absent from the shared wrapper selector for categories 1–3. On desktop the artwork containers are 640px tall, flex ratios change from 1 to 10, and overlay labels rotate vertically. At 768px and below, the slider becomes a narrow `80vh` column with fixed-position overlay labels. These rules create risk on short screens and at zoom, even when the artwork itself scales down. [Approved grid](style.css#L52) · [Category wrappers](style.css#L654) · [Pill labels](style.css#L724) · [Mobile rail](style.css#L899) |
| Medium | Image delivery | The 20 graphic originals total **83.46 MB** on disk, plus **0.36 MB** for the two distinct client marks. The markup has no lazy loading, intrinsic sizes, or responsive sources for this artwork. CSS-hidden slides are not a reliable mechanism for deferring image requests. Actual transfer depends on browser loading, caching, and the server. [Client images](index.html#L142) · [Logo images](index.html#L266) · [Poster images](index.html#L334) |
| Medium | Coupled visual state | The slider script toggles `active`, `square`, and `oblong` while also setting inline opacity, visibility, and display. It assumes every slider item has every overlay descendant. A partial markup migration can throw on a missing overlay or leave stale inline styles overriding the new CSS. Broad transitions can animate the flex layout, and the existing reduced-motion rule is scoped to hero crystals. [Slider state](script.js#L1) · [Image transitions](style.css#L756) · [Hero reduced motion](style.css#L325) |

## Artwork inventory

Dimensions are original pixels. Aspect ratios are width divided by height. The paths are listed in current display order. The PNG headers indicate alpha-capable color types. Visible transparency varies by artwork.

| Group | Existing asset | Dimensions | W:H | MB |
| --- | --- | ---: | ---: | ---: |
| Z Sonic | [`images/5.png`](images/5.png) | 3000 × 2294 | 1.308 | 6.99 |
| Z Sonic | [`images/6.png`](images/6.png) | 3000 × 2294 | 1.308 | 6.27 |
| Z Sonic | [`images/10.png`](images/10.png) | 3000 × 2294 | 1.308 | 6.48 |
| Z Sonic | [`images/3.png`](images/3.png) | 3000 × 2294 | 1.308 | 7.11 |
| Z Sonic | [`images/4.png`](images/4.png) | 3000 × 2294 | 1.308 | 6.94 |
| Ichthus | [`images/Ichthus/2.png`](images/Ichthus/2.png) | 940 × 788 | 1.193 | 0.96 |
| Ichthus | [`images/Ichthus/3.png`](images/Ichthus/3.png) | 940 × 788 | 1.193 | 1.23 |
| Ichthus | [`images/Ichthus/1.png`](images/Ichthus/1.png) | 3000 × 3000 | 1.000 | 1.59 |
| Ichthus | [`images/Ichthus/4.png`](images/Ichthus/4.png) | 940 × 788 | 1.193 | 0.88 |
| Ichthus | [`images/Ichthus/5.png`](images/Ichthus/5.png) | 940 × 788 | 1.193 | 1.27 |
| Logos | [`grandmakhorz.PNG`](images/Logos/grandmakhorz.PNG) | 1007 × 1005 | 1.002 | 0.91 |
| Logos | [`zeusemblem.png`](images/Logos/zeusemblem.png) | 1000 × 1000 | 1.000 | 0.44 |
| Logos | [`sonic.png`](images/Logos/sonic.png) | 2737 × 2408 | 1.137 | 0.07 |
| Logos | [`ichthuslogo002.png`](images/Logos/ichthuslogo002.png) | 3600 × 3600 | 1.000 | 3.19 |
| Logos | [`milktea-logo.png`](images/Logos/milktea-logo.png) | 2686 × 2519 | 1.066 | 1.61 |
| Posters | [`BeoPlay.png`](images/SamplePosters/BeoPlay.png) | 2828 × 4000 | 0.707 | 8.23 |
| Posters | [`gourmetBurger.png`](images/SamplePosters/gourmetBurger.png) | 2160 × 2160 | 1.000 | 3.20 |
| Posters | [`it.png`](images/SamplePosters/it.png) | 2828 × 4000 | 0.707 | 12.44 |
| Posters | [`Mabuhej.png`](images/SamplePosters/Mabuhej.png) | 3840 × 2160 | 1.778 | 8.88 |
| Posters | [`shoes.png`](images/SamplePosters/shoes.png) | 1414 × 2000 | 0.707 | 4.77 |

The repeated client marks are [`images/soniclogo.png`](images/soniclogo.png) at 1000 × 1000 and [`images/Ichthus/ichthuslogo.png`](images/Ichthus/ichthuslogo.png) at 3600 × 3600. Both are distinct files from the corresponding artwork in the Logo gallery. Keep them as client identifiers if used in the new presentation. Preserve exact asset path casing for case-sensitive hosting.

## Cross-section dependencies and regression risks

- **Website projects share gallery CSS.** All seven website entries are in `.project-categ-3` and `#section-gallery-7.section-gallery.section-visible`. Their screenshots use `.image-container.web-photo` and `img.image-original`, so removing, renaming, or editing the base rules can alter screenshot sizing, padding, flex behavior, hover, and clipping. Removing `.section-gallery.section-visible` could hide the entire website gallery. [Website markup](index.html#L386) · [Visibility rules](style.css#L706) · [Image rules](style.css#L756) · [Web overrides](style.css#L36)
- **Website images do not use the graphic click handler.** The script queries `.slider` globally and only binds image containers inside those sliders. Website screenshots are normal links, outside `.slider`. The commented `.project-categ-3` switcher configuration is inactive. Preserve the seven website destinations and keep the existing portfolio compilation link after the website group. [Slider initialization](script.js#L35) · [Inactive config](script.js#L49) · [Compilation link](index.html#L458)
- **Broad section, text, and media rules cross boundaries.** The global `section`, `.details-container`, `div.section-container`, and `h2.section-header` rules affect other content. The mobile slider media block also contains card and compilation-link rules. Keep changes under a new graphic-showcase root, and remove old rules only after checking their remaining consumers. Retain the existing `.site-grid` definition. [Global section rules](style.css#L633) · [Generic text wrappers](style.css#L338) · [Mobile block](style.css#L899)
- **Shared JavaScript contains approved behavior.** The graphic gallery functions sit alongside hero parallax and the contact email handler. A rewrite of the full script would widen the risk. Replace only obsolete gallery initialization and keep hero and contact behavior intact. [Parallax and contact handlers](script.js#L104)
- **Existing fragments may be bookmarked.** Keep `#portfolio` and `#section-gallery-7` intact. Retain the two valid client anchors or provide a stable mapping to their replacements. If preserving the duplicated `#section-gallery-4` for the Logo group, assign Posters a new explicit ID. The old duplicated fragment cannot identify both groups reliably.

## Proposed implementation

1. **Establish the layout boundary.** Keep the outer Portfolio section and its shared introduction. Wrap only the client, logo, and poster work in a dedicated class and reuse `.site-grid` within that boundary. Use Poppins, the existing navy, slate, white, and restrained amber. Use hierarchy, whitespace, and thin dividers to distinguish groups. Leave the website gallery and other approved sections in place.
2. **Give both clients an editorial sequence.** Use their actual names as headings and optional native jump links. Place one lead piece above or beside a regular grid of the four remaining artworks. The existing Z Sonic SSD lead and Ichthus company overview are reasonable starting points, subject to visual review. Keep all five assets per client visible in document flow. Use the client marks once per group if they add useful identification.
3. **Give logos and posters distinct treatments.** Use a quiet, evenly spaced logo grid with contained artwork and adjustable optical scale. Test transparent marks on suitable neutral fields so lettering remains visible. Present the posters at intrinsic ratios with consistent gutters. Give the wide Mabuhej artwork enough horizontal space and keep the portrait artworks uncropped. Use short, accurate captions informed by the actual artwork.
4. **Start with native navigation and image links.** Use regular anchors to groups and originals so everything works without JavaScript. If a larger in-page viewer is later approved, progressively enhance those links and verify opening, closing with Escape, focus return, touch, and keyboard navigation. Remove click-only overlay code for the migrated graphic groups and avoid adding autoplay or layout animation.
5. **Control image cost after reviewing output quality.** Supply intrinsic dimensions, lazy-load below-the-fold previews, and use appropriately sized sources where needed. Preserve every original and check artwork lettering, logo edges, color, and transparency when evaluating preview derivatives. Measure the network difference locally before claiming a transfer reduction.

## Acceptance checks for implementation

- Reconcile the rendered inventory against all 20 graphic originals and both client marks. Confirm the seven website projects and compilation destination are preserved.
- Check narrow phones, tablet widths, desktop, landscape, and 200% zoom. Verify shared gutters, readable captions, uncropped artwork, no horizontal overflow, and no changes to website screenshot layout.
- Test native fragment navigation on direct load and through Back and Forward. Check keyboard focus and artwork access with JavaScript disabled. Confirm the hero portrait and crystal parallax, navigation, About, technical skills, and Contact remain intact.
- Compare artwork requests and layout stability before and after the redesign. Keep implementation changes limited to the approved graphic showcase scope.
