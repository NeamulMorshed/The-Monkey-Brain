---
title: "Log — The Monkey Brain (engine)"
type: log
status: active
tags: [log, audit, chronological]
created: 2026-09-15
updated: 2026-09-15
---

# 🐵 The Monkey Brain (engine) — Log

Append-only audit trail. Newest at the bottom. Each entry is prefixed for grep:
`grep "^## \[" log.md | tail -5`. Prefixes:
`ingest | query | lint | schema | feat | session | research | plan | build | review`.

---

## [2026-09-15] feat | Brain scaffolded
Created an empty Monkey Brain instance for **The Monkey Brain (engine)** from the engine template. Ready to
ingest its first source.

## [2026-09-15] research | develop-lifecycle-dogfood
Three-slice fan-out (skill docs, hooks+selftest, roadmap history); four top claims re-verified in source. Filed [[develop-lifecycle-dogfood]]: lifecycle is 4 stages + utilities, gates scan all open specs, review has no hand-off, Stop nudges serialize, no wrap selftest. Recommends a feature-tier spec develop-lifecycle-fixes.

## [2026-09-15] plan | develop-lifecycle-fixes
Spec drafted from [[develop-lifecycle-dogfood]]: 12 ACs across gate scoping (`scope:` globs, unscoped fallback), review→build/wrap hand-off, consolidated Stop nudge with selftest, manual §4 as the single lifecycle definition. Tier feature (graph.js said quick, score 2; raised because gate behaviour changes). plan_approved stays false; awaiting curator review of ACs and two assumptions. Workstream page projects/develop-lifecycle.md created.

## [2026-09-15] plan | develop-lifecycle-fixes approved
Curator approved the spec as drafted ("Approve as drafted") and chose `scope:` globs in the spec over workstream matching. Feature tier, so plan_approved stays false (verbal agreement suffices, manual §5). Entering /brain:build.

## [2026-09-15] build | develop-lifecycle-fixes — AC-1…12
Test-first: 19 selftests added red, then guards.js scope matching + outside-project skip, lib.parseFrontmatter list parsing, wiki-check alias arrays, wrap.js consolidated Stop nudge, review/wrap/build/plan SKILL hand-offs, spec template `scope:`, manual §4/§10 + both READMEs, CHANGELOG 0.28.0, version bumps. selftest 354 → 372 ALL GREEN; both manifests validate --strict. Two ADRs filed: [[spec-scope-globs-gate-ownership]], [[one-stop-message-for-wrap-nudges]]. Research finding 9 corrected (Stop checks were individually tested). Spec → phase: review.

## [2026-09-15] review | develop-lifecycle-fixes
Suite re-run (never the ticks): 12/12 ACs met. Independent adversarial pass (opus, read-only) on the hook diff found 2 P0 (glob→regex passes clobbered each other → `src/**/*.js` matched nothing and an unapproved arch spec could be bypassed; unbalanced `[` threw → fail-open), 1 P1 (doctor/lint alias extractors still string-only), 5 P2 (parser edge cases, `..odd` dir). All fixed and pinned: selftest 372 → 390 ALL GREEN. Filed [[develop-lifecycle-fixes-review]]; spec → status: done, phase: done.

## [2026-09-15] session | lifecycle dogfood wrapped — v0.28.0
research → plan → build → review → wrap all ran on this repo and each left its commit (52b7157 … edb0500). Verified: selftest 390 ALL GREEN, both manifests --strict, spec develop-lifecycle-fixes done. Resume narrative rewritten; pushed to origin/main. Next: reinstall the plugin locally so the running hooks are 0.28.0; spec the doctor/lint link-scope gap.

## [2026-09-15] research | research-first-entry
Curator: the lifecycle should start from research by default, with an explicit skip. Two researcher slices (router/skills code; docs + history). Findings: research fires only on the literal word or idea-validation phrases; generic dev intent hits the v0.24.0 plan-before-build catch-all which never names research; the router reads specs but not wiki/research/; /brain:plan only *offers* research; no doc states an entry rule. Recommendation: research-first router default with related-research detection, skip phrases, a plan-step rule (quick tier exempt), docs stating the entry rule once. Filed [[research-first-entry]]; next `/brain:plan research-first-entry`.

## [2026-09-15] plan | research-first-entry
Drafted `specs/research-first-routing.md` from [[research-first-entry]]: feature tier (graph radius says quick, but the change alters the every-prompt router plus four doc surfaces), 10 ACs — research-first router default (AC-1), curator skip phrases (AC-2), related-research detection from wiki/research/ frontmatter (AC-3, AC-9), unchanged open-spec/question/no-brain behaviour (AC-4, AC-5), plan step 1 becomes a rule with quick exempt (AC-6), research early-exit (AC-7), entry rule stated once in the manual (AC-8), release checklist (AC-10). Awaiting curator walk-through.

## [2026-09-15] build | research-first-routing — AC-1…10
Test-first (19 red → green, selftest 390 → 408). trigger-router: catch-all enters at brain:research; related-research detection over wiki/research/ frontmatter (title/tags/aliases/slug token overlap, stop-listed dev vocabulary, first 8 KB, fail-open); skip phrases enter at plan and also suppress the literal-research rule; open-spec → build unchanged; no-brain hint names the lifecycle. /brain:plan step 1 is a rule (quick exempt); /brain:research early-exits when a page already answers; manual §4 states the entry rule (both copies), README row + skills README echo it. ADR [[research-first-entry-is-advisory]]. CHANGELOG 0.29.0, manifests bumped. Spec → phase: review.

## [2026-09-15] review | research-first-routing
Suite re-run: 10/10 ACs met. Live-brain probes + independent adversarial pass (opus): 0 P0, 6 P1 (`trivial` matched inside `non-trivial`; "should not skip research" read as a skip; two drifting copies of the skip pattern so "no need for research" routed *to* research; one shared token cited a page; five-letter plurals escaped the stop-list; two AC-3 assertions vacuous), 4 P2 (no-brain hint ignored the skip; unbounded citation list; "no research paper parser" and "trivial-looking" read as skips). All fixed and pinned: selftest 408 → 417. Filed [[research-first-routing-review]]; spec → done.

## [2026-09-15] session | research-first routing wrapped — v0.29.0
research → plan → build → review → wrap ran end to end for the second time today (49ec95d … 32a7789). Verified: selftest 417 ALL GREEN, both manifests --strict, spec research-first-routing done. Resume narrative rewritten; pushed; plugin reinstalled locally at 0.29.0.

## [2026-09-15] build | 0.29.1 — selftest from a marketplace install
The installed 0.29.0 cache's selftest threw ENOENT: the new AC-8 drift check read schema/brain-template/CLAUDE.md unconditionally, and marketplace installs ship only plugin/. Guarded with existsSync like the older drift check. Patch release 0.29.1; no behaviour change.

## [2026-09-15] research | brain-health-audit
Curator asked for a full review of the brain: standard, hooks, plugins, MCP, tokens, context management, model routing. Ran doctor/lint/selftest/validate/usage, probed every prompt hook, analysed model-switch cache cost over 15 transcripts, plus two read-only subagent audits (hook code on opus, skills/docs on the main model). 2 P0 (resume split-brain; gates off under a test/spec parent folder), 8 P1 (false doctor critical + phantom dispatches, link scope, Stop nags on hook writes, no engine knowledge, superpowers second lifecycle, dead security-guidance/github deps, librarian tools, leaky model block), 15 P2. Measured: ~270k tokens re-read per call; mid-session model switches cause 25 % of cache writes. Filed [[brain-health-audit]]; recommends specs brain-correctness → token-diet → engine-knowledge.

## [2026-09-15] plan | brain-correctness
Spec drafted from [[brain-health-audit]]: 15 ACs — one resume resolver + silent seed (AC-1…3), gates on project-relative paths + shared containment + log `updated:` check (AC-4…6), section-aware P0, phantom-free dispatch ledger, CI-by-workflow (AC-7…9), per-dispatch model block (AC-10), Stop nudges skip hook-owned files (AC-11), table-link orphans, librarian tools, § references and README counts (AC-12…14), release 0.30.0 (AC-15). Tier architecture (graph radius score 108, via lib.js). plan_approved: true on the curator's word: "do all of these one by one, on your own". Workstream projects/brain-hardening.md created.

## [2026-09-15] build | brain-correctness — AC-1…14
Test-first: 19 red → green, selftest 417 → 447 ALL GREEN. New `lib` helpers `resumePath`, `isSeedResume`, `inProject`, `openP0Lines`, `mdSection`; resume.js / resume-log.js / snapshot.js share the resolver; guards judge project-relative test paths; agent-track blocks per dispatch and skips fork phantoms; wrap nudges skip hook-owned files; doctor #7/#14/#18/#19 fixed; table-escaped links; librarian inline steps + WebFetch; § refs and README counts. Deviations in the spec Notes. CHANGELOG + manifests 0.30.0. Live doctor on this brain: 0 critical. Spec → phase: review.

## [2026-09-15] plan | token-diet
Drafted `specs/token-diet.md` from [[brain-health-audit]]: 10 ACs — one model-routing table in manual §5 (AC-1), no main-thread model pins: `model:` only with `context: fork` (AC-2), research synthesis on the session model (AC-3), context-size nudge in recall.js at ≥150k (AC-4), manual split into `reference.md` ≤10 KB + engine v2.1 (AC-5), descriptions ≤300 B (AC-6), ≥9,000 always-loaded bytes saved (AC-7), 3 bundled dependencies (AC-8), cheaper ingest/lint/wrap instructions (AC-9), release 0.31.0 (AC-10). Tier feature (radius score 45). PreModelSwitch hook dropped: skill switches don't fire it and `ask` is undocumented. Starts after brain-correctness closes.

## [2026-09-15] review | brain-correctness
Suite re-run: 15/15 ACs met. Independent adversarial pass (Opus vs a Sonnet build, probes against the pre-commit scripts): 0 P0, 2 P1 (negated headings like "Not fixed yet" closed open P0s; the hook-owned filter over-matched real pages named resume.md or under sessions/), 4 P2 (resume lookup from a subdirectory, seed edge cases, `updated:` with a time, copies/dead code/docs + a model-block opt-out). Five fixed and pinned, one declined with reason: selftest 447 → 463 ALL GREEN, both manifests --strict. Filed [[brain-correctness-review]]; spec → done.

## [2026-09-15] build | token-diet — AC-1…9
Test-first: 21 red → green, selftest 463 → 484 ALL GREEN. Manual §5 carries the one model-routing table (haiku/sonnet/opus/fable, fork-not-switch, effort medium), cited by agent-track, graph.js, the skills README and /brain:usage; six skills fork (`model:` + `context: fork`), eight lost their pins; research synthesizes on the session model; recall.js adds a context nudge past 150k (once per 100k band); the manual splits into CLAUDE.md (9.9 KB, engine v2.1) + an on-demand reference.md; descriptions ≤300 B (9.9 → 6.0 KB); always-loaded bytes 26,491 → 16,550; code-modernization offered instead of bundled; cheaper ingest/lint/wrap wording. This repo's brain refreshed with `new-brain.js --update`. ADR [[fork-not-switch-model-routing]]. Built on the main model without re-invoking `/brain:build` (then pinned to Sonnet — the very switch this spec removes). Spec → phase: review.

## [2026-09-16] plan | engine-knowledge
Drafted `specs/engine-knowledge.md` from [[brain-health-audit]] findings 4, 6, 7: one `lib.linkIndex` for wiki-check, lint and doctor covering specs/decisions/projects (AC-1), orphans counting inbound links from records (AC-2), quoted-wikilink frontmatter in every template + this brain converted (AC-3), superpowers outputs mapped into the brain with a write advisory (AC-4), the engine's ROADMAP/README/CHANGELOG/resume history ingested (AC-5), ≥10 subsystem concept pages + plugin entities (AC-6), a measurable search check (AC-7), resume history moved into the brain (AC-8), release 0.32.0 (AC-9). Tier architecture (radius 108 via lib.js); plan_approved on the curator's "do all of those on your own". Router fixes and docs drift split into a fourth spec, router-and-drift.

## [2026-09-16] plan | router-and-drift
Drafted `specs/router-and-drift.md` from [[brain-health-audit]] and a router probe that reproduced all six misfires with file:line: questions exempt from the research rule (AC-1), specific rules stop swallowing dev intent (AC-2), the noun "research" (AC-3), pasted subagent reports silent (AC-4), audit phrasings → doctor (AC-5), init offer once per session + open-spec list capped (AC-6), doctor #20 dependency health (AC-7), bundle regenerated + dead schema/ copies removed (AC-8), bootstrap wrappers (AC-9), home/wrap/GDD wording (AC-10), bounded growth of edit-counts and temp markers (AC-11), release 0.33.0 (AC-12). Tier feature (radius score 12). Starts after engine-knowledge closes.

## [2026-09-16] review | token-diet
Suite re-run: 10/10 ACs met, AC-2 amended. Independent adversarial pass (Fable vs an Opus build, probes on real transcripts): 0 P0, 3 P1 (the context nudge went dead after a compaction; two README sections still shipped five plugins; forking five skills lost the active instincts and paid a subagent bootstrap for nothing), 9 P2 (env parsing, slash commands, synthetic entries, quoted names on --update, normative rules off the always-loaded path, stale § refs, CHANGELOG size, marker growth). All fixed and pinned except marker growth (tracked in router-and-drift AC-11): only `build` forks, with `instincts.js active` injected. selftest 485 → 501 ALL GREEN; this brain refreshed. Filed [[token-diet-review]]; spec → done.

## [2026-09-16] ingest | the engine's ROADMAP, README, CHANGELOG and resume history
Four dated snapshots canonicalized into raw-sources/ with a summary each ([[engine-roadmap]], [[engine-readme]], [[engine-changelog]], [[engine-resume-history]]), plus 13 subsystem concepts (from [[session-injection]] to [[develop-lifecycle-stages]]) and 6 entities ([[claude-code]] and the capability plugins), written from the code by seven parallel brain-librarian workers (sonnet). The index listed every slug before the writers started, so no page was ever orphaned. Flagged staleness: the ROADMAP tracker stops at 0.26.0 and the resume history at 0.29.1.

## [2026-09-16] build | engine-knowledge — AC-1…9
Test-first: 10 red → green, selftest 501 → 513 ALL GREEN. `lib.linkIndex` is the one inventory for wiki-check, lint and doctor, covering specs/decisions/projects; orphans count inbound links from records; templates show the quoted-wikilink form; 18 bare-slug lines on this brain converted; superpowers designs/plans get an advisory naming their brain home. This brain: broken links 8 → none, orphans none; `search.js` on "hook architecture session start injection token budget" now ranks session-injection, resume-system, recall-and-search first. Root resume.md removed after its ingest; .brain/resume.md holds the real narrative. ADR [[links-resolve-across-records]]. CHANGELOG + manifests 0.32.0. Spec → phase: review.

## [2026-09-16] build | router-and-drift — AC-1…11
Test-first, after a dry run on a scratch copy caught two test-harness problems: 25 red → green, selftest 523 → 551 ALL GREEN. Router: questions exempt from the research rule, the noun "research" ignored, pasted subagent reports silent, doctor/dump yield to build orders, audit phrasings → doctor, the init offer once per session, at most 8 open specs in the hint. Doctor check #20 dependency-health (Python for security-guidance, a token for the github MCP; `MONKEY_BRAIN_PYTHON` override). Drift: `brain-all` regenerated (295/295), dead `schema/CLAUDE.md` + `schema/templates/` removed, bootstrap scripts wrap `new-brain.js` / `lint.js`, wording fixes, release checklist. Growth bounded: edit-counts ≤ 500 files, temp markers pruned after 7 days. ADR [[router-ignores-questions-and-reports]]. CHANGELOG + manifests + README badge 0.33.0. Spec → phase: review.

## [2026-09-16] review | engine-knowledge
Suite, lint and doctor re-run: 9/9 ACs met. Independent adversarial pass (Fable vs an Opus build, three scratch brains, 500-page timing, claims spot-checked against code): 0 P0, 3 P1 — knowledge pages stating pre-fix behaviour as current (six forks, a once-per-session model block, the wiki/-only link index) — and 13 P2: slug collisions silent, `specs/x` resolving to a project, templates indexed, case-sensitive slugs, O(n²) orphan scan, the superpowers advisory outside the project, dead helpers, a stale README badge, wrong line anchors, self-linking source pages, stale counts, a false PR-posting claim. Code fixed in d7b0519 (selftest 513 → 523); 14 pages corrected by a librarian pass that swapped line anchors for names. Filed [[engine-knowledge-review]]; spec → done.

## [2026-09-16] review | router-and-drift
Suite and `--strict` re-run: 12/12 ACs met. Independent adversarial pass (Fable vs an Opus build, router probes, doctor overrides, a fresh catalog): 0 P0, 2 P1 — the doctor audit clause swallowed "review the brain-hardening spec", and the catalog dropped `small-business`, leaving `brain-all` unloadable — and 12 P2: research-noun and init-adjective misses, `HANDBACK_RE` matching mid-prompt, "audit skills" stealing career, a "now"-only dump pivot, auxiliary questions, a spaced `MONKEY_BRAIN_PYTHON` path, the init marker muting dev guidance, key-order eviction and re-advice in edit-counts, weak test assertions, two "19-check" leftovers. All fixed test-first after a dry run on a scratch copy: 27 red → green, selftest 551 → 579 ALL GREEN. `brain-all` regenerated (294/294, 0.14.1) and a weekly `bundle-drift` CI job added; this brain refreshed; ADR [[router-ignores-questions-and-reports]] amended. Filed [[router-and-drift-review]]; spec → done; workstream brain-hardening → done.

## [2026-09-16] feat | 0.33.1 — LF manuals on Windows
The installed cache's selftest after the 0.33.0 reinstall failed two checks: the manual was 10,169 bytes. Cause: a marketplace install is a git clone, and with `core.autocrlf` on Windows the template came out CRLF (197 extra bytes); 9,972 bytes of content. Fixed test-first (2 red → green, selftest 579 → 581): `new-brain.js` writes every scaffolded `.md` as LF, and a root `.gitattributes` (`* text=auto eol=lf`) ships LF on fresh clones. The budget checks count LF bytes, which is what a brain loads.

## [2026-09-16] lint | post-restart check of the whole brain
Mechanical layer clean: lint (35 pages, no broken links, no orphans, frontmatter complete, index in sync), doctor 17 ok / 2 warn, repo and installed-cache selftests ALL GREEN (581), both manifests `--strict`. Wiring: 11 hooks registered across 10 events, 27 scripts, 25 skills, 2 agents, the `brain-search` MCP, 5 capability plugins enabled. Live probe of every hook path from the installed cache: session-start injection 2,287 B (554 avg tokens, budget 3,000), 10/10 router cases correct, recall ranks real pages, wiki-check clean on a real page, guards block a `raw-sources/` write and a secret, agent-track blocks a model-less dispatch, Stop silent with nothing unmet, `brain_brief` answers over 40 pages. Open: doctor #6 log-gap (this check, now logged) and #20 the missing `GITHUB_PERSONAL_ACCESS_TOKEN`; doctor #3's contradiction flag is the deliberate stale-snapshot note on [[engine-changelog]]. Found: the running session still executes cache 0.29.1 hooks after the restart — investigated separately.

## [2026-09-16] lint | independent end-to-end test of the installed plugin → 0.33.2
A harness written against the installed cache (not the repo selftest) ran 128 probes: scaffolding, all 15 registered hook commands across 10 events, a 38-prompt router matrix (one per rule plus negatives), the gates, the wiki layer, the 25 skills and their scripts, the `brain-search` MCP, the 6 installed plugins, and a full session lifecycle. 121 passed. Of the 7 failures, 5 were harness mistakes — `raw-sources/` is add-only by design (overwrite and edit are blocked), the brainless-repo hint does keep its lifecycle line, my SKILL.md parser assumed LF, `srs.js` takes `due <deck>`, and `stopCheck` has a deliberate 90-second grace — 1 is the curator-side `GITHUB_PERSONAL_ACCESS_TOKEN`, and 1 was real: the product-design rule missed an adjective between the article and the noun ("design the onboarding user flow", "design the onboarding screen", "redesign the checkout ux" fell through silently). Fixed test-first in 0.33.2 (4 red → green, selftest 589), pushed and reinstalled. Stop nudges re-probed past the grace: fires when pages changed after the last log write, once per session, again in a new session, silent when caught up, and log + git arrive in one block.

## [2026-09-16] lint | CI was red for five pushes → 0.33.3
Asked whether CI was checked: it had not been. `selftest` failed on every push from the brain-hardening wrap (`0fc702c`) through `cd12dfb`, on all 6 matrix jobs. First run: the Windows CRLF manual (fixed in 0.33.1). Since then only the step `Example brain lints clean`: the slug-collision check added in 0.32.0 flagged `examples/claude-code-brain`, where `sources/context-window` and `sources/permission-modes` shared basenames with their concepts. Renamed them `-docs`; `sources:` provenance, *Sources* sections and four doc-specific cross-links retargeted (21 pages); strict lint clean. `/brain:wrap` now runs the workflow `run:` steps locally and checks the pushed commit's CI, with red meaning not done (selftest 590, test-first).

## [2026-11-09] lint | bundle-drift red for five weeks → brain-all 0.15.0
Session-start doctor: 0 critical, 2 warnings (#6 log-gap, #11 `brain-hardening` idle 54d, a `done` workstream). `gh run list` showed the weekly `bundle-drift` job red on every run since 2026-10-12: the official catalog dropped `data-agent-kit-starter-pack` (so `brain-all` 0.14.1 was unloadable for everyone) and added 22 plugins. Regenerated from the live catalog with `gen-brain-all.js` → 315/315, bumped `brain-all` to 0.15.0 in both manifests, CHANGELOG entry. CI steps run locally: `lib.js` ok, selftest ALL GREEN, example-brain strict lint clean. The drift job did its job; nobody was watching it — a red scheduled run sends no push signal. Also: doctor #20 now passes (a token is set), but this session's github MCP got HTTP 401, so the token itself is invalid or expired. Skill cache is 0.33.3, so the reinstall step is done.

## [2026-11-09] feat | ci-signal → 0.34.0 (red CI is loud)
Spec [[ci-signal]], approved in chat. `bundle-drift.yml` now opens a `bundle-drift` issue on a red run (comments while open, own title for a fetch failure) and closes it when green, on the default branch only, one run at a time. Doctor #21 `ci-status` reads the newest decisive completed run per workflow on the default branch via `gh`; red → warning with `gh run view <id> --log-failed`; gh missing/offline/unknown default branch → info. Live: two failing dispatches on a throwaway `drift-test` branch (stale 0.14.1 bundle) opened issue #2 and commented once. Review on Fable ([[ci-signal-review]]): 2 P1 + 6 P2, all fixed red-first. Selftest 612 ALL GREEN, both manifests `--strict`, lint clean.

## [2026-11-09] research | motion & video skills as capability packs
Read three external skill sets via `gh` (no install): `github/awesome-copilot` gsap-framer-scroll-animation (MIT, 1 skill + 2 references), `remotion-dev/remotion` (13 public skills under `packages/skills/`, 68 internal maintainer skills ignored; custom licence), `emilkowalski/skills` (18 skills, MIT, `npx skills`). Filed [[motion-and-video-skills]]: offer them as per-project capability packs (web-motion, video, mobile-motion) through a `recommended-skills.json` that `/brain:init` offers, and wire them into the brain — router rules below its own workflows, §9 filing rules (audits → research + specs, reviews → syntheses with P0 gating wrap, choices → ADRs, taste rules → pending instincts), a motion test plan, a thin `/brain:video` pipeline. Next: `/brain:plan` → spec `motion-skill-packs`.

## [2026-11-09] plan | motion-skill-packs
Spec [[motion-skill-packs]] drafted from [[motion-and-video-skills]] on the curator's "write the spec here": 12 ACs over the pack manifest + offer (`recommended-skills.json`, `skills.js`), routing (a craft line below the brain's workflows), filing and review rules, a motion test plan, seeded pending instincts, terse handling of scripted greetings, and release. Tier `feature` (graph radius: 4 files, 2 modules, score 8, no dependents). Workstream [[skill-packs]] opened; `brain-hardening` marked done (it was idle 54 days with phase done).

## [2026-11-09] review | motion-skill-packs → 0.35.0 done
Built test-first by a Sonnet fork (4 commits, selftest 664), reviewed on Fable ([[motion-skill-packs-review]]): 0 P0 / 5 P1 / 12 P2 — video rule false positives, three user-invoked upstream skills, `improve-animations`' own `plans/` folder, a failing gsap install, a repeating offer — all fixed red-first in `95e47f7` (selftest 698). Spec [[motion-skill-packs]] and workstream [[skill-packs]] → done. Next: a `/brain:video` pipeline spec once the video pack is in real use.

## [2026-11-09] build | skill-pack security hardening → 0.35.1
Fixed the four findings from the automated review of the 0.35 skill packs, test-first: exclusive-create (`wx`, 0600) offer markers in the router, line-wise declined-pack parsing, `validInstall` allowlist + secret scan on manifest steps/fallbacks/notes with render-time skipping, and the restored AC-4 no-npx assertions. Selftest 715, all green; plugin bumped to 0.35.1.

## [2026-11-10] session | ADR for 0.35.1, first release, /brain:update idea
Filed ADR [[pack-install-commands-allowlisted]] (the why behind 0.35.1's `validInstall` allowlist, line-wise declines and exclusive-create markers) and indexed the missing [[skill-packs-offered-not-vendored]]. Created [[ideas]] with the `/brain:update` idea (one command for marketplace users to update the plugin and refresh `.brain/`); brainstorming paused on whether it performs the update or only reports. Tag + first GitHub Release for `v0.35.1` first blocked by the permission classifier, then done on the curator's go-ahead: tag on `8a68542`, release notes from `plugin/CHANGELOG.md`.

## [2026-11-23] session | bundle-drift red again → brain-all 0.15.1
Doctor #21 flagged `bundle-drift` red since 2026-11-16: the catalog dropped `airwallex-dev` and `sap-fiori-mcp-server` and added `sap-ux-fiori-tools` and `theme-examples`. Regenerated `brain-all` to 315/315 from the live catalog, bumped to 0.15.1 (both manifests + CHANGELOG). The red `selftest` run 42671904007 had all 4 recorded jobs green (the Windows jobs never ran) and cannot be retried; this push re-runs it. Selftest + example lint green locally.

## [2026-11-24] research | /brain:update
Recon filed as [[brain-update-command]]: `claude plugin update` works from a skill (restart still needed), the installed version comes from `claude plugin list --json`, the latest from the refreshed local marketplace.json, and the new cache's `new-brain.js --update` can refresh brains before the restart. Curator picked "A" (do the whole job) and "all brains".

## [2026-11-24] plan | brain-update
Spec [[brain-update]] (feature tier, 9 ACs, target 0.36.0) and workstream [[brain-update-workstream]]. Curator approved the short design ("go ahead"). Includes a red-first router case for the "all brains" → `/brain:home` misfire seen this session. Also released `brain-all-v0.15.1`; GitHub MCP authenticates again.

## [2026-11-24] build | brain-update — AC-1…9
Built `update.js` (+ `update.test.js`), the `update` skill, router rule (red first, incl. the "all brains" misfire fix), docs and 0.36.0. Selftest green. Spec phase set to review.

## [2026-11-24] review | brain-update → 0.36.0 done
Reviewed on Opus (builder Sonnet): all 9 ACs met; [[brain-update-review]]. Fixed in review, test-first: active brains were always skipped (hook-written `sessions/` counted as uncommitted work) → only the files the refresh overwrites count (ADR [[update-skips-only-rewritten-files]], proposed); 11 dead registry entries collapse into one line and are pruned on `--apply`; "update the brain's index" no longer routes to `update`. Selftest 726.

## [2026-12-04] build | update.js — "templates refresh" line
Cosmetic P2 from [[brain-update-review]]: when only the plugin moved, a brain line read `schema 2.1 → 2.1`; it now reads `templates refresh`. Red-first case in `update.test.js`; selftest green. Not yet released. Main CI "failure" of 2026-11-23 was a cancelled macOS runner (capacity), re-run.

## [2026-12-15] session | bundle-drift red again → brain-all 0.15.2
`bundle-drift` red since 2026-12-07 (issue #4): the catalog dropped `convex`. Regenerated `brain-all` to 314/314 from the live catalog, bumped to 0.15.2 (both manifests + CHANGELOG). The red `selftest` run 47179955240 was infra only — the macOS/Node 22 job was never acquired by a runner; the other 5 jobs passed. Selftest green locally.
