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
- Use the existing site components: Spacer (variant prop), Hero_accent-line, buttons (`button is-flex`, `button is-secondary`), CTA (component id `017ae79b-e738-ceee-1115-eb71b6bc7880`; for a tinted contact band wrap the instance in a `background-color-brand-subtle` div), Navbar, Footer.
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
| Equipment Rentals (static, rebuilt from an empty page) | `6af3729fc0f4d4b03ff06a7b` | `/rental` | |
| Transmission Delivery (static, duplicated from Production Spaces) | `6afc7ebfd4ebac5a3c7845c4` | `/transmission-delivery` | |
| Authorized Distributor (static, duplicated from Transmission Delivery) | `6afcbbd32629c9ec552c7162` | `/authorized-distributor` | Manufacturers `6afcbbe136b71b9eb7735608` (collection list) |
| Systems Design & Integration (static) | `6afcbd89e5e28fd37f0c6d0f` | `/systems-design-integration` | |
| Managed Studio Services (static) | `6afcbe7f2174b0705e4e56f0` | `/managed-studio-services` | |
| Equipment Sales (static) | `6afcc02c08be3d8ec05172db` | `/sales` | Featured Equipment `6afcc02fb8c4a4eb58b662a0` (collection list) |
| Custom Engineering & Fabrication (static) | `6afcc2f65d702d810b221380` | `/custom-engineering-fabrication` | |
| About AMV (static, duplicated from Custom Engineering & Fabrication) | `6b05a058678326aa5353c7ad` | `/about` | |
| AMV Digital Media (static, duplicated from Equipment Rentals) | `6b11593839eec1bcf154856a` | `/digital-media` | |
| AMV Gateway (static, duplicated from AMV Digital Media) | `6b115e54ec76302bc8b1e779` | `/gateway` | |
| AMV Westar (static, duplicated from AMV Digital Media) | `6b115e55ee0b7d872ea4d321` | `/westar` | |
| Manufacturers Template (auto-created, unused) | `6afcbbe136b71b9eb773560e` | `/manufacturer/<slug>` | Manufacturers |
| Style Guide (draft) | `6ae0d69035ac2bac3961b4d1` | `/style-guide` | |

### Detail template pattern (Mobile Units and Studios)

- Hero: `section_stage-hero` > `stage-hero_content` (text box) + `stage-hero_fade` (white gradient into the photo) + `background-image-wrapper hero-right`. Breadcrumb: `breadcrumb_component text-size-regular` > `breadcrumb_list` > `breadcrumb_link text-style-link` / `breadcrumb_divider` / `breadcrumb_current`.
- Tabs: default Webflow Tabs. `stage-detail_tabs` > `stage-detail_tabs-menu is-sticky` (sticky under the navbar) with `stage-detail_tab-link` (label div `text-size-regular text-weight-bold`) and `stage-detail_tabs-content` > `stage-detail_tab-pane`. Active tab colour is the class's Current state in the Designer.
- Tab section header: Hero_accent-line, Spacer, `heading-style-h2`, Spacer, `text-size-regular text-color-blue` line, then content in a `margin-top-medium` wrapper.
- Studios tabs: Overview (`stage-detail_overview-grid` 3 columns: highlights `mobile-detail_overview-content`, floor plan `stage-detail_floor-plan`, Quick Specs `mobile-detail_specs-content` with the spec table), Tech Specs (`spec-sheet_component` > `stage-detail_specs-grid` of `stage-detail_spec-card`), Gallery (`gallery_component` > `gallery_list-wrapper` > `gallery_list` > `gallery_item` > `gallery_image`; bento grid, first photo 2x2).
- Gallery lightbox: the "Unit Lightbox" component (`unit-lightbox_*` classes, `data-unit-lightbox` attributes) plus a script-only HtmlEmbed at the top of the detail section.
- Floor plans (Mobile Units): `floor-plan_*` classes. Spec sheet tab: `spec-sheet_*` classes.

### Transmission Delivery page pattern

- Rebuilt to the client's second mock (December 2026). The client said not to publish and publishes this page themselves (they did so on 8 December 2026): leave changes in the Designer and say so. Once the rebuild is live, check new unpublished changes by simulating them on the live page with Playwright.
- Hero: light hero, `stage-hero_content is-wide` > `padding-section-small background-color-alternate` > `slide-in-bottom-300` > h1, Spacer 8, `slide-in-bottom-400` > p `text-size-medium`. No accent line and no blue tagline (not in the mock).
- One section `section_transmission` > `transmission_component` with four blocks: `transmission_block`, then three `margin-top-large` wrappers. Each block: `slide-in-bottom-200` > `section_header` > h2 `heading-style-h2` (dark, no accent line), then `slide-in-bottom-300` > `margin-top-small` > content.
- What We Do: two `team_grid is-4-col` rows (combo on the existing divider grid: `minmax(0, 1fr) auto` x3 columns plus a wider last column `minmax(21rem, 1fr)` so the longest heading "CLOSED CAPTIONING, TRANSLATION & AD INSERTION" sits on 2 lines (client request), padding-top 0; 2 items a row on tablet; 1 column on mobile) of `team_item` (h3 `heading-style-h3 text-color-blue`, p `text-size-regular`) with separate divider elements between them: `team_divider is-blue` (combo: Blue/300, same colour as the `section-divider`), the middle one `team_divider is-blue is-tablet-hidden` (hidden on tablet where it would start a row, back on mobile where every divider is a horizontal line). A `margin-top-small` > `section-divider` sits between the two rows. The client rejected the first build with `divided-list_item` left borders: the divider must be its own element, centred in the gap (equal space on both sides).
- The AMV Team: `grid-autofit-small is-3-col` of 3 link blocks with the classes `doc-card_component is-facility border-radius-medium` (`is-facility` combo, renamed from `is-link`: text-decoration none, side padding Spacing/medium, Blue/300 border like the mock; `border-radius-medium`: existing 8px radius utility, the mock's cards are rounded and the base card stays square for Rentals; an empty unused combo `.doc-card_component.border-radius-medium` is left over because the API refused to remove it) (the client asked for the whole card to be a link; page links to the Digital Media / Gateway / Westar pages, `aria-label` with the facility name): img `facility_logo is-small` (official logo, Max Width/xxsmall), p `text-size-regular text-color-primary` (inside a link block text turns link blue and underlined: always give it an explicit Style Guide text colour class and take the underline off the link), `doc-card_footer is-full` (combo: width 100%) > `facility_card-footer` (flex, space-between) > `facility_icon-row` (pin svg + location p `text-size-medium text-weight-bold text-color-blue`) + div `facility_card-arrow` (round brand-blue circle with an `icon-1x1-small text-color-alternate` chevron; decoration only, the card is the link). To turn a built div into a link: build an empty `<a class="...">` with WHTML, move the children in, delete the old div, then `set_link` the page.
- Proven Across: `tag-bar_component is-plain` (combo: transparent, no padding, space-between) with `text-size-regular text-weight-bold text-color-blue` labels and `footer_divider background-color-primary` dividers, then `margin-top-small` > `photo-strip_list` (5 columns) of `slide-in-bottom-200 ... -600` > `photo-strip_image-wrapper` > `photo-strip_image`.
- Contacts: the spec table in the mock's plain line style (client: build the table exactly like the mock): `spec-table_component is-plain` (combo: no outer border, transparent) > `spec-table_row is-3-col is-plain` (combo: 1.4fr 1fr 1.4fr, transparent so the stripes go, Blue/300 bottom line; 1 column from mobile landscape down). Every cell is `spec-table_value text-size-regular` (the value class has no right border), header cells add `text-weight-bold`. Phone numbers are plain text as in the mock, emails are `text-style-link` mailto links.
- Tag row on small screens: `footer_divider` is hidden from mobile landscape down, so `tag-bar_component is-plain` becomes a grid there (tablet `1fr auto 1fr auto 1fr`, 3 labels a row; mobile `1fr auto 1fr`, 2 labels a row) and the dividers carry page-only combos on `footer_divider background-color-primary`: 1st and 5th `is-mobile-visible` (display block from mobile landscape down), 3rd `is-mobile-only` (hidden on tablet, shown on mobile); the 2nd and 4th stay plain, so they hide on mobile where they would end a row. The base classes are untouched, so other pages are not affected.
- Contacts table on mobile: `spec-table_row is-3-col` stacks to one column from mobile landscape down, so the header row (Division / Phone / Email) sits in a `hide-mobile-landscape` wrapper (existing utility) as the first child of `spec-table_component`; each contact then reads as one striped block, and every cell starts with a mobile-only label (client request: "DIVISION: ...", "PHONE: ...", "EMAIL: ..."): `<span class="show-mobile-landscape">` > `<span class="text-weight-semibold">` with the label text and a trailing space (WHTML drops a plain space between tags: write `&nbsp;` inside the label span). `show-mobile-landscape` is a new utility (display none; inline from mobile landscape down), the counterpart of `hide-mobile-landscape`; still to be shown on the Style Guide page. The wrapper keeps the row striping the same. The facility pages still show the stacked header on mobile.

### Authorized Distributor page pattern

- Hero: same light hero as Transmission Delivery, with the breadcrumb on top.
- Section `section_distributor` > `distributor_component`.
- Logo grid (Manufacturers collection: Name, Logo, Website): `manufacturer_list-wrapper` > `manufacturer_list` (5 / 3 / 2 columns) > `manufacturer_item` > link `manufacturer_card` (bound to Website, new tab) > `manufacturer_logo` (Logo) + h3 `heading-style-h4 text-color-heading` (Name, fallback while a logo is missing) + `manufacturer_arrow text-color-blue` with an `icon-1x1-small` svg.
- Button: `margin-top-medium text-align-center` wrapper > `button is-secondary`.
- Help bar: reuses `tag-bar_component` with `icon-1x1-large text-color-blue` svgs, `footer_divider background-color-primary` and `team_item` text blocks.

### Systems Design & Integration and Managed Studio Services pattern

- Both use the light hero and one `section_systems` / `section_managed` per band: section > `padding-section-small` (+ `background-color-brand-subtle` or `background-color-primary` for a tinted / dark band) > `padding-global` > `container-large` > `systems_component` / `managed_component`.
- Title + text columns: `team_grid` rows (3 columns with `team_divider`, rows split by `team_line`) or `process_list` (6 columns) of `team_item` (h3 `heading-style-h4`, p `text-size-regular`).
- Numbered steps: `process_list` > `process_line` + `process_item text-align-center` > `process_number` (number in `text-size-medium text-color-alternate`), title `text-size-regular text-weight-bold text-color-blue`.
- Image + text cards: `photo-strip_list` (5 columns) or `home-services_grid` (4 columns) with `stage-detail_spec-card` > `team_item` > `photo-strip_image`.
- Contact band: `tag-bar_component` with `process_item text-align-center` blocks (`button` + `text-style-link text-size-large`).
- Use Paragraph (not TextBlock) for short labels built by the API, so `set_text` works in nested builds.
- Systems Design & Integration contact: the site's `CTA` component (props: Title, Link 1-4, Text 1-4; same as the Mobile page) inside a plain `background-color-brand-subtle` div placed after the last section, so the component itself is not changed. Hero tagline uses `text-size-medium text-weight-bold text-color-blue`. Section h2 headings on this page use `heading-style-h2 text-color-blue` (client request: an h2 tag takes the h2 style class, not `heading-style-h3`); the other new pages still have `heading-style-h3 text-color-blue` on their h2s.

### Managed Studio Services clean-up (reusable classes added)

- Divided columns: `divided-list_component` (overflow-x clip, overflow-y visible so items can slide in) > `divided-list_list` (6 columns from 1440px, 3 below, 2 on mobile landscape, 1 on mobile portrait; margin-left -1rem so the first divider of every row is clipped; hard-coded because a variable cannot be negative, keep it equal to the item padding Spacing/xxsmall) > `divided-list_item` (left border + side padding). Centred label variant: `divided-list_item is-centered`. Five-column variant: `divided-list_list is-5-col` (5 columns on desktop, 3 / 2 / 1 below), used for Solutions on Systems Design & Integration with image + title + text items. Used for What We Do and Who We Support.
- Heading with a line to the right: inside `section_header`, `heading-line_component` (bottom-aligned) > h2 + `heading-line_line` (1px, Blue/300, sits on the heading's baseline via margin-bottom Spacing/xtiny).
- Image card with a flush image: `media-card_component` (Hover state copied from the home `service-card_component`: Background/brand-subtle, Brand/blue-light border, shadow 0 8px 32px -8px, 300ms; no text colour change) > `photo-strip_image-wrapper` > `photo-strip_image` (the client added the hover zoom on these) + `media-card_content`.
- Photo banner: `cta-banner_component background-color-primary` > `background-image-wrapper` > `background-image`, `cta-banner_overlay` (hard-coded navy gradient: photo shows at the left and right edges, dark behind the text; flat 90% navy on tablet and below), `cta-banner_content` > `padding-global` > `container-large` > ... > `cta-banner_text` (padding-left 36% on desktop, 0 on tablet and below) > `max-width-large` > `team_item` (h2 `heading-style-h2 text-color-alternate`, p `text-size-medium text-color-alternate`).
- Tighter section spacing: `padding-section-bottom-small` on a section that follows a white section.
- The other new pages still use the older `stage-detail_spec-card` cards, `tag-bar_component` and plain headings.

### Custom Engineering & Fabrication page pattern

- Light hero with `stage-hero_content is-xwide` (40rem from Grid Columns/large, 32rem on tablet and below) so the H1 sits on 2 lines; tagline `text-size-medium text-weight-bold text-color-blue`. Then `section_custom` > ... > `custom_component` bands: tinted capabilities band (`grid-autofit-small` of `media-card_component` > `photo-strip_image-wrapper` + `media-card_content`, h3 `heading-style-h4 text-color-blue`), photo banner (`cta-banner_component background-color-primary` with `cta-banner_overlay is-left`: dark on the left, photo on the right; text in `max-width-large` > `team_item` with Hero_accent-line and h2 `heading-style-h2 text-color-alternate`), contact on a `padding-section-small background-color-brand-subtle` band: `contact-split_component` (the client's grid, 1fr 1px 1fr, vertically centred, 1 column on mobile) > `team_item align-center` (name `text-size-medium text-weight-bold`, address, phone, email) + `footer_divider is-100%` + `process_item text-align-center` (company name until the Bogota Fab Works logo is uploaded, then `display-inline-flex gap-small align-center` row with the website link and an `icon-1x1-small text-color-blue` external-link svg). Section h2s use `heading-style-h2 text-color-blue`.

### About AMV page pattern

- Hero: the Home page's dark hero, reused: `section_home-hero background-color-primary` > `background-image-wrapper` > `background-image` + `home-hero_overlay is-strong` (combo: same as Home on desktop; darker left-to-right gradient on tablet and a near-flat navy overlay on mobile so the white text stays readable; hard-coded gradients), then `padding-global` > `container-large` > `padding-section-small` > `home-hero_component` (h1 `heading-style-h1 text-color-alternate`, Hero_accent-line, `max-width-30rem` > p `text-size-medium text-color-alternate`). No load animation (the Home one is a Designer interaction).
- Then `section_about` > `padding-section-small` > `padding-global` > `container-large` > `about_component`, all on white. A divider line closes the Our Story and What We Do Now blocks: last child of the `about_component`, `margin-top-small` > `section-divider` (reusable: 1px, full width, light Blue/300 variable). The client tried it as a separate element between sections and asked to move it back inside.
- Our Story: section header, `margin-top-xxsmall` > `team_item` of normal Paragraphs `text-size-regular`, full container width (client asked for normal paragraphs, not Rich Text).
- What We Do Now: `feature-card_list` (2 columns, 1 on tablet and below) of `divided-list_item is-accent` (3px blue left border; the client wants it kept at 3px) > `team_item` (h3 `heading-style-h4 text-color-blue`, p `text-size-regular`). Items are ordered row by row so each column reads like the mock.
- Closing: `text-align-center` > `max-width-large align-center` > p `text-size-medium text-weight-bold text-color-blue`, then `margin-top-medium` > `about_image` (5 / 1 banner image, 2 / 1 on mobile; placeholder until the Chelsea Media Center photo is uploaded).
- Scroll reveal: `.section_about` is in `PAGES`.

### Equipment Rentals page pattern

- The client emptied the page, so it was built from the Body: `page-wrapper` > Global / Styles (`709063bf-aea1-1613-5cbe-999d793afe35`), Navbar_component (`ec6e4d25-0e0f-3d8d-f3f4-879144d9109a`), `main-wrapper` (tag main, set with `set_tag`), Footer (`073744b2-5e15-b9c7-da10-825eb139afa6`). Use the same recipe for any other empty page.
- Light hero (`stage-hero_content is-wide`): Hero_accent-line, Spacer 16, eyebrow p `text-size-medium text-weight-bold text-color-blue`, Spacer 8, h1, Spacer 8, p `text-size-medium`.
- Then `section_rental` > `padding-section-small` > `padding-global` > `container-large` > `rental_component`.
- Categories (white): `grid-autofit-small` of `media-card_component` > `photo-strip_image-wrapper` > `photo-strip_image` + `media-card_content is-grow` (combo: flex-grow 1, so the text area fills the card) > h2 `heading-style-h3 text-color-blue` + `doc-card_footer` > `text-style-link` "VIEW DETAILS →" (link `#` until detail pages exist). The client wants the link at the bottom of every card.
- Rental Forms & Documents (tinted band): section header, `margin-top-medium` > `home-services_grid is-tablet-2col` (combo: 4 columns on desktop, 2 on tablet and mobile landscape, 1 on mobile portrait; the combo needs its own tiny rule because its tablet rule outranks the base class) of `doc-card_component` (reusable stacked card: flex column, full height, border, white) > `doc-card_icon text-color-blue` > svg `icon-1x1-large`, h3 `heading-style-h4`, p `text-size-regular`, `doc-card_footer` (margin-top auto, so the link sits at the bottom of every card) > `text-style-link` "VIEW & DOWNLOAD →" (link `#` until the files are uploaded). The client asked for the icon on top and the link at the bottom.
- Rental Contacts: the `CTA` component appended to `main-wrapper` (Title "RENTAL CONTACTS", East Coast 212-727-1234, West Coast 818-827-0922).
- Scroll reveal: `.section_rental` is in `PAGES`, `.doc-card_component` in `ITEMS`.

### AMV Digital Media page pattern

- Source: the client's zip (mock `DigitalMedia_Mockup.png`, copy `DigitalMedia_COPY.docx`, `IMAGES` folder). The copy document wins over the mock text; its notes: no eyebrow in the hero, facility names in black. Photos were resized to JPEG and uploaded as site assets (`amv-digital-media-hero / -aws-elemental / -control-room / -dish`).
- Matched to the client's mock on 8 December 2026 (not published: a site publish would also push the Transmission Delivery changes the client publishes themselves): accent line removed, h1 `heading-style-h1` > span `facility_heading` (new layout class: flex, centred, wraps, gap Spacing/xtiny) > img `facility_heading-logo` (new size class: height in em so it follows the heading size, 0.8em set by the client, width auto, so the AMV letters and the name are the same height at every breakpoint; asset `amv-logo-mark.jpg` `6b185ffd5fab48118ec5f85e`, the AMV mark cropped from the official logo) + span `text-color-blue-bright text-style-nowrap` "DIGITAL MEDIA" (`text-color-blue-bright`: new text colour class the client asked for, for the mock's light blue; bound to the new Theme variable Text/blue-bright > new Base variable Blue/400 `#0098f0`; no existing class or variable was changed; still to be shown on the Style Guide page) (client: name as blue text next to the logo, same height as the AMV letters, like the mock; on mobile portrait the name wraps under the logo). The client set the hero box back to `is-medium` (30rem), `facility_heading` to nowrap and the logo to 0.8em: the name is meant to run past the box over the photo fade, as in the mock. So the heading's wrapper is `slide-in-bottom-300 z-index-2` (existing utility; `stage-hero_fade` comes later in the box and would otherwise cover the overflow; page-only, the hero classes are untouched), and `facility_heading` wraps on mobile portrait only so it cannot overflow the phone. The subtitle is the client's h2, now `text-size-large text-weight-light` (24px; the bare h2 was 35px and read too big against the mock; no existing class sits at the mock's roughly 30px). Its wrapper div is `facility_subtitle` (new width-only class: width 100%, max-width Max Width/small 20rem, Max Width/xsmall 16rem from mobile landscape down where the text drops to 20px), so the line breaks after "Streaming &" as in the mock at every width (client: use a max-width div up to the break). Contact table: the four data rows are `spec-table_row is-3-col is-unstriped` (new background-only combo: Background/alternate white on the row and on its nth-child(odd) state), so only the header row keeps the tint, as in the mock (client request). On mobile it follows the Transmission pattern (client request): header row inside a `hide-mobile-landscape` wrapper, every data cell starts with a `show-mobile-landscape` > `text-weight-semibold` label ("LINE: ", "PHONE: ", "EMAIL: "). Text colours matched to the mock with existing classes only: the dark headings (hero subtitle, hero lead h3, both section h2s, the contact name h3) carry `text-color-heading` (navy; headings otherwise inherit the gray body colour); body text stays Text/primary and blues stay `text-color-blue` (the mock's lighter blue on the hero name and its pure black body text have no class or variable). Both new classes still to be shown on the Style Guide page, tagline has `text-style-italic`, the three `photo-strip_image-wrapper` photos have `border-radius-small`, LinkedIn row uses a square LinkedIn svg `icon-1x1-large text-color-blue` and `text-style-link text-size-medium`. Kept from the copy DOCX against the mock: no eyebrow, 4 contacts.
- Light hero (`stage-hero_content is-xwide`) with the client's hero animation wrappers (first build): `slide-in-bottom-200` > Hero_accent-line, Spacer 16, `slide-in-bottom-300` > h1, Spacer 8, `slide-in-bottom-400` > p `text-size-large`, Spacer 8, `slide-in-bottom-500` > p `text-size-medium text-weight-bold` + `margin-top-xxsmall` > p `text-size-medium text-weight-bold text-color-blue`; image `background-image slide-in-right-400`.
- Then three white sections (the client rejected a tinted band and spec tables that were not in the mock: follow the mock's layout, no background colours of our own, typography only from the existing site classes): `section_digital-media` > `padding-section-small` > `padding-global` > `container-large` > `digital-media_component`.
- Intro: p `text-size-medium`, `margin-top-xxsmall` > ul `facility_list` (flex column, gap, left padding) of li `text-size-medium` with `<strong class="text-color-blue">` labels.
- Combined Facilities: `section_header` > h2 `heading-style-h2` (dark, no accent line, as in the mock), p `text-size-medium`, `margin-top-small` > `section-divider`, then two rows of `facility_grid` (3 columns 1fr 1fr 0.9fr, 2 on tablet, 1 on mobile): `facility_spec` (h3 `heading-style-h3 text-color-blue` + `margin-top-xxsmall` > ul `facility_list` of li `text-size-regular` with `<strong>` labels) twice, then `photo-strip_image-wrapper` > `photo-strip_image`. The second text column has the combo `facility_spec is-divided` (1px Blue/300 left border, full row height, left padding; removed on mobile): the mock's vertical divider between the two text columns. A `section-divider` (in a `margin-top-small` wrapper) also sits between the two rows, with equal space above and below, and another closes the block. The client checks every divider line in the mock: count them before building.
- Contact & Location: h2 `heading-style-h2`, `margin-top-small` > `facility_split` (1fr 2fr, 1 column on mobile): dish photo + `facility_contact` (flex column, gap) > `facility_icon-row` row (pin svg `icon-1x1-large text-color-blue` + `team_item` with h3 `heading-style-h4` and address `text-size-medium`), spec table with `spec-table_row is-3-col` rows (4 contacts from the copy document), `facility_icon-row` row (LinkedIn svg `icon-1x1-small text-color-blue` + `text-style-link`, link `#` until the client gives the URL).
- Animation wrappers: `slide-in-bottom-200` around the intro component and each section header block, `slide-in-bottom-300` around each content block.
- Built with `data_whtml_builder` (HTML string with the existing class names; it reuses the site classes, makes real ul / li / strong / svg elements, max 5 actions per call). Images inserted by URL come in without an asset: bind them afterwards with `set_image_asset`.
- Asset upload recipe: `create_asset` with the file's MD5, then POST to the returned S3 `uploadUrl` with the `uploadDetails` fields (acl, bucket, X-Amz-Algorithm, X-Amz-Credential, X-Amz-Date, key, Policy, X-Amz-Signature, success_action_status, Content-Type, Cache-Control) and the file last; 201 means done.

### Facility pages (AMV Digital Media, AMV Gateway, AMV Westar)

- The three facility pages share one set of layout classes (renamed from the first `digital-media_*` build): `facility_grid` (3 columns 1fr 1fr 0.9fr; combo `is-2-col` for two text columns), `facility_spec` (+ `is-divided`: vertical Blue/300 divider on the second column), `facility_list` (bullet list), `facility_split` (1fr 2fr: photo or address + contact block), `facility_contact`, `facility_icon-row` (icon + text row), `facility_logo` (official logo, max-width Max Width/xsmall). Each page keeps its own section names: `section_digital-media` / `digital-media_component`, `section_gateway` / `gateway_component`, `section_westar` / `westar_component`.
- Sources: one zip per page (mock PNG, copy DOCX, IMAGES folder, official logos). The copy DOCX wins over the mock; read its notes at the top (Westar: no eyebrow, official logos, Common Questions expandable, more vertical spacing between sections, keep all technical copy and contacts; Gateway: contacts still TBD). Contact tables include every contact in the DOCX.
- Hero (Gateway, Westar): the official logo (cropped JPG on white) is an `<img class="facility_logo">` inside the `h1 heading-style-h1` (WHTML builder accepts an img inside a heading), so the page keeps a real h1 with the logo's alt text. Then subtitle `text-size-large`, lead `text-size-medium text-weight-bold`. Digital Media still has a text h1 ("AMV DIGITAL MEDIA") from its first build.
- Gateway: intro p; Combined Facilities header + divider; row Transmission | IP & Streaming | fiber photo; divider; row Video & Audio | Fiber & Connectivity | racks photo; divider; `facility_split` Co-Location | Carteret Facility table (h3 `heading-style-h3`, spec table System / Detail); divider; Contact (dish photo + pin/address + 6-row 3-col table).
- Westar: sections use `padding-section-medium` (more space, per the DOCX). `facility_grid is-2-col` Satellite & Distribution | Centralized Master Control (+ master control photo); Common Questions as native `<details class="faq_item">` > `<summary class="faq_question">` (p `text-size-medium text-weight-bold` + chevron svg `icon-1x1-small text-color-blue`) + `faq_answer`, inside `faq_list` (top border; items have a bottom border). No JavaScript; WHTML creates them as DOM elements. Cedar Hill table full width; Contact = pin/address + `facility_spec is-divided` table (no photo).

### Equipment Sales page pattern

- Light hero, then `section_sales` > ... > `sales_component` bands.
- Intro cards: `grid-autofit-small` > `stage-detail_spec-card` > `team_item` (`photo-strip_image`, h2 `heading-style-h3 text-color-blue`, p `text-size-regular`, `text-style-link`).
- Featured Equipment (collection: Name, Brand, Image, Product Link): `product_list-wrapper` > `product_list` (8 / 4 / 2 columns) > `product_item` > `stage-detail_spec-card` > `team_item` (image, h3 `text-size-regular`, p `text-size-small`, `text-style-link` "VIEW PRODUCT").
- Contact row: `mobile-contacts_list` with `text-style-link text-size-large` links and a `footer_divider background-color-primary`.

## Scroll animation

- The client removed the scroll-reveal script from the site custom code (December 2026). The head code now says: scroll animations are NOT done in code; do not add a scroll animation script there. Earlier notes in this file about `PAGES` / `ITEMS` no longer apply.
- Animations use wrapper divs with the Webflow interaction classes `slide-in-bottom-200 / -300 / -400 / -500` (and `slide-in-right-400` on a hero image). The client's convention (Rentals page): hero items each in their own wrapper with rising numbers; in a section, `slide-in-bottom-200` around the section header (or the whole component) and `slide-in-bottom-300` around the following content block.
- To wrap an existing block by API: build an empty div with the class `before` the block, then move the block into it.
- Always read the site head code before writing it; the client edits it.

## Webflow MCP API limits (work-arounds)

- A Collection List source cannot be set to a multi-image / multi-reference field: ask the client to set the source in the Designer, then add and bind the child elements.
- Elements with CMS bindings fail inside nested builder calls: create them first, then bind with `set_settings`.
- The builder cannot create a tab link or pane: build a temporary Tabs element, move its 3rd link and pane into the real tabs, then delete the temporary Tabs.
- Conditional visibility, Lightbox element media and the "Current" state cannot be set by API: ask the client to do these in the Designer.
- Multi-class `set_style` needs the combo to exist: create an empty combo first.
- Webflow cannot keep a variable inside a gradient value, so gradients are hard-coded.
- Publishing is limited to once per minute.
- `set_text` inside a nested builder call is ignored for TextBlock (Heading, Paragraph and TextLink are fine), and `set_text` on the TextBlock fails afterwards: set the text on its String child (same element id with the last hex digit + 1).
- Collection List: set the source with `set_settings` key `source`, `static_json` `{"collectionId":"..."}`; bind an image with key `assetId`. Setting `sort` fails with a conflict error: ask the client to set the sort in the Designer.
- `set_link` with a page link inside a nested builder call is not applied (the link stays `#`); url, email and phone links are fine. Set page links afterwards with `set_link`.
- `calc()` with a variable in a style value is collapsed to the bare variable by the API, and the `sizes` attribute cannot be set on an image.
- Hero photos on API-built pages publish with a tiny `sizes` value (blurry image): ask the client to open the page in the Designer and republish, or regenerate responsive images.
- The client's scroll-reveal script hides images again in Playwright full-page screenshots: capture viewport by viewport instead.
- An element cannot be moved or inserted `after` a component instance: anchor `before` the next normal element instead.

## Saved recipes

- `webflow-recipes/nav-1533-collapse.md` — "Nav 1533 Collapse": custom CSS to collapse the navbar to its tablet layout below a custom width (currently applied at 1280px).
