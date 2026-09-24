# Port the block theme capability into the starter kit

- **Who:** the developer or Dev Lead.
- **Tool:** Claude Code, opened in the **starter kit** folder
  (`C:\DWS\Websites\website-starter-kit`), in a **fresh chat**.
- **How often:** once.

## What this is for

The starter kit handles WordPress plus Breakdance, and since the existing-site port
it can also add a page to an Elementor or Breakdance 2.x site. It has **nothing for
a WordPress block theme** (Gutenberg, full site editing), and a real client arrived
on one: Family Focus Legal.

That client's project was scaffolded from the kit, so it inherited a
`.claude/CLAUDE.md` that says the build target is Breakdance and the design source
is Figma. Both are false for that site, and that file loads into every chat opened
in the project. **A missing skill is the small half of the problem. The kit's client
instructions assume one builder and one design source, and they need to stop
assuming.**

The capability was drafted in the system repo on 16 September 2026. The drafts are
**unverified against the kit**, so the prompt treats them as input, not truth.

Paste the block below into a fresh Claude Code chat opened in the starter kit.

---

```
[ROLE: Developer porting a drafted capability into the starter kit, carefully]

OBJECTIVE: Make THIS starter kit work properly for a client whose site is a WordPress block
theme, so future block theme clients are scaffolded correctly instead of patched by hand.
Keep the Breakdance path exactly as good as it is now. Verify before you change anything,
and test after.

THREE REPOS, DO NOT CONFUSE THEM:
- THIS repo, the starter kit (you are in it): what actually runs builds. Its conventions WIN.
- The system repo at C:\Apps\Websites\ai-web-design-system: the specification and the
  drafts you are porting. Read from it. Do NOT write to it.
- ZilvaEdge, whose `/new-site` command copies this kit into a client folder and fills the
  placeholders. Do NOT write to it. See trap 8.

THE DRAFTS TO PORT (read-only, from the system repo, main branch):
- .claude/skills/gutenberg-limits/SKILL.md          (new)
- .claude/skills/existing-site-page/SKILL.md        (extended to three builders)
- prompts/developer/existing-site-page.md           (extended to three builders)
- docs/24_open_questions_answered.md, Section I     (the decision and its reasoning)

TREAT THESE AS UNVERIFIED. Where a draft and this kit disagree, THIS KIT WINS, and say so
in your report rather than silently following the draft.

=== PHASE 0: BEFORE CHECKS. Change nothing. ===

0.1 Record the baseline and show it to me:
    - `git status` and `git log --oneline -5`. THERE MAY BE UNCOMMITTED WORK HERE. Do not
      stash, revert or clobber it. Report it and ask me before you touch git.
    - The full list of `.claude/skills/`, `.claude/reference/`, `.claude/hooks/`,
      `.claude/tools/` and `prompts/`.

0.2 Learn this kit's ACTUAL conventions by reading whole files, not by grepping. At minimum:
    - README.md, including the "Files shared with the AI Web Design System" table
    - START-HERE.md and prompts/README.md
    - .claude/CLAUDE.md, all of it
    - CONNECT.md, prompts/connect-mcps.md and prompts/connect-bridge.md
    - .claude/settings.json and every hook in .claude/hooks
    - .claude/reference/build-standards.md and limitations.md
    - .claude/skills/breakdance-limits, elementor-limits and existing-site-page
    - prompts/existing-site-page.md, new-page.md and guided-build.md
    - .claude/tools/optimize-and-upload.py

0.3 Report back, BEFORE building, and STOP:
    - Every place in this kit that assumes Breakdance, and every place that assumes a Figma
      design exists. File and line, grouped by file.
    - For each, whether it is (a) correct only for Breakdance and needs a builder-specific
      alternative, (b) wrong for any non-Breakdance site, or (c) fine as it is.
    - Your PROPOSED MECHANISM for making the client instructions builder-aware (see trap 1),
      with at least two options, the one you recommend, and why.
    - Which of the drafts' assumptions are wrong for this kit, item by item.
    Wait for my approval before Phase 2.

=== PHASE 1: KNOWN TRAPS. Verify each yourself; do not take my word for it. ===

1. THE CLIENT INSTRUCTIONS ARE HARDWIRED. .claude/CLAUDE.md says "Build target: WordPress +
   Breakdance", has a Breakdance conventions section, and says Figma variables are the token
   source. A client on any other builder inherits instructions that are wrong and that load
   into every chat. This has already happened on a real client. The fix is a mechanism, not
   an edit: the builder and the design source have to be chosen when the project is set up,
   and only the matching rules should arrive. Cover all three builders (Breakdance, Elementor,
   block theme), even though block theme is the one being fully worked now.

2. "THERE IS NO DESIGN, THE EXISTING SITE IS THE DESIGN" IS A REAL STARTING CONDITION.
   The kit assumes a Figma file throughout: the image pipeline pulls from Figma, tokens come
   from Figma variables, pages are verified by screenshot diff against Figma. On an existing
   site with no design, the token source is the site itself (on a block theme, theme.json,
   readable from the --wp--preset--* CSS custom properties of any page), images are reused
   from the site or go to a placeholder, and the reference for verification is the site's
   own sibling pages. Make that condition first class, not a footnote.

3. REBUILDING AN EXISTING PAGE IS NOT THE SAME JOB AS ADDING ONE. The existing-site-page
   draft says the risk is low "because the page is new, there is no existing layout to
   destroy". The real client job is the opposite: thirteen existing pages keep their URLs and
   get new body copy. That overwrites live layout, so it needs: snapshot the existing markup
   first, never change a slug, preserve conversion buttons and their query strings exactly,
   and read the page's current links before replacing them. Decide with me whether this is a
   mode of existing-site-page or its own prompt.

4. HOOKS ASSUME BREAKDANCE AND LITESPEED. breakdance-cache-clear.sh and litespeed-purge.sh.
   The caching plugin varies per site (the real client runs WP Rocket). Check how each hook
   decides whether to fire. A hook that fires wrongly or fails noisily on a block theme is a
   defect. Do not add a hook for every caching plugin; find the smallest correct design.

5. THE WRITE PATH ON A BLOCK THEME NEEDS NO BRIDGE. WordPress core's REST API with an
   Application Password reaches page content, templates, template parts, navigation, synced
   patterns and global styles. No Novamira, no Agent Connector, no third-party write plugin.
   The kit's connection prompts assume a bridge. Note that .claude/tools/optimize-and-upload.py
   already talks to /wp/v2/media with an Application Password: that is the pattern to reuse,
   not something to rebuild. Read raw block markup with ?context=edit (content.raw); the
   public response is content.rendered with the block comments stripped.

6. BLOCK VALIDATION IS THE FAILURE MODE THAT MATTERS. A block whose saved markup does not
   match what the block expects gets offered for conversion to plain HTML. The converted block
   STILL RENDERS CORRECTLY, so a visual check passes while the client has lost the ability to
   edit it. Verification on a block theme must include opening the page in the block editor
   and confirming there are no validation warnings. Wherever this kit defines "verified",
   make sure that is in it for block themes.

7. DO NOT CONCLUDE FROM A KEYWORD GREP. This kit writes steps in prose. Read whole files.

8. THE SCAFFOLDER IS IN ANOTHER REPO AND IS NOT YOURS TO EDIT. ZilvaEdge's `/new-site` copies
   this kit and fills placeholders. If your mechanism from trap 1 needs the scaffolder to ask
   which builder and which design source, or to choose a variant, DO NOT change ZilvaEdge.
   Write down exactly what it would need to do, as a short spec, and I will take it to a
   separate job. The kit must also still work when copied BY HAND, per README.md.

9. THE SHARED FILES TABLE. README.md lists files that are copies of the system repo's with a
   named intended difference. If gutenberg-limits or the updated existing-site-page belongs
   in that table, add it, with its difference stated or "None, byte-identical".

10. DO NOT CLUTTER THE BREAKDANCE PATH. README.md says the kit is "lean and
    Breakdance-focused". Adding a builder must not make a Breakdance client read block theme
    rules, or the reverse.

=== PHASE 2: BUILD. Only after I approve Phase 0.3. ===

2.1 Work on a branch. Do not commit my uncommitted work into it.

2.2 Port the capability, ADAPTED to this kit's conventions, not copied:
    - gutenberg-limits, matching the shape of breakdance-limits here.
    - existing-site-page and its prompt, extended to block themes, and to the rebuild job
      from trap 3 as agreed in Phase 0.
    - The builder-aware client instructions from trap 1, using the mechanism I approved.
    - The no-design starting condition from trap 2.
    - The hook changes from trap 4.
    - The connection guidance for a block theme from trap 5.

2.3 The rule that must survive every edit: THE INVENTORY STEP IS A HARD STOP. The agent
    reads the site's own pages, blocks, patterns, template parts and presets, shows them, and
    composes ONLY from them. If the copy needs something the site has no pattern for (a table,
    numbered steps, a run of questions and answers), it STOPS and asks.

2.4 Update prompts/README.md and START-HERE.md so a person can tell, in one line each, which
    prompt to use for: a new build from a design, adding a page to an existing site, and
    rebuilding existing pages on an existing site.

=== PHASE 3: AFTER CHECKS AND TESTS. Run every one and show the output. ===

3.1 STRUCTURAL TESTS:
    - Skill frontmatter holds ONLY this kit's permitted fields.
    - Every skill `name:` matches its folder name.
    - Every file reference resolves to a file that exists.
    - No em dashes, no en dashes, no double hyphens in prose, no emojis.
    - British and Australian English.
    - The kit's own CI checks in .github pass, if they can be run locally.

3.2 CONSISTENCY TESTS:
    - Nothing new contradicts limitations.md, build-standards.md or breakdance-limits. Quote
      any tension rather than smoothing it over.
    - A Breakdance client set up from the kit gets EXACTLY what it got before, apart from
      changes you name. Show it.
    - A block theme client set up from the kit gets no Breakdance or Figma assumptions. Show it.

3.3 DIFF REVIEW:
    - Re-run the Phase 0.1 inventory and show what was added and modified.
    - `git diff` summary. Confirm my pre-existing uncommitted work is untouched.

3.4 DRY-RUN TEST, read-only, no writes to any site or any other repo:
    - Walk through the kit as if setting up Family Focus Legal from scratch (facts below the
      prompt). Show what its client instructions would say, and what the inventory step would
      enumerate on the Divorce page and where it would stop to ask.
    - Reading the PUBLIC pages of the staging site is fine. Nothing that needs a login, and
      no writes.

3.5 THE CARRY-ACROSS LIST. The Family Focus Legal project at C:\DWS\Websites\Family Focus Legal
    was copied from this kit BEFORE this work, with its own git history, so it will not pick
    any of this up by itself. Do not write to it. Instead, produce a list of exactly which kit
    files it needs, and which of its files need client-specific edits after they arrive, so a
    chat in that project can apply them.

3.6 Report honestly:
    - What you built, and where it differs from the drafts and why.
    - Every test, pass or fail, with the evidence.
    - What you could NOT verify, and what would be needed to verify it.
    - The scaffolder spec from trap 8.

=== CONSTRAINTS ===
- Do NOT write to the system repo, to ZilvaEdge, or to the Family Focus Legal project.
- Do NOT touch my uncommitted work. Ask first on anything git.
- Do NOT commit until I have seen the Phase 3 report. Do not push without asking.
- Never connect to or write to any live client site.
- Do not invent WordPress or theme internals. If unsure how a block theme stores or moves
  something, say so and mark it to confirm.
- Write for a project manager who never runs commands: plain language, explain each technical
  term the first time it appears.
- British and Australian English. No em dashes, no en dashes, no emojis.
```

---

## The real test case, for Phase 3.4

**Family Focus Legal**, a family law firm. Scope is the family law section only: the
hub page plus twelve service pages, all of which already exist and keep their URLs.
New copy, no new design.

- Staging: `https://ffl-dev.dwsstaging.net.au`. Live: `https://familyfocuslegal.com.au`,
  never touched.
- WordPress 7.1. Theme `minimly` 1.6.1 with child theme `minimly-child`.
- Block plugins: Minimly ACF Blocks 1.7 (written by Advantage, the incumbent agency, so
  no vendor support), Minimly Animations 1.1.0, Minimly Carousel 1.2.6, Minimly Dynamic
  Logo 1.3.4, Minimly Grid 1.0.0. Also Gutena Kit, Advanced Custom Fields, Rank Math,
  Popup Maker, Safe SVG, Profile Builder.
- Caching is WP Rocket.
- The hub is a page. The twelve service pages are the custom post type `service`.
- Colour presets: `primary` #183F0D, `secondary` and `custom-accent` #d7df23,
  `tertiary` #EAFFDB. Fonts `articulat-cf` and `larken`. Fluid type scale `x-small` to
  `giant`, spacing scale `20` to `80`.
- The project's own `strategy-brief.md`, `page-structure.md` and
  `design-pack/design-reference.md` are accurate. Its `.claude/CLAUDE.md` is not; it is
  the unedited Breakdance and Figma kit.

A Breakdance client should be walked through too, to prove nothing regressed. Any
existing Breakdance client folder will do.
