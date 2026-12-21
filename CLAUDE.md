# AMV Webflow project rules

Webflow site "style guide v2" (site id `6ae0d68e35ac2bac3961b43e`), built with Client-First naming.

## Rules from the client

- **New utility classes go in the Style Guide.** Any extra class added to the site must also be shown on the Style Guide page, in its own clearly labelled section or row.
- **Classes use variables.** Build utility classes the same way as the existing ones (e.g. `text-color-primary`): bind values to variables, not hard-coded values.
- **Text sizes:** use the existing `text-size-*` classes (tiny / small / regular / medium / large) for paragraphs and text. Do not add new typography variable groups.
- **Typography always from the Style Guide classes.** Never put font-size, font-weight, line-height or text color into a new class. Apply the existing Style Guide classes on the element instead (e.g. `text-size-regular`, `text-weight-semibold`, `text-color-*`, `heading-style-*`). New classes may only hold layout, spacing, border and background.
- **Line heights:** Number variables only, pointing at the 4 Base values (small 1.1, medium 1.2, large 1.4, xlarge 1.5). Pick the closest one.
- **Do not delete existing variables or classes without asking.**
- **Images sent in chat:** when the client sends an image without other instructions, reply with the text content of the image only. Do not change Webflow.

## Reusable components

- **Spec table** (label / value table, used on many pages): global classes `spec-table_component` > `spec-table_row` > `spec-table_label` + `spec-table_value`. Rows alternate tinted (Background/brand-subtle) and white, with a border between label and value. Text comes from Style Guide classes on the cells: label = `spec-table_label text-size-regular text-weight-semibold`, value = `spec-table_value text-size-regular`. Always reuse these classes for any new spec / data table; never make page-specific copies. Shown in the Style Guide "Spec Table" section. Add margin with a utility class on a wrapper, not on the component.

## Working rules learned from the client

- Talk to the client in Bangla (Banglish is fine). Keep replies short and say plainly what was done and what is left.
- Only touch the page the client is working on. If they say a page is finished (e.g. "Mobile Units template a kono touch korba na"), never change it, even for shared fixes: make a page-specific copy of the fix instead.
- Do not change the styles of existing classes. Add a new class (layout, spacing, border, background only) or reuse an existing one. Before creating a class, check whether another page already has a class doing the same job and reuse it; never make two classes for the same job.
- No CSS in custom code. All styling lives in Webflow classes; embeds may hold JavaScript only.
- Every element gets a Client-First class name (no unnamed divs).
- Use the existing site components: Spacer (variant prop), Hero_accent-line, buttons (`button is-flex`, `button is-secondary`), CTA, Navbar, Footer.
- Give every new CMS field a help text that says where it shows on the page, and put it in the matching field group (listing page group first, then one group per template section / tab).
- After every change: publish, then verify on the live site (allmobilevideo.webflow.io) with Playwright and screenshots before reporting.

## Site map (pages and CMS)

| Page | Page id | Live path | CMS collection |
|---|---|---|---|
| Home | `6ae0d69035ac2bac3961b4cc` | `/` | |
| Mobile (listing, Finsweet filters, card tooltip) | `6ae4fc18d35f0b5fa5af6cac` | `/mobile` | |
| Mobile Units Template (finished, do not touch) | `6ae50a6ca43174bb93995e25` | `/mobile/<slug>` | Mobile Units `6ae50a6ca43174bb93995e1f` |
| Production Spaces (studios listing) | `6af377896c7676999e8ec1dd` | `/stage` | |
| Studios Template | `6af379570dad849b03220882` | `/stage/<slug>` | Studios `6af379560dad849b0322087c` |
| Equipment Rentals | `6af3729fc0f4d4b03ff06a7b` | `/rental` | |
| Transmission & Delivery | `6afc7ebfd4ebac5a3c7845c4` | `/transmission-delivery` | |
| Digital Media | `6b11593839eec1bcf154856a` | `/digital-media` | |
| Gateway | `6b115e54ec76302bc8b1e779` | `/gateway` | |
| Westar | `6b115e55ee0b7d872ea4d321` | `/westar` | |
| Equipment Sales | `6afcc02c08be3d8ec05172db` | `/sales` | Featured Equipment `6afcc02fb8c4a4eb58b662a0` |
| Authorized Distributor | `6afcbbd32629c9ec552c7162` | `/authorized-distributor` | Manufacturers `6afcbbe136b71b9eb7735608` |
| Managed Studio Services | `6afcbe7f2174b0705e4e56f0` | `/managed-studio-services` | |
| Systems Design & Integration (the "Integrations" nav link) | `6afcbd89e5e28fd37f0c6d0f` | `/systems-design-integration` | |
| Custom Engineering | `6afcc2f65d702d810b221380` | | |
| Style Guide (draft) | `6ae0d69035ac2bac3961b4d1` | `/style-guide` | |

### Detail template pattern (Mobile Units and Studios)

- Hero: `section_stage-hero` > `stage-hero_content` (text box) + `stage-hero_fade` (white gradient into the photo) + `background-image-wrapper hero-right`. Breadcrumb: `breadcrumb_component text-size-regular` > `breadcrumb_list` > `breadcrumb_link text-style-link` / `breadcrumb_divider` / `breadcrumb_current`.
- Tabs: default Webflow Tabs. `stage-detail_tabs` > `stage-detail_tabs-menu is-sticky` (sticky under the navbar) with `stage-detail_tab-link` (label div `text-size-regular text-weight-bold`) and `stage-detail_tabs-content` > `stage-detail_tab-pane`. Active tab colour is the class's Current state in the Designer.
- Tab section header: Hero_accent-line, Spacer, `heading-style-h2`, Spacer, `text-size-regular text-color-blue` line, then content in a `margin-top-medium` wrapper.
- Studios tabs (two only, `stage-detail_tab-link is-wide`): Overview (`stage-detail_overview-grid is-stretch` 3 columns: highlights `stage-overview-content`, Floor Plan and Quick Specs each in `stage-detail_overview-column is-divided` (vertical divider); floor plan image `stage-detail_floor-plan` + `stage-detail_floor-plan-actions` with the Download Floor Plan (PDF) button; Quick Specs uses the spec table), then the Photo Gallery under the grid in the same pane (`stage-detail_gallery` > `gallery_carousel` > `gallery_arrow` buttons with `data-gallery-arrow="prev|next"` + `gallery_list-wrapper is-carousel` > `gallery_list is-carousel` > `gallery_item is-carousel` > `gallery_image`), and Tech Specs (`spec-sheet_component` > `stage-detail_specs-grid` of `stage-detail_spec-card`). There is no Gallery tab (client wants the photos under the overview).
- Studios hero: location logo `stage-hero_logo` (CMS "Location Logo", hidden when empty), `stage-hero_fade is-subtle`, Virtual Tour button text from CMS "Virtual Tour Button Text", opens in a new tab.
- Studios script embed (JavaScript only): removes Quick Specs rows with an empty value, removes links marked `data-hide-if-empty="link"` when the CMS file is empty, runs the carousel arrows and the lightbox.
- Studio Rentals bar on the Studios template: `mobile-contacts_list is-spread` with `footer_divider background-color-primary is-tall` dividers.
- Gallery lightbox: the "Unit Lightbox" component (`unit-lightbox_*` classes, `data-unit-lightbox` attributes) plus a script-only HtmlEmbed at the top of the detail section.
- Floor plans (Mobile Units): `floor-plan_*` classes. Spec sheet tab: `spec-sheet_*` classes.

### Transmission page pattern

- Hero uses `stage-hero_fade is-subtle`. Service grid: `team_grid is-4-col` > `team_item is-aligned` (subgrid, spans 2 rows so descriptions line up under 1 or 2 line headings) with `team_divider is-row-span` between them.
- Team cards: `doc-card_component is-facility border-radius-small is-muted`, footer link is `card-link-text` (same text + arrow link as the Mobile and Production Spaces cards; no circular arrow buttons).
- Category row: `tag-bar_component is-plain is-compact`.

### Transmission subpages (Digital Media, Gateway, Westar)

- Client wants these compact: sections use `padding-section-xsmall`, inner gaps `margin-top-xtiny` / `margin-top-xxsmall`, photos are plain `photo-strip_image` (3:2 landscape, no `full-height`).
- Hero: plain text parent line "Transmission & Content Delivery" (`text-size-regular text-weight-semibold text-color-heading text-style-allcaps` in a `margin-bottom-xtiny` wrapper), heading is text only ("AMV DIGITAL MEDIA", no colour-bar logo image), `stage-hero_fade is-subtle`. Done on Digital Media and Gateway (Gateway has no parent line, as in its mockup).
- Gateway hero framing (shows the Maverick truck): `stage-hero_content is-wide 25 is-tall` (min-height), `background-image-wrapper hero-right is-offset`, `background-image fit-lower`.
- Two-column facility table with a 25% first column: `spec-table_row is-narrow-first` (also `spec-table_row is-unstriped is-narrow-first`); bold system names use `spec-table_label text-size-regular text-weight-bold is-soft`.
- Westar: Common Questions is a plain two-column table, no accordion: `spec-table_component is-plain` > `spec-table_row is-unstriped is-narrow-first` > question `spec-table_value text-size-regular text-weight-semibold` + answer `spec-table_value text-size-regular`. Master Control photo is panoramic: `photo-strip_image is-static`. Hero has the parent line and text heading "AMV WESTAR".
- Stacking several utility classes by API needs the combo chain to exist: create empty combos first.

### Equipment Sales page pattern

- Featured Products grid: `product_list is-4-col` of `manufacturer_card is-product is-compact`, image `photo-strip_image is-widescreen` (16:9). Tile images are the client's standard 1200 x 750 JPGs with white margin (Drive folder "Featured Products_Tile Images...").
- Tile order comes from the CMS "Sort Order" number field (collection list sorted ascending); approved order is Tile 1 to 12 from the client's "FEATURED PRODUCTS TILES" doc.
- Link cards: `sales-link_card is-compact` (5:2). Quote uses `text-size-medium`. Sections use `padding-section-xsmall`, inner gaps `margin-top-xtiny`.
- Collection list sort by API: `set_settings` key `sort`, JSON `[{"fieldSlug":"sort-order","direction":"ascending"}]`.

### Authorized Distributor page pattern

- Manufacturer grid: `manufacturer_list is-8-col` (8 columns desktop, 4 tablet, 3 mobile landscape, 2 mobile) of `manufacturer_card is-compact` (fixed 5rem height, no arrow) with `manufacturer_logo is-cover is-compact`. The whole card links to the CMS "Website" (new tab); order comes from CMS "Sort Order".
- Logo files: tightly cropped, max 600px wide, named `manufacturer-logo-<slug>.png/svg`, alt "<Name> logo". An item without a logo shows its name as text.
- Section uses `padding-section-xsmall`.

### Managed Studio Services page

- Mockup: Drive "ManagedServices_Mockup_12_11.png". Gap under each section heading is 24px: Spacer small variant, or a `margin-top-small` wrapper.
- Spacer variant ids (prop `40b90888-064a-1249-b281-608e6a586b90`, set as a string with `set_component_instance_prop_values`): xtiny `f81a2a65-d203-5030-e897-0591c3fa2e97`, tiny `5f9ce713-c6f2-cce3-ea9e-978e2d47f317`, xxsmall `c021abf7-fab7-4f5f-d54c-17b140e444a9`, xsmall `3270ecc3-1882-5dbc-5181-e6037faa694b`, small `f56486ef-5a6a-264d-a851-ca3c16165fd7`, 40px `aeadebed-61cd-fee0-3b7a-272c13b81a97`.

- Who We Support is compact: sections above and around it use `padding-bottom-xxsmall`, list wrapper `margin-top-xtiny`.
- Contact email + phone sit side by side: wrapper `mobile-contacts_list` (wraps to two lines on mobile).

### Integrations (Systems Design & Integration) page

- Mockup: Drive "7A AMV Systems Design Integration_APPROVED.png".
- What We Do: section `padding-section-xsmall p-less-for-mobile`, Spacer under the heading set to the none variant (`2bfa208a-e4c6-5eb8-6542-3fc8adc2778e`), grids `team_grid is-compact`, divider `team_line is-compact` (16px instead of 24px).
- Process and Solutions content wrappers use `margin-top-small`.
- Solutions images: House of Worship = auditorium, Education = classroom.
- Not done yet: nav submenu (System Design & Integration / Custom Engineering & Fabrication); it needs a change to the global Navbar component.

## Webflow MCP API limits (work-arounds)

- A Collection List source cannot be set to a multi-image / multi-reference field: ask the client to set the source in the Designer, then add and bind the child elements.
- Elements with CMS bindings fail inside nested builder calls: create them first, then bind with `set_settings`.
- The builder cannot create a tab link or pane: build a temporary Tabs element, move its 3rd link and pane into the real tabs, then delete the temporary Tabs.
- Conditional visibility, Lightbox element media and the "Current" state cannot be set by API: ask the client to do these in the Designer.
- Multi-class `set_style` needs the combo to exist: create an empty combo first.
- Webflow cannot keep a variable inside a gradient value, so gradients are hard-coded.
- Publishing is limited to once per minute.

## Saved recipes

- `webflow-recipes/nav-1533-collapse.md` — "Nav 1533 Collapse": custom CSS to collapse the navbar to its tablet layout below a custom width (currently applied at 1280px).
