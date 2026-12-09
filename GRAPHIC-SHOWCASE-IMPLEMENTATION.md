# Graphic Design showcase implementation

Implemented locally on `portfolio-ui-refresh`, starting from `0fdcba1`. The tracked working tree was clean before implementation and the approved audit was already present as an untracked file. This pass leaves the implementation uncommitted.

## Modified files

| Path | Change |
| --- | --- |
| [index.html](index.html#L119) | Added the scoped graphic showcase, editorial introduction, native group navigation, two named client galleries, five logo designs, and five posters. |
| [style.css](style.css#L663) | Added styles under `.graphic-showcase`. Removed graphic-only legacy rules and kept the shared rules used by the website projects and Contact. |
| [script.js](script.js#L1) | Removed the legacy graphic slider and client switcher. Preserved the existing parallax and email code. |
| [images/graphic-previews/](images/graphic-previews/) | Added 20 descriptively named WebP files. |
| [GRAPHIC-SHOWCASE-IMPLEMENTATION.md](GRAPHIC-SHOWCASE-IMPLEMENTATION.md) | Recorded implementation decisions and verification. |

## Design and interaction

- The new introduction uses the approved `.site-grid` and Poppins with navy, slate, white, and amber. Native links take visitors to Client Work, Logo Design, and Poster Design. The existing Portfolio introduction remains in place.
- Z Sonic opens with the NVMe SSD advertisement, chosen for its clear product focal point and diagonal composition. Ichthus opens with the magenta VZION monitor advertisement, which gives the display a clear visual center. The other four pieces per client are visible in normal page flow in two columns where space permits. Each client mark is used once.
- The logo gallery uses consistent square neutral fields and contained images. White keeps dark portions of the Z Sonic wordmark legible, while slate supports the orange Ichthus wordmark. The same image assets and proportions are preserved.
- The three portrait posters share a desktop row. The square and landscape posters follow in a separate row with column widths that give the two formats approximately equal image heights. In narrow layouts, artwork stacks and the logo grid uses two columns.
- Artwork previews link directly to the original PNG files. Visible captions and artwork-specific alt text give each piece a name and context. Gallery links use native keyboard navigation and a visible amber focus outline. No gallery JavaScript or viewer library is required.

## Legacy code removed and shared dependencies retained

Removed the four expanding slider rails, repeated and empty overlays, positional client switcher, graphic-only active-state rules, and responsive rail rules. This also removes the duplicated Logo and Poster ID. The existing client fragments `#section-gallery-1` and `#section-gallery-2` remain valid. Logo Design retains `#section-gallery-4` and Poster Design now uses `#graphic-poster-design`.

The `#portfolio` and `#section-gallery-7` fragments remain intact. The website gallery still uses the existing `.section-gallery`, `.section-visible`, `.image-container`, `.image-original`, and `.web-photo` CSS. The existing Portfolio compilation link is preserved.

## Image optimization

Created the previews with Chromium's local Canvas WebP encoder at quality settings of 0.94–0.97. Export dimensions were capped by artwork type and never enlarged beyond the source. Each preview declares intrinsic dimensions and uses lazy loading. The client identifier marks use their untouched originals. WebP previews retain transparency where the source is transparent and preserve the full canvas. The original PNG remains the full-resolution reference for fine lettering and exact color.

| Gallery | Original PNG bytes | WebP preview bytes |
| --- | ---: | ---: |
| Z Sonic Technologies | 33,791,445 | 1,136,506 |
| Ichthus Technology | 5,928,941 | 846,308 |
| Logo Design | 6,220,760 | 400,024 |
| Poster Design | 37,516,915 | 1,489,510 |
| **Total for 20 artworks** | **83,458,061** | **3,872,348** |

The preview set is **3.87 MB**, a **95.36%** reduction in file size. Including the two unchanged client marks adds 363,130 bytes for a total gallery image inventory of **4,235,478 bytes** before anyone opens an original. These are local file sizes. Browser transfer timing and production caching were not measured.

## Verification and remaining limits

- **Source scope.** Verified that the HTML preceding the new showcase and the HTML from the website group onward match the baseline after line-ending normalization. Confirmed the shared layout and website image rules are intact, the preserved JavaScript matches the baseline, and all 22 originals match the committed bytes. Confirmed all 20 local WebP files, original destinations, and the absence of duplicate IDs. `node --check script.js` and `git diff --check` passed.
- **Browser regression.** Compared the baseline and redesigned pages in headless Chrome at 320, 390, 820, and 1440 CSS pixels after the website screenshots and fonts finished loading. The seven website previews retained their measured widths, heights, left alignment, and link destinations. The compilation link and measured header, hero, and About bounds matched the baseline. Both mobile widths showed no page or showcase horizontal overflow.
- **Visual review.** Inspected desktop and mobile screenshots of the introduction, client artwork, logo contrast, and poster presentation. At both inspected widths the featured art retained its proportions. The desktop logo fields keep the marks legible, and the portrait poster row keeps the full compositions visible.
- **Interaction.** Verified the keyboard focus outline by tabbing to Logo Design and activated its fragment with Enter. Verified direct access to the Ichthus fragment and rendered artwork with JavaScript disabled. Pointer-driven hero parallax still responds. The email handler and its markup wiring were verified without launching a mail client.
- **Not tested.** Other browser engines, physical devices, assistive technology, destination availability on external websites, email-client handoff, and production performance were not tested.
