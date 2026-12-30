# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### 2026-12-30

- docs: update to repo-guides 5.13.0 (instructions v10: the pins name the pace the owner may set, `conduct.pace`; no new MUST; new SHOULD `docs.working-preferences`, `conduct.pace`)

### 2026-12-29

- docs: update to repo-guides 5.11.0 (version stamps only; no new MUST, no template hunk applies; new SHOULD `conduct.route-work`)

### 2026-12-26

- docs: update to repo-guides 5.7.1 (version stamps only; `docs.rewrite-compare` and `docs.adapted-source` apply to later changes)
- docs: plain link text for `skill-layout.md` in the reading order, so the read-cost check finds the file
- docs: update to repo-guides 5.6.1 (instructions v9): facts about the host or another repo are found through the host index

### 2026-12-25

- docs: re-pin to repo-guides 5.4.0 (instructions v8): the `conduct.approve-change` pin exempts the in-repo records `conduct.record-now` requires; no new MUST, no hunk skipped

### 2026-12-17

- docs: re-pin to repo-guides 5.2.0 (5.1.2 nest-only, 5.1.3 work-only, 5.2.0 new SHOULDs conduct.sync-on-touch/conduct.backup-ledger — none apply here, no new MUST, no template change)

### 2026-12-16

- docs: re-pin to repo-guides 5.1.1 (5.1.0 new SHOULDs docs.backlog-archive/docs.changelog-window/docs.summary-line; 5.1.1 procedure wording fix): no new MUST, instructions stays v7; threshold: Done/BACKLOG none; changelog-window is due (entries back to 2026-03-04, no releases), not moved — flagged for owner
- docs: `docs.changelog-window` applied — days before 2026-09-17 moved verbatim to [docs/reference/changelog/2026.md](docs/reference/changelog/2026.md); root `## [Unreleased]` now holds 2026-09-23 onward

### 2026-12-11 — docs: re-pin to repo-guides 5.0.0

- docs: re-pin to repo-guides 5.0.0 (instructions v7; 5.0.0 changes only the work profile): CONTEXT gains `VCS: git`. Skipped instructions v7 hunks: H1 (work MUST rules in the precedence line), H2/H3 (`VCS: none` readings)

### 2026-12-10 — docs: adopt repo-guides 4.0.0

- docs: adopt repo-guides 4.0.0, replacing the frozen repo-docs: `CONTEXT.md` gets `Guide: repo-guides 4.0.0`; `AGENTS.md` is the v6 index pinning the conduct and dev MUST rules — its docs-layout, scratch and changelog lines are dropped as covered by the pins and `docs.folder-set`, `docs.filename-lifecycle`, `docs.status-line`, `docs.index-in-progress`, `docs.backlog`, `docs.tmp`, `docs.changelog`; the skill-layout pointer stays as a `## This repo` line linking [skill-layout.md](docs/reference/skill-layout.md), which already held the standard-library-only Python convention; the Chinese `yt-channel-dl` skill is declared as `Overrides: docs.language` citing [ADR 0001](docs/adr/0001-yt-channel-dl-skill-stays-in-chinese.md); no new ADR; `CLAUDE.md` is `@AGENTS.md`.
- docs: `docs/tmp/` is swept at the first session of each month, the repo-guides 4.1.0 default for repos without releases.

### 2026-12-09 — docs: instruction file is AGENTS.md

- Agent instruction file is `AGENTS.md`; `CLAUDE.md` is the single line `@AGENTS.md` (repo-guides `docs.instruction-file`, wensdev T11).
- `wenswiki-notes` reads the vault rules from `~/repos/wenswiki/AGENTS.md`, which wenswiki moved to the same day.

### 2026-11-20 — chore: sweep docs/tmp scratch

- Archived stale `docs/tmp/` scratch (the superseded `using-wens-superpowers` spec-review pair
  from 2026-05-19, `agent-scratch/`, and `claude-scratch/`) into `docs/tmp/archive/2026-11.tar.gz`;
  originals moved to OS trash. The spec review's blockers (Skill-tool auto-chaining, `sed`
  templating, missing timeouts) are moot — `docs/spec/2026-05-19-using-wens-superpowers.md` is
  `Status: Superseded by ../../skills/wens-plan-creator/SKILL.md`, and the shipped
  `dispatch.sh` (c72d4af) already uses `awk` substitution and per-tier timeouts. No open
  BACKLOG item surfaced.

### 2026-11-20 — feat(skills): plan and dispatch skills write the repo-docs layout

- `wens-plan-creator`: the spec goes to `docs/spec/YYYY-MM-DD-<kebab-title>.md` and the plan to
  `docs/plan/YYYY-MM-DD-<kebab-title>.md` (shared title, no `-design`/`-plan` suffix), each with
  `Status:` on line 2 (`Draft` → `Approved` when the review loop passes; plan `Approved`) and a
  row in the folder `README.md`. Previously `docs/superpowers/{specs,plans}/`.
- `dispatch.sh` (identical copies in `agd-dispatch`, `wens-plan-creator`, `wens-plan-implementer`):
  default prompt/output now go to `docs/tmp/<agent>-scratch/YYYY-MM-DD-<slug>/<ts>-<template>{,.out}.md`
  instead of flat `docs/tmp/<ts>-…` files. New `--agent <name>` (default `claude`) and
  `--slug <slug>` (default the template name). `--prompt`/`--out` still override.
- All three skills now tell users to gitignore only `docs/tmp/*-scratch/`, not all of `docs/tmp/`.

### 2026-11-20 — docs: adopt the repo-docs layout

- New `CONTEXT.md` (`Profile: dev`), `docs/reference/glossary.md`, `docs/reference/skill-layout.md`
  (skill structure and list, moved out of `CLAUDE.md`), and `README.md` indexes for
  `docs/{reference,adr,spec,plan,debug,audit,memo}/`.
- Moved `docs/superpowers/specs/*-design.md` → `docs/spec/` (dropping `-design` so specs pair with
  plans by name) and `docs/superpowers/plans/*`, `docs/plans/*` → `docs/plan/`; every record now
  has `Status:` on line 2 (dates from the landing commits). Path citations in this changelog and
  inside the moved records repaired.
- `docs/plan/BACKLOG.md` with two re-verified open items from scratch notes: 11 `wens-tutor`
  corpus tests with hard-coded counts fail; plain-text `答案：X` paragraphs cannot be hidden.
- ADR 0001: `skills/yt-channel-dl/SKILL.md` stays in Chinese. ADR 0002: skill-local docs
  (`skills/wens-tutor/CONTEXT.md`, `docs/adr/`) stay in the skill; added
  `skills/wens-tutor/docs/adr/README.md` status table.
- `CLAUDE.md` and `.github/copilot-instructions.md` cut to conduct plus a `CONTEXT.md` pointer
  (dropped stale `dev-prompt`/`push-update`/`.skill` bundle text); `README.md` links the docs.
- `.gitignore`: `docs/tmp/` → `docs/tmp/*-scratch/`.

### 2026-10-02 — fix(wens-tutor): highlights inside folded answer callouts no longer shift 7 chars early

- `render.js`: the first paragraph of an Obsidian callout shared `data-line` with the callout `<div>`,
  so selection offsets (relative to the `<p>`) were applied to the callout (which also holds the
  reveal button, title and newline). The paragraph is no longer stamped, keeping `data-line` unique.
- Existing annotations saved with the old offsets re-anchor via the text fallback on reload.

### 2026-10-01 — fix(wens-tutor): image embeds fall back to the note's `assets/` folder

- `reader.js` `wireEmbeds()` retries `![[file]]` under `<note dir>/assets/` when the sibling
  path 404s, before showing 〔圖片遺失〕; the jump-wait now resolves after the final attempt.
- ADR 0015 updated to record the fallback.

### 2026-09-23 — fix(wens-tutor): render `<small>`/`<br>` and hide Obsidian answer callouts

- `render.js` keeps `html: false` but allows a whitelist of attribute-free tags
  (`small br sub sup kbd mark u`). The TOC strips them from heading labels
- `> [!type]-/+ title` blockquotes render as `div.callout` (title + content, coloured by type).
  Foldable callouts join the existing answer/explanation hide toggle as whole blocks, title
  included: `-` starts hidden, `+` starts shown. State persists in `reveal:<file>`. Before this,
  the answer paragraph got a button, but its plain text stayed visible
- "Hide all" now saves the empty state instead of deleting the key, so `+` callouts stay hidden.
  Jumping to an annotation, lookup hit, or wikilink inside a hidden block reveals it
- Verified on the real root: 131/145 callouts in 題庫 科目1/3 start hidden; reveal persists across
  reload; show/hide-all works; 11 table `<br>` render in AI應用規劃師/筆記.md

### 2026-09-23 — fix(wens-tutor): wikilinks follow live Markdown; serve survives near-duplicate files

- Wikilinks `[[#標題]]` now jump to the heading on screen, found by exact text match, the same
  way Obsidian resolves them. Before, they used the catalogue's line numbers, which only get
  parsed when the server starts, so after an edit they pointed at old lines
- `/api/file` now parses the file's Sections fresh on every request, so the TOC stays aligned
  with `/raw`
- Fixed `serve` crashing with `UNIQUE constraint failed: file.fid`: a new near-copy of an
  existing file was treated as that file renamed and took its fid. A known relpath that
  still exists on disk no longer counts as a rename source
- Material scanning now skips `docs/tmp/` (agent scratch space)
- `parse_sections` now ignores `#` lines inside ``` / ~~~ code fences (機器學習/筆記.md: 190 → 158
  Sections, the same count markdown-it produces)
- Verified on the real Materials Root: `serve` starts, and all 5 links to `#降維技術補充：SVD 與 LDA`
  land on the heading at line 431. 11 `tests/` failures already existed before this change
  (hard-coded corpus counts that went stale) and are unrelated

Older days (before 2026-09-17): [docs/reference/changelog/2026.md](docs/reference/changelog/2026.md).
