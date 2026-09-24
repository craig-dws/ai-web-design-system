# Update ZilvaEdge's /new-site scaffolder to the builder, connection and design source choice

- **Who:** the operator.
- **Tool:** Claude Code, opened in the ZilvaEdge repo
  (`C:\Apps\Agents\Bigger Boss\bigger-boss`), in a **fresh chat**.
- **When:** only **after** the starter kit's branch `feat/builder-connection-choice` has been
  merged to the kit's `main`. That merge waits on the first real write test on the Family
  Focus Legal staging site. Before it, the kit's `main` has none of the files this change
  reads, and the prompt stops at Phase 0 by design.
- **How often:** once.

## What this is for

The starter kit now sets up each client with three choices: which **builder** the site uses,
how Claude **connects** to it, and where the **design** comes from. `/new-site` copies the kit
into a client folder, but it knows nothing about those choices, so every client arrives with
them blank and the first build chat has to ask. It also still says the existing-site skill is
for Elementor and Breakdance only, and it copies whatever the kit folder happens to have
checked out, which can be a half-finished work branch.

The spec below was written by the kit port chat on 24 September 2026, with two additions.

Paste the block below into a fresh Claude Code chat opened in the ZilvaEdge repo.

---

```
[ROLE: Updating the /new-site scaffolder skill, carefully]

OBJECTIVE: Update .claude/skills/new-site/SKILL.md so every scaffolded website build folder
arrives with three choices filled in, builder, connection and design source, to match the
starter kit's new setup. Verify before changing anything, and test after.

THIS REPO HAS UNCOMMITTED WORK THAT IS NOT PART OF THIS JOB, including .claude/settings.json,
the clickup-briefing skill and several client files. Do not stage, stash, revert or commit any
of it. When you commit, add only the files you changed, by name.

THE ZILVAEDGE RULE ON SCRIPTS: no new script without my approval. If a change needs code,
extend an existing script with a flag first, and ask me before creating any new file.

WHAT CHANGED IN THE STARTER KIT (C:\DWS\Websites\website-starter-kit, READ-ONLY):
The kit's .claude/CLAUDE.md is now a shared core that ends with three import lines, and only
the three files they name are loaded into a build chat:
  @builders/[BUILDER].md              breakdance | elementor | block-theme
  @connections/[CONNECTION].md        breakdance-native-mcp | bridge | wordpress-rest
  @design-source/[DESIGN_SOURCE].md   figma | existing-site
Each file in .claude/connections/ has a "Supports:" line naming the builders it works with.
There is a new build prompt, prompts/rebuild-existing-pages.md, for existing pages that keep
their URLs and get new copy, and a new prompts/connect-rest.md for a block theme site.
This came from a real client, Family Focus Legal: scaffolded as a page_addition on a WordPress
block theme site, it inherited instructions describing a Breakdance build with a Figma design.

=== PHASE 0: READ AND REPORT. Change nothing. ===

0.1 `git status` and `git log --oneline -5` here. Report the uncommitted work you will leave
    alone.

0.2 Confirm the kit's MAIN branch has the new files: run
    `git -C "C:/DWS/Websites/website-starter-kit" ls-tree -r --name-only main` and look for
    .claude/builders/, .claude/connections/, .claude/design-source/ and
    prompts/rebuild-existing-pages.md. IF THEY ARE NOT ON MAIN, STOP and tell me. The kit work
    has not been merged yet and this job must wait.

0.3 Read in full: .claude/skills/new-site/SKILL.md; from the kit's main branch, START-HERE.md
    (including its supported combinations table), .claude/CLAUDE.md, every file in
    .claude/connections/, and prompts/README.md.

0.4 Read scripts/automation/site_repo_sync.py and confirm whether adding `connection` and
    `design_source` fields to system/tracking/active_builds.yaml could break --list-builds,
    --preflight or anything else that reads the register.

0.5 Report your proposed edits against the spec below, item by item, and STOP for my approval.

=== THE SPEC ===

1. STEP 0 ASKS THREE CHOICES alongside the build type.
   - full_site defaults to breakdance / breakdance-native-mcp / figma.
   - landing_page, page_addition and page_rebuild default the design source to existing-site.
     The builder and the connection must be confirmed by me. You may PROPOSE the builder from
     the live page source (wp-block- classes with template parts suggest a block theme,
     elementor- classes Elementor, breakdance or bde- classes Breakdance), but never record a
     guess.
2. A NEW BUILD TYPE, page_rebuild: existing pages keep their URLs and get new copy. Same
   three-item pack as page_addition, with page-structure.md. It is a different risk from adding
   a page, because live pages are overwritten.
3. REFUSE AN UNSUPPORTED PAIRING by reading the Supports line in the chosen kit connection
   file. Never hardcode the table in the skill.
4. STEP 4 FILLS [BUILDER], [CONNECTION] and [DESIGN_SOURCE] in .claude/CLAUDE.md with the file
   names, without .md. If one is not known, leave the brackets; the kit asks in the first chat.
5. NEVER WRITE CREDENTIALS. .claude/settings.local.json is created by the kit's connect prompt.
6. REGISTER connection and design_source beside build_target in active_builds.yaml, edited by
   hand with its comments preserved, under the same "only when chosen, never a guess" rule.
7. THE STEP 6 REPORT names the three choices, the build prompt (guided-build.md,
   existing-site-page.md or rebuild-existing-pages.md) and the connect prompt for the chosen
   connection. Take the prompt names from the kit's START-HERE.md, not from this list.
8. UPDATE THE SKILL'S OWN WORDING: existing-site-page now covers block themes as well as
   Elementor and Breakdance 2.x.
9. COPY THE KIT FROM ITS MAIN BRANCH, not from whatever the kit folder has checked out. The kit
   folder may be sitting on a work branch with half-finished changes. `git archive main`
   extracted into the target gives a clean copy of main with no git history, which also
   satisfies the existing "fresh history, do not clone" rule. Propose the exact mechanism in
   Phase 0 and refuse to scaffold if it cannot guarantee main.
10. THE COPY RULE FOR A BUILD WITH NO DESIGN. Step 3 says "the design is the last reference for
    copy" and has strategy-brief.md say so. With design source existing-site there is no
    design, so the BUILT SITE is the running record: client feedback is given on the staging
    pages, the built page wins where it differs from content/, and a difference is not a
    defect. The guardrail exception stays the same. Write the right version into
    strategy-brief.md for the design source chosen.

=== PHASE 2: EDIT. Only after I approve Phase 0.5. ===

- Work on a branch. Edit the skill, bump its version to 1.3, and add a changelog entry.
- Do not change any script without my approval; see the ZilvaEdge rule above.

=== PHASE 3: TEST, WITHOUT SCAFFOLDING ANY REAL FOLDER ===

Dry-run the updated skill on paper for four cases, and show what it would write into
.claude/CLAUDE.md, strategy-brief.md and the register entry for each:
  a) a full_site on Breakdance with a Figma design
  b) Family Focus Legal as a page_rebuild: block-theme / wordpress-rest / existing-site
  c) a block theme with the bridge connection: it must refuse, quoting the Supports line
  d) a page_addition where I have not named the builder: it must ask, not guess
If you test the copy mechanism from item 9, extract into a scratch folder and delete it after.
Never write to the real register during testing; use a copy if you need one.

Then report every result with its evidence, and anything you could not verify.

=== PHASE 4: ONE REGISTER CORRECTION. Only after I approve Phase 3. ===

Family Focus Legal is already registered (client_slug familyfocuslegal_com_au) as a
page_addition, with its builder written as prose in build_target. Update that one entry by
hand, keeping its comments and notes: build_type page_rebuild, build_target block-theme,
connection wordpress-rest, design_source existing-site. Do not re-scaffold the folder; it
already exists and is being worked in.

=== CONSTRAINTS ===
- Read-only on the starter kit and on every client folder, including Family Focus Legal.
- Do not commit anyone else's uncommitted work. Do not push without asking.
- Plain English for a project manager who never runs commands. Explain each technical term
  the first time it appears.
- British and Australian English. No em dashes, no en dashes, no emojis.
```
