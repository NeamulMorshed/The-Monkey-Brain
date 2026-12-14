# Changelog — brain plugin

## brain-all 0.15.2 — 2026-12-15 (catalog drift)

- **brain-all loads again** — the official catalog dropped `convex` (bundle unloadable).
  Regenerated to 314/314 from the live catalog; `bundle-drift` had been red since 2026-12-07 (issue #4).

## 0.36.0 — 2026-11-24 (one-command update)

Spec `specs/brain-update.md`. `/brain:update` brings the plugin and every brain on the machine up to date after one yes.
- **`update.js --check`** refreshes the marketplace and prints one plan: plugin version move, brains to refresh, skipped brains with reasons. Changes nothing.
- **Review fixes** — only uncommitted edits to the files the refresh rewrites (`CLAUDE.md`, `reference.md`, `templates/`) skip a brain; hook-written `sessions/` no longer skips every active one. Vanished project folders collapse into one count line and are pruned from the registry on `--apply`. "update the brain's index" no longer routes to `update`.
- **`update.js --apply`** runs `claude plugin update brain@monkey-brain` only when behind, then the new version's `new-brain.js --update` per brain; logs a `schema` entry in each refreshed brain; no partial update on a missing `claude`, offline refresh or failed plugin update; one brain failing never stops the others.
- **Router** — "update the brain", "update all brains", "is the plugin up to date" route to `update`; the bare reply "all brains" no longer misroutes to `home`.

## 0.35.1 — 2026-11-09 (skill-pack hardening)

Fixes the four findings of the automated security review of 0.35.0. Selftest 715.
- **Exclusive-create markers** — `trigger-router.js` `firstOffer` and the no-brain init marker create with `{ flag: 'wx', mode: 0o600 }`; EEXIST means already offered; the `existsSync` pre-check is gone.
- **Line-wise declined parsing** — `declinedPacks` accepts only `- id` / `* id` / bare-id lines and intersects with the manifest's pack ids; prose mentioning a pack no longer declines it.
- **Manifest install validation** — `validInstall(entry, kind)` allowlists steps (`npx skills add …`), fallbacks (`git clone` of github.com only) and notes, and secret-scans all three; `render()` skips a failing entry and prints a warning.
- **AC-4 restored** — selftest asserts `new-brain.js` never mentions `recommended-skills|skills add|npx`, and no hook script (except selftest.js) mentions `npx` or `skills add`.

## 0.35.0 — 2026-11-09 (motion and video skill packs)

Spec `specs/motion-skill-packs.md`. Three external skill sets work under the brain's rules instead of beside them.
- **Skill packs, offered not vendored** — `recommended-skills.json` + `skills.js`: web-motion (Emil Kowalski + GSAP/Framer scroll), video (Remotion, licence note), mobile-motion. `/brain:init` offers them with context cost; `install_hint` (`npx skills add ...`) runs only on a yes to that pack. Detects installed / partial from `.claude/skills/`.
- **Router craft line** — motion / video prompts get one line after the brain's workflow line, naming installed skills or offering the pack; silent on questions.
- **Filing + review** — reference.md §9 files audits, reviews (P0 gates wrap) and choices; `/brain:review` runs `review-animations`; motion specs get visual, performance and reduced-motion test plans.
- **Taste rules** — `skills.js --seed-instincts web-motion` writes up to 6 pending instincts. Terse mode follows a skill's substance, not its scripted greeting.
- Review fixes (5 P1 + P2): video router needs a production cue and skips video call / player / upload / thumbnails; user-invoked skills (`review-animations`, `prototype`, `pick-ui-library`) are not pushed to the model and `/brain:review` asks the curator or dispatches a subagent; `improve-animations` `plans/` is filed into research + specs then removed; gsap installs as its own step with a sparse-clone fallback; the not-installed offer shows once per session per pack and honours `memory/skill-packs-declined.md`; easing / animated GIF / sheets false positives gone; context cost measured (`skills.js` re-measures); gestures + mobile-native moved to web-motion; `--seed-instincts` skips pruned and needs a brain; `--json` fails open. Selftest 698, red first.

## 0.34.0 — 2026-11-09 (red CI is loud)

Spec `specs/ci-signal.md`. `bundle-drift` sat red for five weekly runs because a failed scheduled
run notifies nobody, and doctor only checked that CI exists.
- **Drift files an issue** — `bundle-drift.yml` opens a `bundle-drift` issue with the check output
  and run link on failure (comments on it while it stays open), and closes it when green again.
- **Doctor #21 `ci-status`** — the latest completed run of each workflow on the default branch, via
  `gh run list`; red → warning with `gh run view <id> --log-failed`, so the next session's status
  line shows it. gh missing, logged out or offline → info, never a warning. Doctor now runs 21 checks.
- Review on another model family (2 P1, 6 P2) fixed in the same release: a 404 workflow no longer hides reds, the default branch comes from `gh repo view` when `origin/HEAD` is unset (never every branch), cancelled/skipped runs are looked past, issues track the default branch only, one drift run at a time, a fetch failure gets its own title. Selftest 612, red first.

## brain-all 0.15.1 — 2026-11-23 (catalog drift)

- **brain-all loads again** — the official catalog dropped `airwallex-dev` and `sap-fiori-mcp-server`
  (bundle unloadable) and added `sap-ux-fiori-tools` and `theme-examples`. Regenerated to 315/315
  from the live catalog; `bundle-drift` had been red since 2026-11-16.

## brain-all 0.15.0 — 2026-11-09 (catalog drift)

- **brain-all loads again** — the official catalog dropped `data-agent-kit-starter-pack`, so the
  bundle was unloadable (dependency-unsatisfied); 22 plugins were added. Regenerated to 315/315
  from the live catalog. The weekly `bundle-drift` job had flagged it red since 2026-10-12.

## 0.33.3 — 2026-09-16 (CI green is part of done)

- **/brain:wrap checks CI** — it runs the repo workflow `run:` steps locally and, after a push,
  checks the pushed commit run (`gh run list` / `gh run view --log-failed`); red CI means not
  done. Five pushes (0.33.0 wrap → 0.33.2) went red on a CI-only step while every wrap reported clean.
- **Example brain lints clean again** — the stricter slug-collision lint (0.32.0) failed on two
  source summaries sharing a name with their concepts; they are now `context-window-docs` and
  `permission-modes-docs`, with provenance links retargeted.

## 0.33.2 — 2026-09-16 (design phrasings reach product-design)

- **Router** — the design rule now allows an adjective between the article and the noun and
  recognises "redesign": "design the onboarding user flow", "design the onboarding screen" and
  "redesign the checkout ux" reach `/brain:product-design` instead of falling through silently,
  while "design the database schema" stays development work. Found by an independent end-to-end
  test of the installed plugin (128 probes across hooks, router, gates, wiki, skills, MCP).

## 0.33.1 — 2026-09-16 (LF manuals on Windows)

- **Scaffolded files are always LF** — a marketplace install is a git clone, and on Windows
  (`core.autocrlf`) the template came out CRLF, so a new brain's always-loaded manual was 10,169
  bytes against its 10,000-byte budget. `new-brain.js` now writes LF whatever the checkout, and a
  root `.gitattributes` (`* text=auto eol=lf`) ships LF on every fresh clone. Caught by running the
  installed cache's selftest after the 0.33.0 reinstall.

## 0.33.0 — 2026-09-16 (router misfires, dependency health, drift)

Spec `specs/router-and-drift.md`, from the audit and a router probe that reproduced six
misfires with file:line.

- **Router** — questions are exempt from the literal-`research` rule too; the noun ("research
  purpose", "research paper") no longer fires research; "create a new doctor check for the brain"
  and "add a check to the brain doctor" are development work, not init / doctor; "we decided X,
  now build Y" is a work order, not a dump; pasted subagent reports are silent; audit phrasings
  ("review the entire brain", "audit all plugins and hooks", "is the brain working properly")
  reach `/brain:doctor`; a brainless repo hears the `/brain:init` offer once per session; the dev
  hint names at most 8 open specs, then "+N more".
- **Doctor check #20 `dependency-health`** — an enabled `security-guidance` without a Python ≥
  3.10, or an enabled `github` plugin without `GITHUB_PERSONAL_ACCESS_TOKEN`, is a warning that
  names the fix. Doctor now runs 20 checks.
- **Drift** — the release checklist runs `gen-brain-all.js --check`; the dead v1
  `schema/CLAUDE.md` and `schema/templates/` are gone; `bootstrap/new-brain.{sh,ps1}` and
  `lint-brain.ps1` are thin wrappers over `new-brain.js` / `lint.js`; the READMEs call the home
  registry per machine; `/brain:wrap` lists every commit prefix; `reference.md` §10 names the GDD.
- **Review fixes** (`wiki/syntheses/router-and-drift-review.md`) — "review the brain" routes to
  doctor only as a whole clause (never "review the brain-hardening spec"); "research papers on X" is
  a request again (only "the/for/any … research" is the noun); "set up a fresh brain" reaches init;
  a curator's own "…the report follows:" routes (only a message that starts as a hand-back is
  skipped); "audit skills" stays with career; "we decided X. build Y" is a work order; questions
  opening with an auxiliary ("is there…", "should we…") and questions to ingest, wrap and init stay
  silent; after the one init offer, dev prompts keep their lifecycle line; doctor #20 accepts a
  `MONKEY_BRAIN_PYTHON` path with spaces; `edit-counts.json` evicts by timestamp and remembers
  advised files; markers are pruned without a brain too; `brain-all` regenerated (0.14.1) and a
  weekly `bundle-drift` CI job checks it against the live catalog.
- **Bounded growth** — `edit-counts.json` keeps the 500 most recently revised files; SessionEnd
  prunes the hooks' temp-dir markers older than a week.

## 0.32.0 — 2026-09-16 (engine knowledge: links across records, superpowers filing)

Spec `specs/engine-knowledge.md`. The brain now knows the engine it lives in, and its link
checkers agree with its own linking rules.

- **One link index** — `lib.linkIndex()` is the inventory wiki-check, lint and doctor all
  resolve `[[links]]` against: wiki pages plus the `specs/`, `decisions/` and `projects/`
  records the skills tell the model to link. A link to a spec, an ADR or a workstream is no
  longer "broken", and a wiki page linked only from a record is no longer an orphan. Three
  copies of the inventory code became one.
- **Frontmatter link form** — every template's `sources:` / `related:` shows the quoted-wikilink
  example (`["[[page]]"]`) in a comment line that parses to nothing.
- **superpowers filing** — `reference.md` §9 maps a brainstorming design → `wiki/research/`, a
  written plan → the spec it implements, a debugging root cause → `wiki/`; a write under
  `docs/superpowers/` in a brain project gets one advisory naming where it belongs.
- **Review fixes** (`wiki/syntheses/engine-knowledge-review.md`) — the link index reports slugs that
  name more than one file (a lint issue group, doctor check 1), resolves case-insensitively as
  Obsidian does, never indexes `templates/`, resolves a `specs/x` link only to a spec, and reads
  every file's links once (orphan checks were O(n²)); the superpowers advisory fires only inside
  the brain's own project and never under `node_modules`; dead helpers removed; the README badge
  is pinned to the plugin version by a selftest.
- **The engine compiled into its own brain** — the repo's ROADMAP, README, CHANGELOG and resume
  history ingested as dated snapshots, with 13 subsystem concept pages and 6 entity pages
  (knowledge only; no plugin behaviour).

## 0.31.0 — 2026-09-15 (token diet: model routing, context nudge, lighter manual and listing)

Spec `specs/token-diet.md`, from the audit's token economics: every API call re-reads the
whole context (~270k tokens on average here), and mid-session model switches caused 25 % of
all cache writes (~163k tokens each).

- **One model-routing table** in the instance manual §5 — work class → where it runs → model
  → effort, with Haiku, Sonnet, Opus and Fable, and the rule "change model by forking or
  dispatching, never by switching the main thread mid-session". `agent-track`, `graph.js`,
  the skills README and `/brain:usage` cite it instead of restating their own wording.
- **No skill switches the main thread** — a `model:` pin now always comes with
  `context: fork`, and only `build` forks (Sonnet, with the active instincts injected via
  `instincts.js active`); `research`, `ingest`, `dump`, `learn`, `init`, `ci`, `terse`, `lock`,
  `brief`, `digest`, `usage`, `dashboard` and `home` lost their pins and run on the session model — so research synthesis really is on
  the main model now, and fans out only past two independent slices.
- **Context nudge** (`recall.js`) — past 150k tokens of context (`MONKEY_BRAIN_CONTEXT_NUDGE`,
  `0` off) one line, once per 100k band: the size, that every call re-reads it, "wrap, then
  /clear", and "don't switch models mid-session". Read from the transcript's last
  main-thread `usage`; subagent usage ignored.
- **Lighter always-loaded footprint** — the manual (15.6 KB → 10.0 KB, engine v2.1) keeps the
  rules; plugins, MCP servers, pipelines, team mode, qmd and the command lists move to a new
  on-demand `reference.md` that `/brain:init` creates and `--update` refreshes. Skill
  descriptions ≤ 300 B each (9.9 KB → 6.0 KB), the repeated "Requires a .brain/" line gone.
  Always-loaded bytes 26.5 KB → about 16.5 KB.
- **Four bundled plugins** — `code-modernization` (15 skills + 8 agents in every request's
  listing) moves to the `/brain:init` offer; `security-guidance` stays, marked as needing
  Python 3.10+.
- **Review fixes** (`wiki/syntheses/token-diet-review.md`) — the context nudge resets below the
  threshold (after `/compact`), nudges again when context shrank 40 %+ yet is still large,
  ignores markers older than 12 h, fires on slash commands, skips synthetic entries and falls
  back to 150k on an unparseable setting; `--update` keeps a single-quoted, unquoted or
  commented `project:` name and says it refreshed `reference.md`; the credential rule and the
  security-P0 wrap gate stay in the always-loaded manual; the knobs are documented in
  `reference.md` §8; the README's "ships automatically" table lists four plugins.
- **Cheaper instructions** — ingest cross-links every page the source genuinely informs (no
  "5–10+" quota); lint reasons over the flagged pages and named scope only; wrap reuses a
  verification that already ran this session.

## 0.30.0 — 2026-09-15 (brain correctness: resume, gates, health signal, Stop nudges)

A full audit of the brain (`wiki/research/brain-health-audit.md`, spec
`specs/brain-correctness.md`) found the brain giving itself wrong signals. Fixed:

- **One resume file** — `lib.resumePath()` is the single resolver for `resume.js`,
  `resume-log.js` and `snapshot.js`: `<brain>/resume.md` then `./resume.md`, the first with a
  real narrative wins. A brain seeded beside an older root `resume.md` no longer shadows it.
  `lib.isSeedResume()` keeps `resume.js` silent on a seed — no more "continue from these notes?"
  about an empty template. `/brain:wrap` updates the file the hook reported, 2–4 lines.
- **Gates judge the project-relative path** — `guards.js` called `isTestPath` on the absolute
  path, so a project stored under any `specs/` or `tests/` folder had its plan and TDD gates
  silently off. One containment test, `lib.inProject()`, now serves the tier gates and the
  learned-bans guard (cross-drive paths never trigger a ban). The log's `updated:` exemption
  needs a date on both sides.
- **Trustworthy health signal** — `lib.openP0Lines()` is section-aware (a "fixed / resolved /
  closed / accepted / done" heading closes its items; "0 P0" is a count) and is shared by doctor
  #14, loops and digests, so fixed review findings no longer raise a critical every session.
  `agent-track` no longer logs Claude Code's internal forks as dispatches, and doctor #18
  ignores the legacy phantom lines. Doctor #19 recognises an existing workflow; doctor #7 counts
  only `.brain/` and skips hook-owned files.
- **Model block per dispatch** — every model-less dispatch of a main-model agent type is
  blocked, not only the first per session; forks pass (Claude Code ignores their model).
- **Stop nudges ignore the hooks' own writes** — `wrap[git]` skips `sessions/` and
  `resume.md`; `wrap[log]` skips `index.md`, which SessionEnd rewrites after the log.
- **Review fixes** (independent review, `wiki/syntheses/brain-correctness-review.md`) — a
  heading closes its P0s only with an explicit status marker ("(all fixed)", "— resolved", a
  bare "Done") and never when it negates ("not fixed yet", "to be resolved", "definition of
  done"); an unclosed code fence no longer hides the rest of a page; "no P0" beside a real
  finding no longer drops it. `lib.brainGitDirty()` excludes hook-owned files with brain-relative
  pathspecs, so a wiki page named `resume.md` or under a `sessions/` folder still counts (wrap and
  doctor #7 share it). `lib.resumePath()` looks beside the brain, not the working directory, so
  a subdirectory still finds the root narrative. A log `updated:` bump may carry a time.
  `MONKEY_BRAIN_MODEL_BLOCK=0` turns the per-dispatch model block off — third-party plugins that
  dispatch `general-purpose` without a model would otherwise lose a turn on every dispatch.
- **Smaller fixes** — table-escaped `[[slug\|Alias]]` links count as inbound (wiki-check, lint,
  doctor); `brain-librarian` lists the 8 ingest steps inline and has `WebFetch` instead of a
  Skill call it could not make; § references (tiers §5, conventions §6) and README counts
  (10 hook events, no hard-coded selftest count) match reality.

## 0.29.1 — 2026-09-15 (selftest runs from a marketplace install again)

- `selftest.js` read `schema/brain-template/CLAUDE.md` unconditionally for the new AC-8 drift
  check; marketplace installs ship only `plugin/`, so the installed 0.29.0 cache's selftest
  threw ENOENT. The check now runs only when the schema master exists, like the existing
  template-drift check. No hook or skill behaviour changed.

## 0.29.0 — 2026-09-15 (the lifecycle enters at research by default)

Curator: "by default the brain should start from research for this life cycle; if a user
doesn't want to research they can skip this." Since 0.24.0 the router sent every development
request to `/brain:plan` and research ran only when the prompt said the word (filed as
`wiki/research/research-first-entry.md`, spec `specs/research-first-routing.md`).

- **Research-first routing (`hooks/scripts/trigger-router.js`)** — the catch-all for
  development intent now enters the lifecycle at `brain:research`, then `brain:plan`, then
  `brain:build`; its rule line reads "research → plan → build — no source change without a
  spec". Research the brain already holds is detected from `wiki/research/` frontmatter
  (title, tags, aliases, slug; token overlap with the prompt, dev vocabulary stop-listed, first
  8 KB per file, fails open) and routes to `brain:plan` citing the pages. An open spec that
  covers the request still routes to `brain:build`. A project with no brain is told to init,
  then research → plan → build.
- **Curator skip** — "skip research", "no research", "without research", "just build / plan /
  fix / do it", "quick fix", "trivial" enter at plan and say so; the literal-`research` rule no
  longer fires on a skip, so "skip research and add X" cannot route *to* research. Advisory,
  like every routing hint: nothing blocks.
- **`/brain:plan` step 1 is a rule** — a `feature` or `architecture` spec with no research to
  cite must run `/brain:research` first unless the curator skipped it in the conversation
  (recorded in the spec's Notes); `quick` tier is exempt. **`/brain:research`** exits early when
  a page already answers the question and hands to `/brain:plan`.
- **Docs** — instance manual §4 states the entry rule once (bundled copy and schema master
  identical); README hook #2 row and `skills/README.md` echo it. ADR
  `decisions/research-first-entry-is-advisory.md` records why this is a default, not a gate.
- **Review fixes (same release):** the skip pattern is polarity-aware (`should not skip research` is not a skip; `non-trivial` and `trivial helper` are not labels; `no research paper parser` is not a skip) and shared with the literal-`research` rule so the two cannot drift; related research needs at least two shared topic words (one generic word such as `entry` or `hooks` no longer cites a page), five-letter plurals singularise, best three pages are cited; the no-brain hint honours a skip.
- Selftest 390 → 417.

## 0.28.0 — 2026-09-15 (develop lifecycle fixes — first dogfood of the lifecycle on this repo)

The engine repo now carries its own `.brain/`, and the first thing run through it was the
develop lifecycle itself (`research → plan → build → review → wrap`, filed as
`wiki/research/develop-lifecycle-dogfood.md` and `specs/develop-lifecycle-fixes.md`). Four
things a curator tripped over, fixed:

- **Gate scoping (`hooks/scripts/guards.js`, `lib.js`)** — a spec may declare `scope:`
  (project-relative globs: `**` spans directories, a bare path claims itself and everything
  beneath it). The plan and TDD gates consult only the open specs whose scope claims the
  written path; a path no spec claims is still checked against every open spec, so brains
  without `scope:` fields see no change. Writes outside the project root are never gated.
  `lib.parseFrontmatter` now returns inline `[a, b]` and block `- item` lists as arrays
  (`wiki-check.js` alias extraction updated to match). `templates/spec.md` carries a
  commented `scope: []` line and `/brain:plan` fills it from the `graph.js radius` output.
- **Review hand-off (`skills/review`, `wrap`, `build`)** — `/brain:review` now has two named
  exits: any failed AC → `phase: build`, blockers listed under `## Blockers` in the spec,
  offer `/brain:build <slug>`; all green → `status: done`, offer `/brain:wrap`. `/brain:wrap`
  trusts a `done` spec and re-verifies only `active` ones, reporting (never resolving) a
  disagreement. `/brain:build` states it never sets `plan_approved` and starts from the
  spec's `## Blockers` when one exists.
- **One Stop message (`hooks/scripts/wrap.js`)** — the three Stop-time checks (log lag,
  missing ADR, uncommitted `.brain/`) now all run on every Stop and block once with every
  unmet item listed, each still shown at most once per session. Previously each check exited
  on first hit, so a clean wrap could take three Stop attempts.
- **One lifecycle definition (instance manual §4)** — §4 now states the four stages, their
  hand-offs, and where `/brain:loop`, `/brain:wrap`, `/brain:digest` and `/brain:dump` sit
  around them; §10, `skills/README.md` and the plugin README cite §4 instead of restating a
  different sequence.
- **Review fixes (same release):** the first glob→regex builder ran rewrite passes that clobbered
  each other, so `src/**/*.js` matched nothing and `src/auth/**` only one level deep — an
  unapproved architecture spec could be bypassed by a sibling spec's literal scope. Replaced by a
  single-pass tokenizer (`globToRegExp`) that also escapes `[`/`]` (an unbalanced bracket used to
  throw and fail-open every gate). `lib.extractAliases` is now shared by wiki-check, doctor and
  lint (the latter two still expected string aliases). Parser edge cases: `[0-9]+` and `[WIP] thing`
  stay scalars, comments after inline lists and `#` inside quotes survive, quoted commas don't
  split, a nested map no longer leaks `- item` lines into the previous key, column-0 block lists
  parse, `bans.compile` tolerates an array from an unquoted `ban: [0-9]`, and a project directory
  named `..x` is still inside the project.
- Selftest 354 → 390 (gate scoping + glob semantics ×17, frontmatter lists + edge cases ×12,
  consolidated Stop ×2, lifecycle docs ×8).

## 0.27.0 — 2026-09-15 (automatic uncommitted-changes nudge)

The automatic Stop hook now also reminds you when `.brain/` has uncommitted git changes,
instead of that check only existing inside an on-demand `/brain:doctor` run.

- **`hooks/scripts/wrap.js`** — new `gitCheck()`, a third Stop-time reminder alongside the
  existing "wiki changed but not logged" and "build/review with no ADR" nudges. Runs `git
  status --porcelain -- .` scoped to the brain dir (mirrors `doctor.js` check #7), blocks
  ONCE per session pointing at `/brain:wrap` or a manual commit, and stays silent when
  `.brain/` isn't inside a git repo or git isn't installed. Advisory only — it never runs
  `git commit`/`git push` itself; the brain still never touches git on its own, it just tells
  you sooner. Zero changes to `/brain:doctor` or any other hook.
- Selftest 350 → 354.

## 0.26.0 — 2026-09-15 (gh-based PR review)

Read-only GitHub PR support for `/brain:review`: fetch a live PR's diff and CI check status
via `gh`, review it exactly like any other scope, and file the same synthesis page — the
brain never posts anything back to GitHub.

- **`hooks/scripts/pr.js`** — wraps `gh pr view/checks/diff` (`node pr.js <ref> [--json]
  [--no-diff]`; no ref = current branch's PR). Fails open with a plain-text message when `gh`
  is missing or unauthenticated; the binary name is overridable via `MONKEY_BRAIN_GH_CMD` for
  deterministic selftest coverage. No write calls anywhere — no `gh pr comment` / `gh pr
  review` / `gh pr merge`; posting to GitHub stays a manual curator action.
- **`skills/review/SKILL.md`** — step 1 (Scope) gains a PR-mode branch: a PR number, URL, or
  "review the PR" runs `pr.js` for metadata + CI checks + diff in one call; a green CI summary
  counts as the "green CI" evidence step 2 already asks for. Step 4's review-page bullet notes
  the PR URL + CI summary get filed the same as any other scope.
- Selftest 344 → 350.

## 0.25.0 — 2026-09-15 (MCP capability registry)

Capability-awareness for MCP servers, mirroring the P6 capability-plugin registry: "MCP
servers do the craft; the brain records the knowledge." The brain never installs a server,
runs its setup command, or touches a credential — it only recognizes servers the curator
already connected and knows which `.brain/` folder their output belongs in.

- **`skills/init/recommended-mcp-servers.json`** — a curated registry (same shape as
  `recommended-plugins.json`) with five launch entries: Supabase and Firebase (schema/
  migration/auth decisions → `decisions/` ADRs, live shape → `wiki/entities/`), Figma and
  Framer (design-system decisions → `decisions/`, same precedence as ui-ux-pro-max/
  frontend-design — the MCP server supplies design context, those plugins still decide the
  build), and Vercel (deploy config → `decisions/`, live deployment status → `projects/`).
  Notion is deferred — a content-source-shaped MCP needs a different filing story
  (raw-source ingestion, not ADRs) than the dev-infra-shaped five above.
- **`skills/init/scripts/mcp-servers.js`** — renders the curated list and reads the
  project's `.mcp.json` (`mcpServers` keys, excluding the brain's own `brain-search`) to mark
  which curated servers are already configured; any configured server outside the curated set
  surfaces under a generic "no filing rules yet" fallback instead of going unmentioned. Fails
  open on a missing/malformed `.mcp.json` — never crashes `/brain:init`.
- **`/brain:init` step 6b** — offers the curated set right after the existing capability-plugin
  offer; hands over each entry's `setup_hint` (an env-var placeholder, never a literal secret)
  for the curator to run and confirm themselves.
- Instance manual **§9** — "Capability plugins & MCP servers (the craft layer)" states the
  same recording contract for both.
- Zero changes to `brain-status.js`, `guards.js`, `wiki-check.js`, `trigger-router.js`, or
  `doctor.js` — filing stays advisory, picked up by the brain's own skills exactly like plugin
  output already is; no hook watches MCP tool calls.
- Selftest 331 → 344.

## 0.24.1 — 2026-09-14 (plans are Markdown)

- `/brain:plan` and the instance manual (§4 Develop) now say the spec file *is* the plan:
  Markdown only, no web page or artifact unless the curator asks. Claude Code's own
  publishing guidance nudges the model to publish plans as pages; the gates, `/brain:build`
  and `/brain:review` read the Markdown, so a page is a second copy that drifts.
- Caveman is credited, not recommended: the brain already ships its token trio (terse,
  `/brain:compress`, `/brain:usage`), and running both pays for the rules twice per turn.

## 0.24.0 — 2026-09-14 (plan before build)

The router only sent work through `/brain:plan` when the prompt literally said "spec", and the
plan gate in `guards.js` only fires against a spec that already exists — so "add a login
feature" went straight to code with no spec ever written.

- **`hooks/scripts/trigger-router.js`** — a last-position rule catches generic development
  intent (a dev verb — build/implement/add/fix/refactor/… — within ~60 chars of a dev noun —
  feature/endpoint/page/bug/module/…). It reads the open specs (status not
  done/closed/superseded) and injects: *plan before build — no source change without a spec*;
  with no open specs → invoke `brain:plan` now; with open specs → the list with tier/phase, and
  `brain:build <slug>` if one covers the request, else `brain:plan` first. The curator can waive
  it explicitly in the message. Question-shaped prompts (why/what/how/explain…) stay silent;
  every specific workflow above it ("write a spec", "implement the spec", game, product-design…)
  still wins first. Still advisory — the router never blocks.
- Selftest 319 → 331.

## 0.23.0 — 2026-09-13 (Monkey Brain Home: a per-user dashboard)

`/brain:dashboard` shows one project. Nothing showed all of them — until now.

- **`hooks/scripts/registry.js`** — a lightweight cross-project registry at
  `~/.claude/monkey-brain/projects.json` (or under `CLAUDE_CONFIG_DIR`), keyed by each project's
  resolved path (case-folded on Windows). `/brain:init` (`new-brain.js`, both create and
  `--update` paths) registers a project the moment it scaffolds or refreshes a brain; hook #1
  `brain-status` also touches the registry on every session start, so a brain that predates this
  feature — or was never re-inited — still shows up the next time someone opens it. Listing
  self-prunes any entry whose `.brain/` is gone.
- **`/brain:home`** + `hooks/scripts/home.js` — one self-contained, offline HTML page
  (`~/.claude/monkey-brain/home.html`) aggregating every registered project still on disk: a
  health-status pill from its last doctor run, open-spec and running-loop counts, and real token
  usage + cache-hit ratio (same source as `/brain:usage`) — per project and combined. A "needs
  attention" section rolls up anything critical or awaiting curator review across every project
  at a glance. All project text is HTML-escaped.
- Router: "show all my brains", "dashboard across all my projects", "monkey brain home" — with a
  guard so a plain "show me the dashboard" still means the current project's own
  `/brain:dashboard`.
- Selftest isolated from the real `~/.claude` for the whole run (`CLAUDE_CONFIG_DIR` pointed at a
  throwaway temp dir globally) — without that, every scratch brain the suite scaffolds would have
  registered itself in the real user's registry. Verified end to end against this repo, too:
  scaffold → register → generate → self-prune on delete, all for real. Selftest 304 → 319.

## 0.22.0 — 2026-09-13 (v3 P17: life packs — v3 complete)

Two optional packs for the work around the work.

- **`/brain:learn`** — spaced repetition with SM-2 (`skills/learn/scripts/srs.js`): decks in
  `.brain/learning/<deck>.json`; `due` prints only due cards (capped, default 20), so a drill costs
  the same however large the deck grows; grades below 3 restart a card with its ease kept, 3–5
  grow the interval (1 → 6 → interval × ease). Each session also compiles one new concept into
  the wiki, and reference facts must come from a cited source, never invented.
- **`/brain:career`** — case studies built from the brain's own specs, reviews and ADRs
  (assembled → drafted → publishable), a master CV with role variants, an evidence-backed skill
  matrix, and mock interviews grounded in real decisions. Everything lives in `.brain/private/`,
  which new brains gitignore and search never indexes. **Guards:** a case study can't be
  `publishable` without `confidentiality: cleared`, and an uncleared one can't be written outside
  `private/` — Edits are checked against the file's resulting text.
- The idea hub needs no new skill: `/brain:dump` captures ideas, and `/brain:research` validation
  mode decides pursue / park / kill.
- Router: "practice <language> flashcards", "spaced repetition", "case study", "mock interview",
  "update my CV" — with a guard so "best practice" stays out of the learn pack.
- Selftest 286 → **304 checks**. **v3 is complete:** P10–P17 close all seven gaps from the
  competitive re-benchmark.

## 0.21.0 — 2026-09-13 (v3 P16: team mode)

One brain, several people, no merge fights.

- **Union merges** — new brains ship `.gitattributes` so `wiki/log.md`, `sessions/agents.md` and
  `sessions/review-required.md` merge with git's built-in union driver: two people logging work
  in parallel never conflict. Verified end to end in the selftest with a bare repo and two clones.
- **Per-machine caches stay local** — `sessions/.gitignore` keeps the graph cache, dashboard,
  injection receipts, edit counts, health report, gate counters and loop state out of git.
- **`/brain:lock`** (`hooks/scripts/lock.js`) — a committed, expiring `LOCK.md` on one spec or
  the whole brain (`acquire` / `release` / `status`, default 8 hours; identity from
  `MONKEY_BRAIN_AUTHOR`, then git's user.email / user.name). Teammates see it at session start
  (`brain-status`, never dropped by the budget), and `guards` keeps their writes out of the
  locked scope until it's released or expires; taking over needs `--force` after agreeing.
- **Per-author digests** — a teammate's same-day standup is never overwritten: the second
  author's file gets a name suffix, and every digest records its author.
- `/brain:init --update` adds `.gitattributes` and `sessions/.gitignore` to existing brains;
  instance manual §7 explains working as a team. Router: "lock the <x> spec", "who has the lock",
  "release the lock" — with a guard so app "lock screen" work stays app work.
- Selftest 267 → **286 checks**.

## 0.20.0 — 2026-09-13 (v3 P15: learned bans)

A correction made three times becomes a rule; a rule with a pattern becomes enforcement.

- **Fixed: the gates missed specs that keep the template's comments.** `lib.parseFrontmatter`
  didn't strip YAML inline comments, so a spec line like
  `tier: architecture   # quick | feature | architecture` parsed as the whole string and **the plan
  and TDD gates never fired** for that spec (the P9 dogfood specs had no comments, which hid it).
  Unquoted values now drop a `#` comment that follows whitespace, as YAML does; quoted values are
  untouched. Regression tests in `lib.js` and the selftest.
- **Learned bans** (`hooks/scripts/bans.js`) — an active instinct can carry `ban:` (a
  single-quoted regex), `ban_paths:` (a regex on the project path) and `enforce: warn|block`.
  `warn` matches in the text a write adds are reported right after it (instinct-track), with the
  line; `block` matches are refused before the write (guards). Invalid patterns are skipped, never
  fatal.
- **Pack bans** — the product-design pack ships `bans.json` (gradient text, glassmorphism, radii
  over 16px, accent side-stripes, tracking over 0.15em), active while a workstream declares
  `pack: product-design`.
- **The instinct queue** (`hooks/scripts/instincts.js`) — `status` ranks pending rules by
  confidence (explicit, or from the evidence count) and flags `promote?` (≥ 0.8) and stale
  (> 30 days); plus `promote`, `prune` (kept in `pruned/`) and `test <file>`. `/brain:review`
  works the queue; promotion stays the curator's call.
- `brain-status` lists how many learned bans are enforced; the instinct template gains
  `confidence`, `ban`, `ban_paths` and `enforce`.
- Selftest 253 → **267 checks**; the example brain still lints clean under the new parser.

## 0.19.0 — 2026-09-13 (v3 P14: daily-driver workflows)

The everyday rituals, each reading the compiled brain and filing its result back.

- **`/brain:digest`** (`hooks/scripts/digest.js`) — standup (24 h) or weekly review (`week`):
  **Blocked** first (open P0s, specs the plan gate keeps blocking, the last doctor report,
  workstreams idle 21+ days), then **Done** (log entries + git commits in the window), then
  **In flight** (running loops, open specs with AC progress, each workstream's next step). The
  weekly adds decisions made, specs closed, the instinct queue and real token usage. Filed to
  `sessions/standup-<date>.md` / `weekly-<date>.md`.
- **`/brain:dump`** — classify a loose note and file each part where the brain will find it:
  decision → `decisions/` ADR · fact → `memory/` · next step → the workstream's `## Next` · idea
  → `wiki/research/ideas.md` · link → `Clippings/` · correction → `instincts/pending/`.
- **`/brain:dashboard`** (`dashboard.js`) — one self-contained, offline HTML page
  (`sessions/dashboard.html`): index stats, open specs with AC progress bars, loops,
  workstreams, health, recent log and decisions, 7-day tokens by model. All brain text is
  HTML-escaped; `--open` opens it in the default browser.
- **`/brain:ci`** (`ci.js`) — GitHub Actions from the detected stack: Node (npm / pnpm / yarn,
  running whichever of lint, typecheck, test and build exist), Python, Go, .NET and Rust.
  Previews with `--dry-run`; never overwrites without `--force`. **Doctor check 19** warns on a
  code project with no CI.
- **Modes, not more skills** — to keep the always-on skill list small, idea validation (pursue /
  park / kill) lives in `/brain:research`, URL critiques (P0–P3, heuristics + WCAG) in
  `/brain:product-design`, and meeting prep in `/brain:brief`.
- Router: standup, weekly review, dump / "we decided", dashboard, set up CI, validate this idea,
  critique <url>, meeting prep — with a guard so an app's "analytics dashboard" feature doesn't
  route to the brain dashboard.
- Selftest 230 → **253 checks**.

## 0.18.0 — 2026-09-13 (v3 P13: blast-radius routing)

Size a change from the code it actually touches, before choosing the gate.

- **`hooks/scripts/graph.js`** — a zero-dependency import-graph scanner for JS/TS (ES imports,
  `require`, dynamic `import()`, and the CommonJS `require(path.join(__dirname, …))` idiom),
  Python (absolute and relative imports), Go (module paths via `go.mod`) and C# (`using` →
  `namespace`). It skips `node_modules`, build output and dot-folders, and caches the graph in
  `sessions/graph.json` keyed by file mtime, so a rebuild re-reads only what changed. 1,000 files
  scan in well under 2 s.
- **`radius`** walks everything that imports the anchors (2 hops) and scores files × directories
  × file types into a suggested tier — `quick` ≤ 3 · `feature` ≤ 45 · `architecture` above, which
  arms the plan gate — and a model.
- **`/brain:plan`** runs it before settling a spec's tier and records the radius line as the
  rationale; instance manual §5 explains the sizing.
- The smoke test on this repo first reported 0 internal imports — every hook loads its helpers
  with `require(path.join(__dirname, …))` — so the scanner learned that idiom; `lib.js` now shows
  18 dependents (architecture) and `search.js` 2 (quick).
- Selftest 218 → **230 checks**.

## 0.17.0 — 2026-09-13 (v3 P12: loops that stop)

Autonomous iteration with a stop condition the brain supplies, not the token budget.

- **`/brain:loop`** + `hooks/scripts/loop.js` — three loop types: `spec` (build → verify; done
  when every AC in the spec is ✅), `research` (done when `wiki/research/<slug>.md` has a
  Recommendation and stops changing) and `design` (done when the project page has no open P0).
  Each tick is checked for livelock (the same result 3 ticks running), stalls
  (`--max-no-progress`, default 3) and a tick cap (`--max-ticks`, default 12). State lives in
  `sessions/loops/`; spec loops log every tick in the spec's `## Loop log`.
- **Survives `/clear` and compaction** — `brain-status` lists running loops at every session start.
- **Verifier ≠ generator** — while a loop started with `--generator` runs, `agent-track` blocks a
  verify / review / audit dispatch on the same model family.
- **Plan-gate escalation** — the second time the plan gate blocks source writes for the same
  unapproved architecture spec, `guards` tells the model to stop retrying, writes
  `sessions/review-required.md`, and `brain-status` surfaces it next session.
- Router: "keep going until…", "loop until…", "iterate … until" → `/brain:loop`. Instance manual
  §4 notes loops and the escalation.
- Selftest 197 → **218 checks** (217 off Windows).

## 0.16.0 — 2026-09-13 (v3 P11: real receipts)

Token accounting from Claude Code's own transcripts instead of estimates.

- **`/brain:usage`** (`hooks/scripts/usage.js`, injected) — tokens per day, model and git
  branch, the prompt-cache hit ratio (cache reads ÷ all input) and the subagent share, read
  from `~/.claude/projects/<project>/` transcripts and each session's `subagents/`. Every API
  response is logged once per content block, so totals dedupe by message id. Honors
  `CLAUDE_CONFIG_DIR`, and matches the transcript folder case-insensitively on Windows (Claude
  Code records `f--…` for `F:\…` — the smoke test on this repo's live session caught it).
  About 100 ms on a session of 67 API calls.
- **Outcome ledger** — hook #7 `agent-track` also runs on `SubagentStop`: each finished
  subagent adds a `↳ done|empty` line to `sessions/agents.md` with the model(s) that actually
  ran and its real token count from its own transcript.
- **Doctor 15 → 18 checks:** 16 cache safety (warns when `ANTHROPIC_BASE_URL`, from the
  environment or settings, routes through a non-Anthropic host); 17 cache-hit ratio over 7
  days (warn < 50%, info < 80%); 18 dispatch outcomes (warn when ≥ 25% of the last 20
  subagents returned nothing).
- **CI** — `.github/workflows/selftest.yml` runs the hook self-check, the selftest and a strict
  lint of the example brain on Windows, macOS and Linux × Node 18 and 22.
- Router: "token usage / token report / cache hit" → `/brain:usage` (no brain needed). Hook
  events 8 → 9.
- Selftest 184 → **197 checks** (196 off Windows).

## 0.15.0 — 2026-09-13 (v3 P10: always-on recall)

Always-on recall like a competitor's, without its database, embedding server, or install steps.

- **Built-in recall** (`hooks/scripts/search.js`) — pure-Node BM25 over the compiled layers
  (`wiki/`, `decisions/`, `specs/`, `projects/`, `memory/`; never `raw-sources/` or the
  index/log hubs), read fresh from the files on every call, so it can't go stale. About
  100 ms on the 69-page example brain.
- **The `brain-search` MCP serves it by default** (`search-mcp.js`, replacing `qmd-mcp.js`):
  `brain_search` (ranked pages + snippets) and `brain_brief` (a cited pack of at most ~2k
  tokens). Opting into qmd still hands off to vector search; without a brain the server
  exposes zero tools and no instructions.
- **`/brain:brief <topic>`** — the command form of the pack (`model: sonnet`, `effort: low`);
  the router sends "brief me on X" / "catch me up on X" to it.
- **First-prompt recall** (`recall.js`, UserPromptSubmit) — a session's first natural-language
  prompt is searched against the brain, and up to 3 pages matching at least 2 of its words
  are injected (~300 tokens). `MONKEY_BRAIN_RECALL=0` turns it off.
- `brain-status` names the search tools every session; doctor check 10 reports built-in
  coverage (qmd is now an `info`-level upgrade past ~100 pages, not a warning); hook
  registration expects `recall`. Instance manual §8 rewritten.
- Selftest 168 → **184 checks**.

## 0.14.0 — 2026-09-13 (capability plugins ship with brain + brain-all bundle)

Installing `brain` now installs the core craft layer too — no separate step.

- **Five plugin dependencies** in `.claude-plugin/plugin.json` — github,
  frontend-design, superpowers, security-guidance, code-modernization — resolved
  from `claude-plugins-official` and enabled together with brain. The marketplace
  allowlists that source (`allowCrossMarketplaceDependenciesOn`). They are the
  `auto_install: true` entries of `recommended-plugins.json`; selftest keeps the two
  in sync. If the official marketplace is missing (network/policy), brain reports a
  dependency error until it is added.
- **`brain-all` opt-in bundle** (`bundles/brain-all/`, `/plugin install
  brain-all@monkey-brain`) — brain plus every official plugin (293 at generation),
  minus `explanatory-output-style` / `learning-output-style`, which contradict the
  default terse mode. `bundles/gen-brain-all.js` regenerates it from the official
  catalog; `--check` exits 1 on drift — run it before each release, because a
  plugin the catalog drops makes the whole bundle unloadable.
- `/brain:init` step 6 and `plugins.js` mark the five as ✓ shipped (mention, don't
  offer) and name the bundle; instance manual §9 updated.
- Selftest 164 → **168 checks**.

## 0.13.0 — 2026-09-13 (terse mode on by default)

Terse output no longer needs activating — installing the plugin turns it on.

- **Hook #1 `brain-status` injects the terse rules at every session start**, in
  every project (brain or no brain) and on every source (startup/resume/clear/
  compact, so it survives compaction). The rules are read at runtime from the
  `## Rules` section of `skills/terse/SKILL.md` — one source, no drift. In a
  brain, the block is priority 0 (never dropped by the injection budget).
- **Opt out:** `/brain:terse off` for the session; an empty `.no-terse` file at the
  project root, or `MONKEY_BRAIN_TERSE=0`, turns it off permanently.
- `/brain:terse` is now the toggle (off / back on); the trigger-router also routes
  "more verbose" / "normal verbosity" to it.
- Selftest 158 → **164 checks**.

## 0.12.1 — 2026-07-18 (Phase 9: dogfood — escaped-pipe wikilink fix)

Dogfooding the engine on a fresh brain (scaffold → lint-clean + doctor-clean;
7/7 enforcement gates fire) surfaced a real parser bug, now fixed.

- **Escaped-pipe wikilinks in tables** — a link like `[[page\|Label]]` inside a
  markdown table (where the display pipe must be escaped as `\|`) was parsed by
  splitting on `|` only, leaving a dangling `\` so the target read as `page\` and
  was wrongly reported **broken**. Fixed the target extraction (`split(/\\?\|/)`)
  in all three link parsers — `lint.js`, `doctor.js`, and `wiki-check.js`. The
  bundled 69-page example brain, which had 16 such false positives, now lints
  **clean** (0 broken, 0 orphans) under `--strict`.
- Selftest 156 → **158 checks** (escaped-pipe regression in lint + wiki-check).

## 0.12.0 — 2026-07-18 (Phase 8: /brain:doctor health monitor)

Fifteen deterministic health checks (benchmark parity), with receipts, and a
report that the next session's status block surfaces on its own.

- **`/brain:doctor`** (`skills/doctor/` + `scripts/doctor.js`) — the mechanical
  scan is injected via `` !`…` `` (zero model tokens), then the skill triages.
  The 15 checks: **1** broken links · **2** orphans · **3** stale/contradiction
  flags · **4** index freshness vs page count · **5** Clippings backlog · **6**
  log gaps (session activity newer than the log) · **7** uncommitted `.brain/` ·
  **8** hook registration · **9** injection size vs budget (reads
  `injection-stats.json`) · **10** semantic-index freshness · **11** WIP limits
  (≤3 active, none idle 21+ days) · **12** instinct-queue overflow · **13** specs
  without a test plan · **14** open **P0** findings · **15** schema version vs
  engine — plus a **model-mix** line from `sessions/agents.md`. Levels
  `ok · info · warn · crit`; **criticals gate `/brain:wrap`**.
- **Health report surfaced next session:** `doctor.js` writes
  `sessions/health.json`; **hook #1 `brain-status`** reads it and injects a compact
  `🩺 Health` line (counts + top findings + staleness) whenever the last run had
  open warnings/criticals — so failures carry into the next session for free.
- **Routing:** `effort: high` (main-model triage); the trigger-router now routes
  "brain doctor / brain health / is the brain healthy / health-check the brain" →
  `/brain:doctor` (and keeps "lint the brain" → `/brain:lint`).
- `--strict` exits nonzero on any warning/critical (CI); `--json` emits the report.
- Selftest 144 → **156 checks** (doctor ×10, router ×2); both manifests validate
  `--strict`.

## 0.11.0 — 2026-07-18 (Phase 7: product & game pipelines)

Two domain pipelines codified on top of the develop lifecycle — research always
filed, plans always with numbered ACs, approval always gating architecture code.

- **`/brain:game`** (`skills/game/`) — the game pipeline: concept → **GDD** →
  prototype spec → build → **playtest** → **balance**. The GDD captures concept /
  MDA / core loop / progression / art direction; its open questions become the
  prototype spec's acceptance criteria (`/brain:plan`, tiered); each playtest is
  **ingested as a raw source** so observations are searchable; each balance
  decision is a `decisions/` ADR. `effort: high`, main model (design judgment).
- **GDD template** `templates/gdd.md` (schema master + bundle, re-synced) —
  `type: gdd`, MDA framework, core-loop framing, mechanics table, progression &
  economy, win/loss, art direction, scope/platform with engine entity links
  (godot / unity / web). Every brain now carries it (distributed by
  `/brain:init --update`).
- **The product pipeline** (idea → PRD → spec → build → track → wrap) needs no new
  skill — it's the standard lifecycle composed with the `product-management` /
  `product-tracking` capability plugins. Documented alongside the game pipeline in
  the instance manual's new **§10 "Domain pipelines"**.
- **Router** routes "start/design/prototype a game", "GDD", "core loop",
  "playtest", "game balance" → `/brain:game`.
- Selftest 137 → **144 checks** (game skill ×3, GDD template ×1, §10 ×1, router
  ×2, routing map now 13 skills); both manifests validate `--strict`.

## 0.10.0 — 2026-07-18 (Phase 6.5: product-design expertise pack)

The first **domain-expertise pack** — packaged process + searchable knowledge
that runs on top of the brain and files every artifact back. Generalizes the
ui-ux-pro-max pattern into a reusable format.

- **`/brain:product-design`** (`skills/product-design/`) — a five-phase
  industry-standard process (discovery → definition → ideation → design →
  validation), each phase filing to the right `.brain/` folder (research →
  `wiki/research/`, personas/journeys → `wiki/syntheses/`, decisions →
  `decisions/`, anti-patterns → `instincts/pending/`). Hands the visual build to
  `ui-ux-pro-max` (design system) + `frontend-design` (build) with the brain's
  accumulated context injected. `effort: high`, main model (judgment).
- **Pack format** (`SKILL.md` + `data/` + `templates/` + `checklist.md`) — the
  reusable shape for later packs (game design, analytics):
  - `data/`: `methods.md` (JTBD, Crazy 8s, SCAMPER, Double Diamond, dot-voting…),
    `heuristics.md` (Nielsen's 10, with severities), `accessibility.md` (WCAG 2.2
    AA under POUR).
  - `templates/`: `persona`, `journey-map`, `hmw` (problem statement + How-Might-We),
    `usability-test-script`.
  - `checklist.md`: the **validation gate** — when a workstream's project-status
    names `pack: product-design`, `/brain:wrap` runs it and **open P0 findings block
    "done"** (Nielsen catastrophes, Level-A a11y failures on core tasks, structural
    design decisions with no ADR) — exactly like security P0s.
- **Wiring:** new `pack:` field on the project-status template (schema master +
  bundle, re-synced); `/brain:wrap` step 1 runs the active pack's checklist gate;
  the trigger-router routes "design a product / create personas / user journey /
  how-might-we / usability test / accessibility audit" → `/brain:product-design`.
- Selftest 127 → **137 checks** (pack structure ×7, router ×2, routing map now 12
  skills); both manifests validate `--strict`.

## 0.9.0 — 2026-07-18 (Phase 6: bundled-plugin manifest)

Capability plugins do the craft; the brain records the knowledge. `/brain:init`
now offers a curated set, and every plugin's output has a named home in `.brain/`.

- **Recommended-plugins manifest** (`skills/init/recommended-plugins.json`): the
  authoritative set of nine capability plugins — `github`, `frontend-design`,
  `superpowers`, `security-guidance`, `product-tracking-skills`,
  `code-modernization`, `productivity`, `product-management`, and
  `ui-ux-pro-max` — each with its category, what it auto-fires on, a
  brain-integration note, and the exact `.brain/` folder(s) its decisions,
  findings, and artifacts get **filed back into**.
- **`scripts/plugins.js`** renders the offer deterministically (`--verbose` adds
  the integration notes, `--json` dumps the manifest for the future
  `/brain:doctor`) — the same script-does-the-mechanics / skill-does-the-judgment
  split as `lint.js`.
- **`/brain:init` step 6** now offers the set: it lists them, recommends only the
  ones relevant to the project, and installs **model-driven** via `/plugin` after
  confirming the current command with the curator (marketplace names evolve) —
  never silently. Skipped on `--update`.
- **Instance manual §9 "Capability plugins (the craft layer)"** (schema master +
  bundle, re-synced) states the contract — *plugins do the craft; the brain
  records the knowledge* — with the per-plugin filing map and the precedence
  chain (deterministic trigger > domain pack > domain skill > craft plugin >
  general model).
- Selftest 120 → **127 checks** (manifest shape ×4, `plugins.js` ×2, §9 ×1);
  both manifests validate `--strict`.

## 0.8.0 — 2026-07-17 (Phase 5.5: model routing & parallel fan-out)

The right model does each kind of work by default, and routine work can fan out
to Sonnet subagents in parallel.

- **Routing frontmatter across all 11 skills** (`model`/`effort` are honored
  skill fields): judgment & synthesis (`plan`, `review`, `wrap`, `query`,
  `lint`, `compress`) run at `effort: high` on the session's main model — never
  downgraded; routine execution (`ingest`, `research`, `build`) pins
  `model: sonnet` · `effort: medium`; `init` sonnet/low; `terse` haiku/low.
  Hook #7 already enforces the same policy on subagent dispatches.
- **Two Sonnet fan-out subagents** (`agents/`): `brain-researcher` (read-only —
  one focused research slice → cited findings; spawn several in parallel) and
  `brain-librarian` (batch ingest — the 8-step compile in an isolated window,
  respecting raw-sources immutability + append-only log). Each pins
  `model: sonnet`, so hook #7 passes them through while still logging the
  dispatch to `sessions/agents.md`.
- **Fan-out patterns documented** in the skills + READMEs: research fan-out (N
  researchers → main-model synthesis), batch ingest (one librarian per source),
  build+review pair (Sonnet implementer vs main-model auditor), competing
  hypotheses. Spawn concurrently in one message; only summaries return.
- Routing table in `skills/README.md`; agents in `README.md`.
- Selftest 115 → **120 checks** (routing ×2, agents ×3); validates `--strict`.

## 0.7.0 — 2026-07-17 (Phase 5: memory & context engineering)

The three memory tiers (wiki · decisions/memory · instincts) become
self-feeding, semantic search is bundled but opt-in, and every injection now
leaves a receipt.

- **Instinct auto-detection** (`instinct-track.js`, PostToolUse): the Gap-#9
  loop mechanized — tallies edits per file across **distinct sessions** in
  `sessions/edit-counts.json`; at 3+ (`MONKEY_BRAIN_INSTINCT_THRESHOLD`) it
  emits a **once-per-file advisory** to file a rule in `instincts/pending/`
  (never a block; bookkeeping files exempt). Scripts notice; the model writes
  the rule.
- **Auto-distillation** (`wrap.js` Stop + `brain-status.js`): after a session
  whose last logged step was `build|review`, the wrap hook blocks **once** if
  no ADR was filed to `decisions/` near that entry — prompting the model to
  distill the "why". `brain-status` gains a **"Decisions (the why)"** section
  so recent ADRs are injected every session; `/brain:wrap`'s definition-of-done
  now includes distilling decisions.
- **Semantic search — opt-in qmd** (`qmd-mcp.js` + `.mcp.json`): a
  `brain-search` MCP wrapper, dormant by default (schema §8: qmd is deferred
  until the wiki outgrows the index ~100 sources). Hands off to real
  `qmd mcp` only when a brain is present **+ opted in** (empty `.qmd` marker or
  `MONKEY_BRAIN_QMD=1`) **+ qmd on PATH**; otherwise a stdlib no-op MCP server
  (valid protocol, zero tools) so no session shows a failed server. `wrap.js`
  SessionEnd runs a detached `qmd update` re-index when opted in;
  `brain-status` surfaces the enabled state or nudges to enable near the
  ceiling. Instance CLAUDE.md §8 documents the steps.
- **Compaction survival** (`snapshot.js`): PreCompact snapshots now also carry
  **active specs and projects** (tier/phase/approval) — the in-flight work most
  costly to lose, not just the next steps.
- **Budget-receipt groundwork** (`brain-status.js`): each injection's size
  (tokens, budget, sections kept/dropped) is appended to
  `sessions/injection-stats.json` (rolling last 20) for the future
  `/brain:doctor` — zero added tokens.
- Selftest 95 → **115 checks** (instinct-track ×7, decisions ×4, qmd-mcp ×5,
  snapshot ×2, receipts ×3); plugin validates `--strict`.

## 0.6.0 — 2026-07-17 (Phase 3 complete: develop lifecycle + token discipline)

- **Develop-lifecycle skills** (the v2 schema's verbs):
  - **`/brain:research`** — wiki-first, then codebase, then web; every finding
    cited; filed to `wiki/research/` with a Recommendation; hands off to plan.
  - **`/brain:plan`** — `specs/<feature>.md` with numbered ACs, test plan, and
    tier + rationale; **approval stays curator-owned** (`plan_approved: true`
    only after explicit approval in conversation — never self-set); creates the
    `projects/` workstream page.
  - **`/brain:build`** — red→green→refactor against the ACs in slices; treats
    the TDD gate as the reminder it is; progress ticked in the spec; ADRs
    distilled to `decisions/`; log + commit per milestone.
  - **`/brain:review`** — AC-by-AC verification with evidence (runs the suite
    itself), severity-ordered code review, findings **filed back**: review
    synthesis page, `decisions/` ADRs, 3+-repeat corrections drafted to
    `instincts/pending/` (the Gap-#9 feedback loop starts working); closes the
    spec honestly (`status`/`phase`/`audit_score`).
- **Token-discipline skills** (Caveman-inspired):
  - **`/brain:terse`** — session output-compression mode with the compression
    guard (code, commands, paths, errors, ACs never compressed); `off` to end.
  - **`/brain:compress`** — permanent instruction-file compression (CLAUDE.md,
    memory, rules; never wiki knowledge pages) with before→after byte/token
    receipts and a no-loss verification step.
- **trigger-router** learns the new phrases: "research X", "write/draft a
  spec", "implement the spec", "review the changes", "be terse" (works
  brainless), "compress CLAUDE.md".
- Selftest 88 → **95 checks**.

## 0.5.0 — 2026-07-17 (Phase 4: schema v2 + tier gates)

- **Schema v2 template** (master `schema/brain-template/`, bundle re-synced):
  new record layers `specs/`, `projects/`, `sessions/`, `decisions/`,
  `instincts/{pending,active}/`, `wiki/research/`; new templates `spec`
  (numbered ACs, `tier`, `plan_approved`, `tdd`), `decision` (ADR),
  `project-status`, `instinct`, `research`; log prefixes extended with
  `session | research | plan | build | review`; instance CLAUDE.md rewritten
  at `engine_version: 2.0` (records table, develop lifecycle, tier table).
  Engine master `schema/CLAUDE.md` bumped to v2.0 with the same conventions —
  section numbers kept stable (hooks/skills cite them).
- **Migration:** `new-brain.js --update` and `bootstrap/new-brain.ps1 -Update`
  now ensure every template directory exists and add missing structural files
  (`.gitkeep`, `Clippings/.gitignore`) — seed wiki pages are never added to an
  existing brain, knowledge is never touched.
- **TDD gate** (guards rule 5, schema §4.4): while an active
  feature/architecture-tier spec exists (without `tdd: false`), creating a NEW
  project code file with no test companion is blocked — looks for same-dir
  `<name>.test/.spec`, a sibling `__tests__/`, and root-level
  `test|tests|spec|specs` dirs. Quick tier stays advisory-only. Test-file
  detection strengthened for both gates (`foo.spec.ts`, `test_foo.py`,
  `test.js` now recognized).
- **brain-status:** new "Active projects" section (tier · phase per
  workstream, read from `projects/`).
- Selftest 79 → **88 checks** (TDD gate ×6, projects section, v2 scaffold,
  v1→v2 migration ×2).

## 0.4.0 — 2026-07-17 (Phase 3 core skills + Phase 2 hook set complete)

**Skills — the SDLC verbs land** (`/brain:*`, all auto-activating):

- **`/brain:init`** — self-contained scaffold: bundled `brain-template/` +
  `scripts/new-brain.js` (Node port of `bootstrap/new-brain.ps1`; create /
  `--update` / `--force` / `--sync-template`), because marketplace installs
  ship only `plugin/`. Wires the root `@.brain/CLAUDE.md` import, honors and
  clears `.no-brain`. `schema/brain-template/` remains the canonical master —
  selftest fails when the bundle drifts.
- **`/brain:ingest`** — the 8-step compile checklist (canonicalize → summary →
  5–10+ cross-links → index → log → commit), batch/Clippings modes, gate-aware.
- **`/brain:query`** — index-first retrieval with citations; novel answers
  filed back to `syntheses/` (plain lookups stay lightweight).
- **`/brain:lint`** — `scripts/lint.js` mechanical scan injected via `` !`…` ``
  preprocessing (broken links, orphans, frontmatter gaps, index drift,
  Clippings backlog, strays; `--strict` for CI), then the model's reasoning
  pass (contradictions, staleness, gaps).
- **`/brain:wrap`** — definition-of-done: verify honestly, sync log + index +
  resume narrative, commit with vault conventions.

**Hooks — Phase 2 set complete (8/8):**

- **#2 `trigger-router.js`** (UserPromptSubmit): deterministic natural-phrase
  routing to the skills ("ingest this", "wrap up", "lint the brain", "what
  does the brain know", "set up a brain"). Never blocks; suggests
  `/brain:init` when a brain-needing phrase fires in a brainless project.
- **#5 `snapshot.js`** (PreCompact): deterministic working-state snapshot
  (resume next steps + task-log tail, wiki log heads, backlog) to
  `.brain/sessions/` before compaction.
- **#6 `wrap.js`** (Stop + SessionEnd): once-per-session stop gate when wiki
  pages changed after the last `log.md` entry; SessionEnd self-heals
  `index.md` `source_count`/`page_count`/`updated` from the filesystem.
- **#7 `agent-track.js`** (PreToolUse Agent|Task): every dispatch logged to
  `.brain/sessions/agents.md`; heavy dispatches without an explicit model
  blocked once per session with the routing table (haiku triage · sonnet
  routine · main-model judgment).
- **#1 `brain-status.js`** grew the no-brain fallback: one-line `/brain:init`
  offer on startup in brainless projects; `.no-brain` marker silences forever.

Selftest grows 36 → **79 checks** (router, wrap, snapshot, agent-track,
lint scan, init scaffold, template-sync guard, no-brain offer).

## 0.3.0 — 2026-07-17 (Phase 2, hook #8: resume system)

- **Hook #8a `resume.js`** (SessionStart, matcher `startup|clear`): finds
  `resume.md` (`.brain/resume.md`, falling back to the project root — works in
  brainless projects too) and injects it with a directive to **ask the user
  whether to continue from the notes or start fresh**. Own budget (≤1,200
  tokens): task log trimmed to its tail first, narrative hard-truncated with a
  pointer to the file; the ask-directive is never dropped. Silent when no file
  exists, on resume/compact sources, and on any internal error.
- **Hook #8b `resume-log.js`** (TaskCreated / TaskCompleted / SessionEnd):
  deterministically appends one line per event to `## Task log (auto)` and
  bumps the frontmatter `updated:` stamp — zero model tokens. Inside a brain
  the first event auto-creates `resume.md` from a seed; outside a brain it only
  appends to an existing file (never litters foreign repos).
- `schema/brain-template/resume.md` seeded (with `{{PROJECT}}`/`{{DATE}}`);
  `new-brain.ps1 -Update` now adds `resume.md` to existing brains when missing
  (never overwrites live state).
- Selftest grows to 36 checks (13 new resume cases).

## 0.2.0 — 2026-07-17 (Phase 2, first tranche)

- **Hook #1 `brain-status.js`** (SessionStart): detects `.brain/` and injects a
  budgeted status block (≤3,000 tokens; whole low-priority sections drop first,
  identity/index lines never): operating manual pointer, index stats,
  unprocessed Clippings, active specs + instincts, recent log, memory pointer.
  Silent in projects without a brain.
- **Hook #3 `guards.js`** (PreToolUse on Write|Edit|MultiEdit): secret patterns
  blocked everywhere; `raw-sources/` add-only (edits to existing sources
  blocked); `wiki/log.md` append-only (insertions and `updated:` bumps only);
  architecture-tier plan gate — dormant until `specs/` exists (Phase 4).
- **Hook #4 `wiki-check.js`** (PostToolUse): self-healing wiki — missing
  frontmatter and orphan pages block back into context for same-turn fixes;
  unresolved `[[links]]` are advisory only (deliberate TODO markers stay legal,
  schema §5). Aliases and folder-qualified links resolve; code spans ignored.
- **`selftest.js`**: fixture-based end-to-end suite, 23 checks
  (`node hooks/scripts/selftest.js`).
- `lib.js`: added `readTextSafe`, `parseFrontmatter`, `listFilesRecursive`.

## 0.1.0 — 2026-07-17 (Phase 1 skeleton)

- Plugin manifest (`brain`, displayName "The Monkey Brain") and repo-root
  marketplace manifest (`monkey-brain`) — the repo doubles as its own
  marketplace.
- Node hook runtime foundation: `hooks/scripts/lib.js` (stdin JSON, `.brain/`
  discovery with graceful degradation, token estimate, hook exit-code
  protocol, self-test). `hooks/hooks.json` registered empty — hooks land in
  Phase 2.
- Placeholders documenting what lands where: `skills/` (Phase 3), `agents/`
  (Phase 3–5.5), `.mcp.json` (Phase 5 qmd).
- MIT licensed: `LICENSE` at the repo root and in `plugin/` (the copy that
  ships with installs), `license` field in both manifests.
