# Scroll Reveal

Site-wide scroll animation for pages that do not use the legacy `slide-in-*` wrapper pattern.
Same motion as `slide-in-bottom`: 100px up + fade, 1s, outQuart. No wrapper divs and no extra
classes are needed in the Designer; the pages and elements are listed in the code.

## Where it is applied

Site settings > Custom code (added 2026-11-17):

- **Head code**: the "Scroll Reveal (setup)" `<script>`. Lists the pages (`PAGES`) and the
  elements (`ITEMS`), hides them before first paint and defines the animation.
- **Footer code**: the "Scroll Reveal (observer)" `<script>`. Reveals items as they scroll into view.

The current code lives in the site custom code; read it from there before editing.

## Pages using it

Transmission Delivery, Authorized Distributor, Systems Design & Integration,
Managed Studio Services, Equipment Sales, Custom Engineering & Fabrication, About AMV.
A page is matched by its section class (`.section_transmission`, `.section_distributor`,
`.section_systems`, `.section_managed`, `.section_sales`, `.section_custom`, `.section_about`).

Home, Mobile, Equipment Rentals and the two template pages (Mobile Units, Studios) still use the
legacy `slide-in-*` classes. Production Spaces (`/stage`) has no scroll animation yet.

## How it behaves

- Items that enter the screen together are revealed one after another, 100ms apart (max 700ms).
- An item inside another item is not animated on its own; it moves with its parent.
- The hero image slides in from the right; everything else comes from below.
- Items are hidden with opacity only and animated on reveal. Do not hide them with a transform:
  the hero has `overflow: hidden`, which clips shifted items so they are never detected.
- "Reduce motion" visitors, browsers without `:has()` and a failed script all end with the content
  simply visible (there is a 5s safety timer).

## Checking a page after it changes

When a page's structure is edited, new blocks may fall outside `ITEMS` and stay un-animated
(this happened to the Custom Engineering contact block, fixed 2026-11-24 by adding
`.contact-split_component`). Compare the page's blocks against `ITEMS` and add the missing selector.

## To change it

- **New page**: add its section class to `PAGES` in the head script.
- **New element type**: add its selector to `ITEMS` in the head script.
- **Remove**: delete both "Scroll Reveal" script blocks.

## Hover animations added the same day (Designer classes, no code)

- Card images zoom 5% and brighten on hover (600ms): `feature-card_image`, `photo-strip_image`,
  `service-card_image`, `mobile-detail_gallery-image` (same as the existing `gallery_image`).
  `photo-strip_image` and `service-card_image` sit in a clipping wrapper
  (`photo-strip_image-wrapper`, `service-card_image-wrapper`) so the zoom stays inside the image box.
- `text-style-link`: colour fades to Link/secondary on hover (300ms).
- `manufacturer_card`: border colour + shadow on hover (300ms), like the Home service cards.
- `button`, `footer_link`: 300ms colour transitions.

## About hero background (added 2026-11-24)

The About hero background image is not a reveal item (sliding a full-bleed background would show
its edges). It has its own load animation instead: fade in + slow zoom-out (scale 1.08 to 1, 1.6s),
as CSS in the About page head code (Page settings > Custom code > Head), keyframes `amv-hero-bg-in`.
To reuse on another page with a `section_home-hero`, copy that block into the page's head code.

## Footer (added 2026-11-24)

The footer animates on every page, not only the pages in `PAGES`: the head script has a separate
`FOOTER` list (`.footer_brand` and each child of `.footer_link-list`). Footer items rise 40px
instead of 100px, and the footer is clipped while the animation is active so it never adds scroll
below the end of the page. Tested at 1440, 820 and 390px on About, Home, Mobile unit, Equipment
Sales, Production Spaces and Equipment Rentals.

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

## Head code was overwritten once (2026-12-02)

The site head code was saved from an older copy by someone else: the footer animation, the About
items and `.contact-split_component` disappeared, while `.section_rental` and `.doc-card_component`
had been added. Both sets were merged back and a warning comment was put at the top of the script.
Before editing the head or footer code, always read the live code first
(`get_site_freeform_code`) and add to it; never paste a saved copy.
