---
name: existing-site-page
description: Add a page to an existing client website that is already built, matching what the site already does. Use when the job is a new page on a live Elementor, Breakdance, WPBakery or WordPress block theme (Gutenberg, full site editing) site rather than a new build from a design. Covers cloning the site to a disposable local environment, taking an inventory of the site's own patterns, building by patterning an existing page, and transferring only the finished page back. Works with or without a design file.
---

# Add a page to an existing site

A different job from a new build. There is no design system to establish and no
tokens to sync: **the site already has them, and the new page must match.** The
measure of success is that a visitor cannot tell which page was added later.

This applies to four kinds of existing site:

- **Elementor.** See `elementor-limits`.
- **Breakdance 2.x** (no native MCP). See `breakdance-limits`. On Breakdance 3.0
  with the native first-party MCP, use the normal build path instead; this skill
  is for the reverse-engineering path.
- **A WordPress block theme** (Gutenberg, full site editing). See
  `gutenberg-limits`.
- **WPBakery** (formerly Visual Composer), usually bundled with an older
  commercial theme. See `wpbakery-limits`.

**Identify which one before anything else**, from the rendered source of any page.
`elementor-` classes mean Elementor. `breakdance` or `bde-` classes mean
Breakdance. `wp-block-` classes with `wp-block-template-part` wrappers mean a
block theme. `vc_row` and `wpb_` classes, and a "Powered by WPBakery Page
Builder" generator tag, mean WPBakery. The four have different write paths and
different risks, and the wrong assumption wastes the whole inventory.

**The block theme case is materially safer than the others** and the steps
below say where it diverges. Layout is readable block markup, and WordPress core's
own REST API is a first-party, permission-gated write path. There is no
reverse-engineered blob and no third-party write vendor is required.

**WPBakery shares most of that advantage.** Its layout is shortcodes, readable
plain text in the ordinary page content, written through the same core REST API
or WP-CLI, with no third-party write vendor. What it lacks is validation of any
kind, plus it has a Design Options stylesheet that may not rebuild on an agent
write. The steps below say where it diverges.

## The design source, when there is no design

Most of these jobs have no Figma frame, and that is expected. **The reference is
then an existing page of the same type on the site itself.** Sitting a new page
next to a built sibling and matching its structure is not a compromise; it is the
correct method, because the site's own pages are the design system.

Where a design file does exist, use it, but still take the inventory first: the
page must be built from the site's existing components, not from new ones
invented to match a drawing.

## Why the inventory step is not optional

An AI with no inventory falls back to the primitives it always knows (heading,
text, image, button) and hand-nests them into a bespoke pile. It renders, and it
matches nothing, reuses nothing, and is miserable to maintain. This has been
observed on real builds across builders. It is the same failure as emitting a raw
hex value instead of a token name: **the higher-level vocabulary existed, and the
agent never went and read it.**

So the rule is: **enumerate what exists, then compose only from that.** If
something needed has no existing equivalent, **stop and ask**. Never improvise a
bespoke section to fill the gap.

## The loop

### 1. Clone the site to a disposable local environment

- Clone the **whole site** (LocalWP, or All-in-One WP Migration, or the host's own
  pull). A global-settings-only export is **not** enough: it carries the tokens but
  none of the page patterns you need to match, and none of the version context.
- **Match the versions.** The clone must run the same builder version, and the
  same theme and plugins, as the target. Version skew is the most common cause of
  a page that will not import cleanly.
- Confirm you are working on the clone. **Never point an agent at the live site.**

### 2. Connect the agent to the clone only

- On the local clone, Application Passwords need HTTPS or
  `define('WP_ENVIRONMENT_TYPE','local');` in `wp-config.php`. LocalWP is not
  HTTPS by default, so that line is usually required. **Restart the site** after
  editing wp-config so PHP reloads it.
- Bind the layout-write capability for this project only. The capability is bound
  in the project; skills and agents call the capability, never the vendor tool by
  name.
  - **On Elementor or Breakdance 2.x**, that capability is served by a
    third-party plugin with broad privileges, under the guardrails in docs/18.
  - **On a block theme**, it is WordPress core's own REST API, authenticated
    with an Application Password. **Do not install a third-party write plugin on
    a block theme site.** It adds full PHP execution reach for no capability the
    core API does not already provide.
  - **On WPBakery**, the same: the core REST API with an Application Password,
    or WP-CLI where there is shell access. WP-CLI is preferred where available,
    because it can also export the element registry. **No third-party write
    plugin.** Inherited sites often have a security plugin that blocks the REST
    API or Application Passwords, so check before planning around the REST path.
- **Verify with one read-only call before any write.** On a block theme or
  WPBakery, read one page with `?context=edit` (or `wp post get`) and confirm you
  get the raw content back, not just `content.rendered`. Rendered output has the
  block comments stripped, or the shortcodes already expanded, and is not enough
  to learn the site's syntax.

### 3. Take the inventory (read-only)

Record, in the project, before building:

- The **builder and version**, and whether the Pro tier is active. On a block
  theme, the WordPress version, the theme and child theme versions, and every
  block-providing plugin version.
- The **structure generation** in use (for Elementor, section-and-column versus
  container; for Breakdance, how Sections, Divs and Columns are actually used on
  this site; for a block theme, which core layout blocks carry the structure, and
  which blocks are theme, plugin or ACF rather than core).
- The **reusable units**: saved Templates, Global Widgets, Global Blocks, or on a
  block theme the synced patterns and template parts.
- The **token layer**: the Elementor Kit's global colours and fonts, the
  Breakdance Global Settings, or on a block theme the `theme.json` preset slugs
  and values. Read them; do not change them.
- **On a block theme, the attribute schema of every ACF block the new page
  needs**, read from an existing instance. ACF field data is JSON inside the
  block comment and is rendered by a PHP template, so it cannot be inferred from
  the rendered HTML. This step is not optional and is the most common thing
  missed.
- **On WPBakery, the element registry exported from the installed copy**, split
  into WPBakery's own, theme and add-on elements, plus the raw shortcodes of the
  reference pages. **Never write WPBakery from a model's memory.** It blends a
  decade of versions and knows nothing about the theme's elements; this has
  already produced wrong-version output on a real job. Also note any retired
  elements on the site, which must not be copied into new pages, and whether the
  theme and add-ons are still maintained.
- **One or two representative pages** of the type being added, read structurally,
  as the pattern to follow.

A block theme's token layer can be read from the rendered CSS of any public page,
as `--wp--preset--color--*`, `--wp--preset--font-size--*` and
`--wp--preset--spacing--*` custom properties, without login access. That makes a
first-pass inventory cheap enough to do before the clone exists. The block
attribute schemas still need authenticated access.

### 4. Build on the clone by patterning an existing page

- **Duplicate the closest existing page and adapt it.** Do not compose from bare
  elements. This is the "constrained patch on a known-good structure" method and
  it is far safer than a build from scratch.
- Reuse the site's existing classes, components and spacing. Reference the site's
  existing tokens rather than introducing values.
- **Do not change global settings.** Restyling a global colour changes every page
  on the site. If the page genuinely needs a new shared component or token, stop
  and ask for a human decision.
- Keep the client's editing experience consistent: the new page should be editable
  the same way as its siblings.

### 5. Transfer only the finished page

- **Elementor:** save the page as a Template, export it as JSON, import that JSON
  on the target, apply it, then regenerate CSS. First-party and no raw write. This
  is the clean path.
- **Block theme:** block markup is portable plain text, so read `content.raw`
  from the source and write it to the target. No export format, no import
  routine, and none of the version-skew import failures that break Elementor
  template JSON. This is the cleanest transfer of the three. The two things that
  do not travel are **media**, referenced by attachment ID and URL, which must be
  confirmed to resolve on the target, and **any theme, plugin or ACF block the
  page depends on**, which must be active on the target at a compatible version
  or the block will fail validation.
- **WPBakery:** shortcodes are portable plain text, so read the raw content from
  the source and write it to the target. Three things do not travel: **media**
  (remap every attachment ID to the target's), **the Design Options CSS** (rebuild
  it on the target, see `wpbakery-limits`), and **theme and add-on elements**,
  which need the same theme, theme-functions plugin and add-ons active on the
  target.
- **Breakdance 2.x:** there is no equally clean single-page export. Move it via
  Breakdance's own template or Global Block export where that fits, or by copying
  the one new page's `_breakdance_data` postmeta across. Because the page is
  **new**, there is no existing layout to destroy, which makes it materially lower
  risk than editing an existing page, but it is still snapshot-first and
  human-reviewed.
- **Snapshot the target before the transfer**, every time.
- After the transfer: clear the builder cache and any page cache, and regenerate
  CSS on Elementor. A postmeta write does not fire `save_post`, so automatic
  purges may not run.

### 6. Verify, then a human promotes

- Open the transferred page **in the builder** on the target and confirm every
  element is natively editable, with no unknown-element errors.
- **On a block theme this check is mandatory, not a formality.** WordPress
  validates saved block markup against what each block would generate now, and a
  mismatch produces "This block contains unexpected or invalid content" with an
  offer to convert the block to plain HTML. A converted block **still renders
  correctly**, so a visual check will pass while the client has quietly lost the
  ability to edit that block. Open the editor and confirm there are no validation
  warnings anywhere on the page.
- **On WPBakery nothing validates a shortcode on save**, so check three things:
  the rendered page shows no visible `[vc_` text and its spacing matches its
  siblings; the page opens in the WPBakery backend editor as elements, not as one
  block of raw text; and the page's `vc_custom_` Design Options rules are present
  in the rendered head.
- Check it renders at each breakpoint and matches its sibling pages.
- **Promotion to the live site is a human, backed-up action.** No agent writes to
  production.

## Rules

- Staging or local only. Never an agent write to a live client site.
- Snapshot before every write that can affect a database or a live file.
- Compose from the site's existing vocabulary. Stop and ask rather than inventing.
- Do not change global settings or tokens while adding a page.
- One page at a time, verified before the next.
- British and Australian English. No em dashes, no en dashes, no emojis.

## TODO (confirm per site)

- The builder and version, and pin the clone to match.
- The layout-write capability binding for this project, and one verified
  read-only call before any write.
- Whether the client's licence covers the Pro features any existing page relies
  on (Elementor Pro widgets, Breakdance Pro settings export, or on a block theme
  a current commercial theme licence).
- On a block theme, which caching plugin is active and how it purges after a REST
  API write. A REST write does not always trigger an automatic purge.
- On WPBakery, whether an agent save rebuilds the Design Options CSS on this
  version, proved with one test page before the first real page.
