# Scroll animations: removed site-wide (2026-12-21)

**Client decision (2026-12-21): no scroll animations anywhere on the site.** Do not add a
`slide-in-*` class or any other scroll-into-view animation, in code or in the Designer. Only the
scroll animations were removed; every other function was kept (see "What was kept").

## What was done on 2026-12-21

- Every `slide-in-*` class was taken off every element: 15 pages plus the Footer and CTA
  components (243 elements). The wrapper divs were left in place as plain, classless divs, so the
  layout is unchanged. The `slide-in-*` classes themselves still exist (not deleted), just unused.
- `webflow-recipes/scroll-animation-restore-map.json` lists every element changed with its classes
  before and after. To bring an animation back, put the "before" classes back on that element.
- Hero images that used a combo on top of the animation class (`background-image` +
  `slide-in-right-400` + `fit-bottom` / `fit-left` / `fit-right`) now use the same combo directly
  under `background-image` (`.background-image.fit-bottom` 50% 0%, `.fit-left` 0% 50%,
  `.fit-right` 100% 50%, `.is-small` contain + 100% 50%). Same object-position as before.
- Home had two wrappers with an element-bound legacy interaction (not class-bound; the API cannot
  edit those). Each was replaced by a new plain div holding the same `heading-divider_line` child.
- Checked live on staging at 1440 / 820 / 390: no `slide-in` class in any page, nothing hidden at
  load, nothing fades while scrolling; tabs, lightbox, hover zoom, mobile menu, navbar and Lenis
  all still work.

## Also removed on 2026-12-21 (second request the same day)

- **Navbar load animation:** the smooth-slide CSS was taken out of the site head. The navbar still
  has the legacy interaction "Nav load aniamtion" (the API cannot delete it), so the site head now
  has `.nav_container { transform: none !important; opacity: 1 !important; }` to keep it still.
  If someone deletes that interaction in the Designer, this CSS can go too.
- **Tab-open animations:** page head CSS removed from the Mobile Units Template (Floor Plans) and
  the Studios Template; the interaction "Mobile Unit - Spec Sheets tab slide-in (click)"
  (`i-d47bf664`) was deleted. The old code is in `tab-open-slide-in.md`.
- **About hero background fade/zoom:** page head CSS removed from the About page.
- Checked live at 1440 / 390: navbar and hero do not move or fade on load, tab content appears
  without animation, tabs / lightbox / hover / mobile menu / Lenis still work.

## What is kept

- Hover effects (below) and Lenis smooth scroll (site head + footer code).

## History: how the scroll animations worked (before removal)

Legacy Webflow interactions are bound to classes. Any element with one of these classes slides in
and fades in (100px, 1s) when it scrolls into view; the number is the delay in ms:

- `slide-in-bottom-200`, `-300`, `-400`, `-500`, `-600`, `-700`, `-800`, `-900`
- `slide-in-right-400`, `slide-in-left-500`

The classes have no styles. To animate an element, wrap it in a plain div block and give the
wrapper one of the classes (never more than one, never nested).

## Where it is used

All pages: Home, Mobile, Production Spaces (footer only), Equipment Rentals, Equipment Sales,
Authorized Distributor, Transmission Delivery, Systems Design & Integration, Managed Studio
Services, Custom Engineering & Fabrication, About AMV, the Mobile Units and Studios templates,
and the Footer component (logo block 200, links 300 to 700).

## Pattern used on the pages

- Hero: each block gets its own wrapper, 200, 300, 400 ... in reading order.
- Each section: section header 200, following blocks 300, 400 ...
- Grid of cards: one wrapper per card, delays cycling 200, 300, 400 ... along a row.
- Flex rows with dividers (`tag-bar_component`, `mobile-contacts_list`, `contact-split_component`):
  one wrapper around the whole row, not around the items.
- Hero image on the right (`background-image` in `section_stage-hero`): no wrapper; the image has
  `background-image` + `slide-in-right-400`.
- Tab links: `stage-detail_tab-link` + `slide-in-bottom-200/300/400` on the link (a wrapper breaks
  Webflow tabs).
- CMS lists: wrap the card inside the collection item. Exception: `manufacturer_item` carries
  `slide-in-bottom-300` itself, because a wrapper inside the item made the cards unequal in height.

## Layout notes (learned when converting, 2026-12-02)

- A wrapper around a card in a grid stops the card from stretching to the row height. The card
  class needs `height: 100%`; this was added to `feature-card_component`, `divided-list_item` and
  `stage-detail_spec-card` (`media-card_component` and `manufacturer_card` already had it).
- Never wrap an element that is `position: absolute/fixed/sticky`, has `flex: 1`, or is a flex-row
  item between dividers.
- `footer_component` has `overflow: hidden`. Without it the footer items, which start 100px lower,
  add temporary scroll below the end of the page.
- The conversion was checked by comparing element positions before and after on 11 pages at 1440,
  820 and 390px: no element moved. Every slide-in element was confirmed to appear after scrolling
  on 13 pages at the same three widths.

## What is still custom code (not scroll animations)

- Tab-open animation on the Mobile Units and Studios templates: see `tab-open-slide-in.md`
  (hidden tab panes cannot be animated by scroll interactions).
- Navbar load animation: `nav-smooth-load.md`. Lenis smooth scrolling: `lenis-smooth-scroll.md`.
- About hero background zoom and Home whole-card hover: below.

## Hover animations (Designer classes, no code)

- Card images zoom 5% and brighten on hover (600ms): `feature-card_image`, `photo-strip_image`,
  `service-card_image`, `mobile-detail_gallery-image` (same as the existing `gallery_image`).
  `photo-strip_image` and `service-card_image` sit in a clipping wrapper
  (`photo-strip_image-wrapper`, `service-card_image-wrapper`) so the zoom stays inside the image box.
- `text-style-link`: colour fades to Link/secondary on hover (300ms).
- `manufacturer_card`: border colour + shadow on hover (300ms), like the Home service cards.
- `button`, `footer_link`: 300ms colour transitions.

## About hero background (added 2026-11-24)

The About hero background image has no slide-in wrapper (sliding a full-bleed background would show
its edges). It has its own load animation instead: fade in + slow zoom-out (scale 1.08 to 1, 1.6s),
as CSS in the About page head code (Page settings > Custom code > Head), keyframes `amv-hero-bg-in`.
To reuse on another page with a `section_home-hero`, copy that block into the page's head code.

## Home service cards: zoom on whole-card hover (added 2026-12-02)

The Designer can only style an element's own hover, so `service-card_image` zoomed only when the
image itself was hovered. A small CSS block in the Home page head code (Page settings > Custom code
> Head) zooms the image when any part of `.service-card_component` is hovered or keyboard-focused.
The Service Card is only used on Home; if it is added to another page, copy the block there or move
it to the site head code. The same pattern works for other cards
(`.card-class:hover .image-class { transform: scale(1.05); filter: brightness(1.05); }`).

## Turning card hover off on one page: `is-static` (added 2026-12-02)

`media-card_component` has a hover (border, background, shadow) and its `photo-strip_image` zooms
on hover. To remove both on a single page without touching the other pages, add the combo class
`is-static` to the card and to its image. The combo's hover state repeats the resting values, so
nothing changes on hover. Applied to the six cards on Custom Engineering & Fabrication and the four cards on Managed Studio Services.
Remove the combo from an element to bring its hover back.

