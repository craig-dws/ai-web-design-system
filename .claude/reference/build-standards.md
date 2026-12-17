# Website build standards

The single source for how we build. **Change a standard here and every future build follows.**
The build checklist (`build-checklist.md`) is the per-page tick-list of these standards; keep it
aligned with this file. Deep-dives are in the linked docs. Design-side standards (token naming,
base kit, anti-AI-look, house style) live in the `discoverweb-design-standard` skill.

## Images
- **Every image is optimised before upload, whatever its source.** Client-gallery, stock, or
  AI-generated images go through the same pipeline as design assets, no exceptions. There is no such
  thing as an image the AI drops in un-optimised.
- **Optimise before upload:** resize to roughly 2x display width, contained/section images
  ~1600px, full-width heroes ~2500px; compress (JPEG quality ~82). WebP Express serves WebP on
  the site, so do not pre-convert; just size and compress.
- **DPI is irrelevant for web.** Browsers render by pixel dimensions, not DPI, so "72dpi" changes
  nothing for display or file size. Only pixel dimensions and compression matter.
- **Rename** to descriptive, SEO-friendly, kebab-case filenames from the design; placeholders keep
  placeholder names.
- **Alt text** per `alt-text-guidelines.md`: descriptive for content images, empty for decorative.
- **SVGs inlined** as SVG Icon elements, not uploaded.
- Upload with `.claude/tools/optimize-and-upload.py` (scoped media REST API, no dangerous abilities).
- **Media library binding vs URL is tool-dependent.** Binding an image to the media library (media
  id) is best, it gives responsive `srcset`, WebP, alt and migration. **But the Breakdance
  3.0.0-beta.1 native MCP cannot bind media** (the schema forbids the only shape that renders,
  proven), so MCP-written images are referenced **by URL**. A URL image still serves WebP (WebP
  Express rewrites uploads-folder URLs) and keeps alt; it only lacks native `srcset`. To restore
  `srcset`, a human binds the images in the builder (pick from the library, ~30s each) as a batch
  pass, a responsive-images improvement, not a defect. Never use an external (Figma) URL, always the
  uploaded image. Revisit when the MCP supports binding.
- **No worked-out image? Build a placeholder, do not invent one.** For any page built without its
  imagery decided (any page with no design, or a design whose images are not final), put a
  **placeholder block** in the slot at the correct display size, per `image-placeholder.md`. Do not
  AI-generate or guess an image at build time, and do not leave the slot empty and let the layout
  collapse. Log every placeholder in the page record under **Outstanding images**.

## Image sourcing (a pass after the build, not during it)
Finding or creating the real images is its own pass once the layout is built, driven by the
**Outstanding images** lists in the page records. See `prompts/source-images.md`. The media library
was already checked during the build (Building in Breakdance), so the placeholders left are the slots
nothing there fitted. For each placeholder, in order:
1. **Client gallery first.** If the client supplied a gallery, search it for an image that fits the
   slot's subject and orientation, and use it if there is a genuine match.
2. **Else stock or AI.** If there is no gallery match, source a stock image or generate one, fit for
   purpose and licensed.
3. **Always optimise and upload** with the tool, set alt, then **swap the placeholder for the image**
   and clear the Outstanding-images row. Never bypass optimisation because an image "came from AI".
This pass is deliberately after the build so the layout is settled first; pouring images into a
still-moving layout wastes work.

## Typography
- Heading and body fonts from the design; substitute a non-webfont (e.g. Segoe UI) for the closest
  licensed webfont and record the decision.
- Sizes, line-heights and scale come from tokens; set the native Typography + Presets, not only CSS.

## Colour and tokens
- Every colour, type and spacing value references a token (`var(--...)`), never a hardcoded value.
- Populate the **native Global Settings** (Colours, Palette, Typography, Containers), not only CSS
  variables, so the palette is pickable and elements inherit. Differential writes only.

## Header and navigation
- **Sticky** (fixed on scroll, above content, content offset so nothing is hidden). On mobile,
  follow the design for what stays sticky, often the main bar sticks and the utility bar scrolls away.
- **Short on mobile:** main bar one row (logo, an icon-only CTA shown only on mobile, hamburger); a
  top/utility bar, if used, one row trimmed to what fits (phone and hours, drop the address if
  needed); at most two single rows, neither wraps.
- Built from `design/sitemap.md`, correct labels and slugs.
- **The menu is Breakdance's Menu Builder element**, never separate links and containers (see the
  next section). Every submenu opens from its label as well as its arrow, on click and on tap.

## Use Breakdance's dedicated element where one exists (WordPress plus Breakdance)
- **Where Breakdance has a dedicated element for a component, build it with that element, never a
  lookalike assembled from Divs, containers and Text Links.** Menus use the **Menu Builder**. Sliders
  and carousels, tabs, accordions and popups use their own elements (confirm the element's name in the
  builder's Add panel on the install). Repeating content uses the **Post Loop Builder**, and an On This
  Page list uses a table-of-contents element. **Forms use the site's form tool**: the agency default is
  Gravity Forms embedded in the page (`docs/24` in the design system), or Breakdance's **Form Builder**
  where the project records that choice. Never a hand-written HTML form. Agency rule (Jerald and Craig,
  17 December 2026).
- **Why.** The dedicated element is how a person edits the thing in the builder: adding a menu item, a
  slide or a tab is one action, not a rebuild. It also carries the behaviour (dropdowns that open from
  the label on click and tap, keyboard support, the mobile menu), which a lookalike has to reinvent and
  usually only half does. Breakdance's own guidance says its AI-facing Fundamental elements work
  alongside the specialised ones, and a specialised feature uses its corresponding element.
- **`html-to-page` cannot make these.** It builds only from the Fundamental primitives, so a menu or
  slider passed in as HTML comes out as exactly the lookalike this rule forbids. Place the dedicated
  element with the element tools (`edit-post`, `set-element-*`). **Whether the connection can place and
  fill a Menu Builder is unproven:** test it on the first build that needs one and record the result in
  `limitations.md`. If it cannot, leave a clearly labelled placeholder, write click steps for a person
  to add the element, and stop. Never fall back to a lookalike because the real element was awkward.
- *Found on SP&R, December 2026 (Jerald): the header menu was built by hand from separate links and
  containers. It was hard to edit, and the Our Services submenu opened only from its arrow, not from its
  label. Rebuilt with the Menu Builder.*

## Building in Breakdance (WordPress plus Breakdance)
Agency rules from Jerald, adopted 17 December 2026 (Craig approved), fitted to how the AI builds
through the Breakdance connection.
- **Native elements, no HTML or Code elements, so the client can edit everything in the builder.**
  Never a Code Block or HTML Code element for content or layout. Three named exceptions, each recorded
  in the page record: (a) a **form** is the site's Gravity Forms form placed in Breakdance's Shortcode
  element (the agency choice; Breakdance's Form Builder only where the project records it); (b) an
  **image placeholder** block (`image-placeholder.md`), which is temporary and replaced in the image
  pass; (c) a **video or map embed** goes in Breakdance's own embed (oEmbed) element, and a raw
  `<iframe>` only where that element cannot show it, recorded as a deviation. Confirm the embed
  element on its first use and record the result in `limitations.md`.
- **Responsive through Breakdance's breakpoints.** Every responsive value sits on a registered
  Breakdance breakpoint (read with `get-breakpoints`), stored on the class in the Selectors panel or
  on an element's own per-breakpoint control, where a person can edit it. Never an `@media` query
  outside the registered breakpoints, and never responsive CSS hidden in a Code Block. The
  AI-built Fundamental elements have no per-element design controls, so for them the class is the
  native place.
- **An element's built-in setting before CSS.** Where an element has a native control for the
  property (FAQ, Menu Builder, Post Loop, form, slider), set it there; `limitations.md` explains how
  to find the property path. Write CSS only where no control exists.
- **Unavoidable CSS follows the class naming convention** (`class-naming.md` in a build, `docs/28`
  in the design system): a `pg-` or `sc-` class in the Selectors panel, findable and checkable in one
  place. Not CSS inside an element's own Advanced, Custom CSS box. That box is allowed only for a
  developer's hand fix, logged in `build-log/` so the next person can find it.
- **Use the site's existing design style.** On a new site that is the approved design system; on a
  page added to an existing site, what the site already does (the `existing-site-page` skill). Never a
  new colour, type or spacing value to suit one page.
- **Reuse before inventing.** Use the reusable-section register (`build-log/GLOBAL-BLOCKS.md`) and the
  page type's reference design. Where neither covers it, duplicate the closest existing structure on
  the site and adapt it, rather than inventing a new layout.
- **Images: media library first, then a placeholder.** While building a page, look in the site's
  media library for an image that genuinely fits the slot's subject and orientation, and use it. Only
  where nothing fits, put a placeholder (`image-placeholder.md`) and log it for the image pass.

## Checking the build: which browser for which check
- **Visual checks use the Chrome DevTools connection only** (the chrome-devtools MCP, headless). It
  must be connected for every visual check. If it is not, stop and reconnect it; never fall back to
  another browser, the browser pane, or measurements alone.
- **The logged-in browser is for admin and editor checks only** (the builder, the templates list,
  wp-admin screens), never for visual checks, which must see what a logged-out visitor sees.
- **Editor checks run in the logged-in Chrome window through Claude in Chrome**, not the DevTools
  profile, which is not logged in. Open the page or template in the Breakdance editor, confirm it
  opens as editable elements with no error, and close it. **Look only: never save, update, publish
  or change a setting there.** If Claude in Chrome is not connected, the developer does the check in
  their own logged-in browser, as before.
- **An editor check every build batch**, alongside the visual check, not only at the end. A page
  that renders but will not open in the builder is then caught on the first batch.

## Interactive states
- Menu items change colour on hover; buttons change background or text; dropdown items get a hover
  treatment and an arrow/icon; links have a distinct hover and a visible focus state.
- All states from tokens; **link hover distinct from the brand colour**.

## Links to PDFs and other documents
- **A link to a PDF always opens in a new tab**: `target="_blank" rel="noopener"`. Applies to both
  build targets and to every link to a `.pdf`, whether in body copy, a button, a card or a download
  list. Agency rule (Craig, 8 December 2026).
- **Say so in the link.** Visible text or an accessible label names the file type and the new tab,
  for example "Annual report (PDF, opens in a new tab)", so nobody is surprised (WCAG 2.2 AA advice).
- Ordinary page links still open in the same tab. The rule is for documents, not for every link.

## Responsive
- Breakpoints from `get-breakpoints`; no invented `@media` queries.
- Where the design is desktop-only, derive the responsive layer with standard collapse patterns and
  record every derived value for design review at the gate.

## Editability and structure (humans log in and edit, not only AI)
The output must be navigable and editable by a person in the builder, not just correct on screen.
- **Descriptive CSS class names carry the meaning.** Element *names* (the structure-tree labels)
  cannot be set over the Breakdance MCP (see `limitations.md`), so navigability comes from meaningful
  BEM class names (`ees-hero__copy`, `ees-approach__intro`) plus Breakdance's own content preview in
  the tree. Keep classes descriptive and consistent, this the build CAN control.
- **Human element names are an optional manual pass, structural only.** If a person wants extra
  clarity they name the sections and major groups in the builder, not every leaf. A rebuild through
  `html-to-page` discards manual names, so do not invest heavily.
- **Each body block is ONE element holding all its paragraphs**, not one element per paragraph. A
  passage of two or three paragraphs under a heading is a single block, so it is **one Fundamental Text
  element with `tag=div`, the real `<p>` tags inside it, and the site's prose/body class applied** (the
  class that styles the `<p>` children), never a separate element per paragraph. This is the proven
  method: it renders identically and stays a single editable element where the copy lives in one place.
  Per-paragraph elements are hard to edit and bloat the DOM. Reserve separate elements for genuinely
  distinct blocks (a callout, a card, a multi-column layout).
  **Verify in `get-post-tree` that the block came out as one element**, since `html-to-page` otherwise
  emits one Fundamental Text element per `<p>`; consolidate if it split (see `limitations.md`).
- **Keep the structure shallow and sensibly grouped** (Section > Container > named groups) so a
  human can scan it. Do not nest for the sake of it.

## Accessibility (WCAG 2.2 AA, human-certified)
- Sane heading order, contrast meets AA, visible focus states, correct alt text.

## SEO basics
- SEO-friendly filenames and slugs, descriptive alt, sensible heading hierarchy, unique title and
  meta per page.
- **About and Contact page slugs carry the business name:** `about-<business-name>` and
  `contact-<business-name>` (e.g. `about-eastwood-eye-surgery`, `contact-eastwood-eye-surgery`).
  Agency default, it helps branded-intent searches. (Mildly redundant where the production domain
  already contains the business name, but keep it as the default for consistency.)

## Recovery before risky writes
- A recovery path must exist before a write that would lose real work: a manual snapshot, or
  existing coverage (daily backup, Breakdance revisions). For global-settings writes rely on the
  daily/full backup.

## Parallel work
- See `parallel-builds.md`: safe for independent page objects once the design system is locked;
  serialise global-style writes; claim work in `build-log/ACTIVE.md`.

## Content compliance (regulated niches)
Some clients are regulated (medical, dental, health, legal, finance). Where a client is regulated, keep
a **content-compliance reference** in the client's `.claude/reference/` (the niche's advertising rules,
for example AHPRA for medical practices) and **check every page's copy against it before it ships**, now
and in future. Treat a breach as a defect.

**The narrower carve-out on where copy is fixed.** For AHPRA-regulated clients the site still owns copy
during the build, as everywhere else, but only for changes that cannot alter a regulated claim.

- **On the site:** corrections, formatting, length fixes, headings, and non-clinical wording.
- **Back to ZilvaEdge:** any clinical claim, any outcome or benefit claim, any practitioner
  qualification, and any description of a treatment or service.

The reason is the order the checks run in. Those four categories are exactly what the AHPRA compliance
persona exists to check, and **it runs before the Doc, not after**. A change made on the site never
passes it. Editing one of them directly on the site does not just skip a review step, it puts a
regulated claim live that nothing has ever checked.

## See also
- `design-for-build-checklist.md` — the designer-facing side: how to set up the Figma design so the
  build goes cleanly. Give it to the designer, and check the design against it at handoff.
- `limitations.md` — what the tools **cannot** do, and the workaround for each. Consult it before
  attempting something that may not be supported; do not retry a proven limitation.
- `build-checklist.md` — per-page enforcement of these standards
- `image-placeholder.md` — the placeholder block for images not yet worked out, and the sourcing pass
- `deferred-passes.md` — what is finished after the build, not during it (images, internal links, SEO
  meta), and the rule that these are recorded once as expected, never re-flagged as defects
- `alt-text-guidelines.md`, `parallel-builds.md`, `connect.md`
- the `breakdance-limits` skill — Breakdance constraints and the native-MCP build method
