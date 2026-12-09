# Website Development showcase implementation

Implemented locally on `portfolio-ui-refresh`. The baseline was the working tree at the start of this pass, including the approved Graphic Design changes. No commit or deployment was made.

## Modified files

| Path | Change |
| --- | --- |
| [index.html](index.html#L108) | Removed the redundant Project Gallery introduction and rebuilt the seven website entries under `.web-showcase`. Restyled the existing compilation link through new markup. |
| [style.css](style.css#L802) | Added Website Development rules scoped to `.web-showcase`. Removed unused legacy website-gallery rules. The shared Portfolio wrapper now has an explicit width to preserve the existing grid after removal of the intrinsic-size legacy containers. |
| [WEBSITE-SHOWCASE-IMPLEMENTATION.md](WEBSITE-SHOWCASE-IMPLEMENTATION.md) | Recorded decisions, verification, and limitations. |

## Design and content

- Graphic Design remains first under `#portfolio`, followed by Website Development under the preserved `#section-gallery-7` fragment. Both use the existing `.site-grid`, Poppins, and brand palette.
- The seven projects use alternating 60/40 desktop rows. Images and copy are vertically centered with thin rules separating projects. Below 769px every screenshot comes first, following the same source order across all projects.
- Each original screenshot is rendered at its intrinsic aspect ratio with explicit dimensions, lazy loading, and asynchronous decoding. No screenshot files were edited or re-encoded.
- Each project has a concise description, a category supported by the previous copy, and a visible **Visit Website** link. Only McAsia names technologies because WordPress, WooCommerce, WPBakery, and Woodmart were documented in its existing entry. The source described two projects as ongoing without dates, so the new copy describes their purpose without asserting current status.
- The existing compilation destination now appears as a labeled text link after the final project. No JavaScript or dependencies were added.

## Dependency cleanup

Removed the legacy project intro and category wrappers, screenshot containers and hover effect, gallery visibility rules, generic website description wrappers, and old compilation styles after checking their consumers. The approved Graphic Design styling and lazy-loaded previews, Contact layout rules, and footer styles were retained.

## Verification

- Compared navigation, hero, About and technical skills, Graphic Design, Contact, and footer markup with the captured working-tree baseline. The shared grid definition and Graphic Design CSS matched, and `script.js` was byte-for-byte unchanged. Checked the declared screenshot dimensions against the seven PNG headers and confirmed all live on-page fragment targets are unique and present. `git diff --check` passed.
- In headless Chrome at **320, 390, 820, and 1440px**, confirmed no horizontal page overflow, matching approved section geometry, matching Graphic Design artwork and grid geometry, and correct image-to-copy placement for every project. Screenshots retained their original ratios. Desktop and mobile captures were visually reviewed at 1440 and 390px.
- Compared all seven project URLs and the compilation URL against the baseline. Verified direct fragment resolution for `#portfolio`, `#section-gallery-7`, both original client fragments, Logo Design, Client Work, and Poster Design.

## Verification limits

The browser regression comparison blocked the external Font Awesome kit in both versions to keep Contact geometry comparable. No production performance measurements, external destination availability checks, physical-device testing, or tests in another browser engine were performed.
