---
name: wpbakery-limits
description: The WPBakery Page Builder's constraints as an instruction, so a page stays within what WPBakery can build editably. Use when adding or editing pages on a WordPress site built with WPBakery (formerly Visual Composer), usually on an inherited theme that bundles it. Covers how shortcode layout is stored, reading the element vocabulary from the installed version rather than from memory, Design Options CSS, theme and add-on elements, the REST API write path, and the ranked safe ways to write. Confirm version-specific details on the real site; do not invent WPBakery internals.
---

# WPBakery limits

The fourth sibling to `breakdance-limits`, `elementor-limits` and
`gutenberg-limits`. It keeps a page buildable and keeps an agent inside the safe
envelope.

**WPBakery is not one of the agency's build targets for new sites.** The targets
remain WordPress plus Breakdance, and Astro plus Payload. This skill exists for a
different job: **adding or editing pages on an existing client site that is
already built in WPBakery.** Do not propose WPBakery for a new build.

## Recognising one

Check the rendered source of any page. A WPBakery site shows:

- A meta tag: `generator" content="Powered by WPBakery Page Builder`.
- Layout classes `vc_row`, `wpb_row`, `vc_column`, `wpb_column`, `wpb_wrapper`,
  `wpb_text_column`, `wpb_content_element`.
- Assets loaded from `wp-content/plugins/js_composer/`. `js_composer` is the
  plugin's folder name and its internal name, a leftover of the Visual Composer
  era.
- Classes in the form `vc_custom_1478646169179` on elements. These are Design
  Options (below), and how widely they appear tells you how much per-element
  styling the site relies on.

If those are present, this skill applies and the other three do not.

## The lesson that matters most: never write WPBakery from memory

**This is the failure that has already happened on a real job.** A developer asked
an AI to write WPBakery layout without the site's own vocabulary in front of it,
and the output did not match the installed version.

The cause is structural, not bad luck. WPBakery has existed since about 2011 under
two names. A model's memory of it blends a decade of versions, invents parameters,
and uses elements the site has never had. It also knows nothing about the elements
the site's theme and add-ons register, which on an inherited site are often the
ones that matter.

**So the element vocabulary is read from the site, every time, and the model's
memory is not a source.** Two reads, both on the clone:

1. **Existing pages as stored: the primary vocabulary.** Read the raw
   `post_content` of every page, not only the reference page. Together they show
   every element the site actually uses, in this version's exact syntax, including
   how this site encodes the awkward parameters. Under the inventory rule, a page
   is composed only from these.
2. **The element registry, for anything beyond that.** WPBakery keeps a map of
   every element it knows (registered with `vc_map` or `vc_lean_map`) and every
   parameter each one accepts, including the theme's and every add-on's elements.
   It is needed only when a page needs an element no existing page uses, which is
   a stop-and-ask anyway. Export it from the installed version, for example
   through WP-CLI with `wp eval` against WPBakery's `WPBMap` class. **Confirm the
   class and method names in the installed plugin source before relying on them**,
   and note that lean-mapped elements may only load on demand. Alternatives are
   searching the installed plugin, theme, theme-functions plugin and add-ons for
   their `vc_map` and `vc_lean_map` calls, or reading the map the backend editor
   loads for a logged-in browser *(confirm)*.

An element or parameter that appears in neither read does not exist on this site.
Do not use it.

## How WPBakery stores content

| What | Where it lives | Format |
|------|----------------|--------|
| Page layout | The `post_content` column of the post | Shortcodes |
| Design Options CSS for the page's elements | `_wpb_shortcodes_custom_css` postmeta | CSS, generated from the shortcodes |
| Page-level custom CSS | `_wpb_post_custom_css` postmeta | CSS |
| Whether the page opens in the WPBakery editor | `_wpb_vc_js_status` postmeta | `true` or `false` |
| Global settings (colours, fonts, element defaults) | WPBakery's settings in `wp_options`, plus the theme's own options panel | Options |

Confirm the postmeta names on the installed version before writing to them.

**Shortcodes are plain text in the page content.** A simple row looks like this:

```
[vc_row][vc_column width="1/2"][vc_column_text]<p>Text</p>[/vc_column_text][/vc_column][vc_column width="1/2"][vc_single_image image="123" img_size="large"][/vc_column][/vc_row]
```

This is readable, diffable text in the ordinary content field, with no opaque
serialised tree to reverse-engineer. That makes WPBakery far more tractable for
an agent than Breakdance or Elementor. The price is that nothing validates it
(below).

**Never hand-write PHP template files to produce layout.** The builder will not
see them, and it is a security risk.

## Syntax traps that a model gets wrong

Check each against an existing instance on the site rather than trusting this list
alone:

- **Nesting needs the inner variants.** A row inside a column must be
  `[vc_row_inner][vc_column_inner]`, not a second `[vc_row][vc_column]`. Nesting
  the outer pair breaks the layout.
- **Column widths are fractions** (`width="1/2"`, `width="1/3"`), and a row's
  columns should add up to one.
- **Images are attachment IDs**, not URLs (`image="123"`). An ID is only valid on
  the site it came from.
- **Some parameters are encoded.** Links (`vc_link` parameters) are a
  URL-encoded, pipe-separated string such as `url:https%3A%2F%2F...|title:...|`.
  Raw HTML blocks hold base64 content. Grouped parameters are URL-encoded JSON.
  WPBakery also escapes quotes and square brackets inside attribute values with
  its own backtick convention. **Copy the encoding from an existing instance of
  the same element**; never hand-roll it.
- **Accordions and tabs need unique `tab_id` values** on every section.
- **Retired elements still render.** Older sites often contain elements WPBakery
  has since deprecated, such as the old `[vc_accordion]`, which renders with
  `wpb_accordion` classes, replaced by `[vc_tta_accordion]`. They display fine, but
  **do not copy a retired element into a new page**: use its current replacement,
  and confirm the replacement is available in the registry.

## Design Options, the failure mode to prove on every site

Most WPBakery sites style elements through **Design Options**: margins, padding,
borders and backgrounds set per element in the editor. Each one is stored as a
`css` attribute on the shortcode, for example:

```
[vc_column_text css=".vc_custom_1478646169179{margin-bottom: 0px !important;}"]
```

The page does **not** load that CSS from the shortcode. WPBakery collects it into
the `_wpb_shortcodes_custom_css` postmeta and prints it in the page head. When a
person clicks Update in the WPBakery editor, the postmeta is rebuilt.

**Whether a save through the REST API or WP-CLI rebuilds it is not confirmed.** If
it does not, a page written by an agent renders with the right structure and the
wrong spacing. This is easy to miss on a quick look, and it fails differently from
Elementor, where a whole stylesheet goes missing.

So, on every site, before the first real page:

1. Write a test page that uses Design Options, through the same path the job will
   use.
2. Check that the page's `vc_custom_` rules appear in the rendered head.
3. If they do not, choose a fix: trigger WPBakery's own rebuild through WP-CLI
   (confirm the method in the installed source), or have a person open the page in
   the WPBakery editor and click Update once.

Never hand-write `_wpb_shortcodes_custom_css` as a substitute for the rebuild.

**Cloned pages share Design Options class names.** On sites built by duplicating
a template page, many pages carry identical `vc_custom_` classes. That is normal
and harmless, because each page holds its own copy of the CSS. Do not "tidy"
them.

## Theme and add-on elements

An inherited WPBakery site usually has three tiers of element, and the inventory
must say which tier each element on the page belongs to:

1. **WPBakery's own elements** (`vc_` and `wpb_` classes). Documented and stable
   in syntax, though parameters change between major versions.
2. **Theme elements**, often registered by a companion "functions" plugin that
   ships with the theme. Only valid while that theme and plugin are active.
3. **Add-on bundles** that extend WPBakery with extra elements, usually from a
   third party.

Tiers 2 and 3 are where an abandoned theme or add-on bites. **Check whether the
theme and each add-on are still maintained and still sold** before relying on
them for new work. An element from an abandoned product works today, but nobody
will fix it if a WordPress update breaks it.

## Version, bundling and updates

- **WPBakery is often bundled with a commercial theme.** A bundled copy usually
  runs in "theme mode", with its own licence registration and automatic updates
  switched off, and gets its updates only through new theme releases. If the theme
  is abandoned, so is the route for updating WPBakery. A direct WPBakery licence is
  the only other route.
- **The operator may decide not to update WPBakery.** That is a legitimate call on
  an inherited site, and this skill works on any version. The method does not
  depend on the version, because the vocabulary is read from whatever is
  installed.
- **Known security issues in the installed version are reported, not fixed
  silently.** Record any that apply, and what limits their exposure (for example,
  whether public account sign-up is closed), and let a person decide.
- **WordPress core updates are separate.** When WordPress is updated on staging
  ahead of the work, run the write test after the update so it proves both at
  once.
- WPBakery 9.0 (July 2026) rebuilt the attribute system. Its vendor says existing
  shortcodes keep working, but **an older theme's or add-on's elements were never
  tested against 9.0 by their authors.** Any major WPBakery update is tested on a
  clone first.

## Design tokens on WPBakery

WPBakery has no real token layer. Colours and fonts come from a mix of:

- the theme's options panel and stylesheet, usually the closest thing to tokens;
- WPBakery's own settings (colour defaults, Google Fonts);
- per-element values typed into Design Options, which are raw values by nature.

So on a WPBakery site:

- **Match the site's existing values rather than introducing new ones.** Copy the
  Design Options of the equivalent element on the reference page.
- **Prefer the theme's classes** (an element's "Extra class name" field) over new
  per-element values where the theme provides them.
- **Do not change the theme's global options or WPBakery's global settings while
  adding a page.** Either one restyles the whole site.
- Where the agency introduces a new class of its own, the scope prefix convention
  in docs/28 applies. Where the site already has its own classes, **match the
  site**.

Prohibition 7 (no hardcoded values where a token exists) still applies. On most
WPBakery sites, few tokens exist, so the working rule is: no value that does not
already appear on a sibling page.

## The write path

WPBakery has no documented layout-write API for an outside agent. Version 8.3
(March 2025) lists an "API for AI integration" in its release notes; what it
exposes is unconfirmed, so do not assume it is a write path. It is not needed:
because the layout is ordinary `post_content`, **WordPress core is the write
path**:

- **The core REST API** (`/wp/v2/pages`, `/wp/v2/posts`), authenticated with an
  Application Password. Read with `?context=edit` to get `content.raw`, the
  shortcodes. The public `content.rendered` response is HTML with the shortcodes
  already expanded, and is useless for learning the syntax.
- **WP-CLI** (`wp post get`, `wp post update`) where there is shell access to the
  clone or staging server. It is also the best way to export the element registry.

Both fire `save_post`, unlike a direct `wp post meta update`. Use an
administrator account: a user without the `unfiltered_html` capability can have
markup stripped from the content on save.

**No third-party write plugin is needed.** Do not install Novamira, Respira or any
other full-privilege plugin on a WPBakery site. They add a PHP execution surface
for no capability core does not already provide (docs/24 Sections I and J).

Security plugins on inherited sites often lock the REST API to logged-in users, and
some also restrict Application Passwords. **Check this on the clone before
planning around the REST path**, and fall back to WP-CLI if needed.

## Verification: nothing validates a shortcode on save

WordPress accepts any shortcode text through the REST API or WP-CLI. A malformed
shortcode is not rejected. It renders as broken layout or as visible bracket text
on the page. So every written page is checked three ways:

1. **Rendered page:** no visible `[vc_` text, the spacing matches its siblings, and
   it looks right at each breakpoint.
2. **The WPBakery backend editor:** the page opens as WPBakery elements, not as one
   block of raw shortcode text, and every element opens its settings window
   without error.
3. **The page head:** the page's `vc_custom_` Design Options rules are present.

## Transfer between environments

Shortcodes are portable plain text, so a page moves by reading `content.raw` from
the source and writing it to the target. Three things do not travel and must be
checked every time:

- **Media.** Attachment IDs differ between sites. Remap every `image=` and gallery
  ID to the target's IDs, and re-upload where an image is missing.
- **Design Options CSS.** Rebuild it on the target (above).
- **Theme and add-on elements.** The same theme, theme-functions plugin and add-ons
  must be active on the target, at compatible versions.

## The ways to target WPBakery, ranked safest first

1. **The WPBakery editor's own interface**, driven by a human. Builds the Design
   Options CSS itself. The baseline.
2. **Read the registry and `content.raw`** to learn the site's vocabulary.
   Read-only is always safe, and it is the step that prevents the
   wrong-version failure.
3. **Duplicate an existing page, then change its text** through the REST API or
   WP-CLI. The duplicate keeps a known-good structure and its own Design Options
   CSS, so only content changes. **This is the default agent path**, for edits and
   for new pages alike. A duplication plugin, if the site has one, makes the copy.
4. **Restructure a duplicated page** (add, remove or reorder rows and elements)
   using only elements and syntax from the registry and existing pages. Then
   rebuild the Design Options CSS and verify in the editor.
5. **A new page written from scratch.** Same rules as tier 4, with nothing
   known-good to start from. Higher risk. Snapshot first, human-reviewed.
6. **Direct database writes** to `post_content` or to WPBakery's postmeta (last
   resort). Bypasses `save_post` and every cache purge. There is almost never a
   reason, because the core paths exist.

## Command and write safety

- **Snapshot before every write** that can affect the database. Our backup is the
  safety net.
- **Purge every cache layer after a write.** On LiteSpeed:
  `wp litespeed-purge post_id <id>`. If a CDN such as Cloudflare caches HTML, purge
  that too. Long cache lifetimes are common on these sites, and visitors can see
  the old page for days.
- **Never write to production.** Build on a local clone or staging; a human
  promotes.
- **Never change WPBakery's global settings or the theme's options** while adding
  or editing a page.
- Confirm the WordPress, WPBakery, theme, child theme, theme-functions plugin and
  add-on versions, and pin the clone to match.

## TODO (confirm on the real site, do not assume)

- The WPBakery version, and whether it runs in theme mode (bundled) or with its
  own licence.
- The element registry, exported from the installed copy, split into WPBakery,
  theme and add-on tiers.
- Whether a REST API or WP-CLI save rebuilds `_wpb_shortcodes_custom_css` on this
  version, and if not, which fix the job uses.
- Whether a page written without `_wpb_vc_js_status` set opens in the WPBakery
  editor or in the classic editor.
- Whether a security plugin blocks the REST API or Application Passwords, and
  whether WP-CLI is available instead.
- Which retired elements exist on the site, and their current replacements.
- Whether the theme and each add-on are still maintained and sold.
- Which cache layers are active, and how each purges.
