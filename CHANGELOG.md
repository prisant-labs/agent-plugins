# Changelog

Changes to the prisant-labs marketplace catalog: which plugins are listed, and what version each entry is pinned to.

This tracks the *catalog*, not the plugins. Each plugin keeps its own changelog in its own repository.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## 2027-01-01

### Changed

- Repinned `prisant-powertools` to `v0.20.0`. The documentation map that its docs skills read moves to `docs/internal/docs-map.md`, and a mistake in it is now reported and not ignored. Existing maps keep working in the old place. A new guide shows how to write, check and move one.

## 2026-12-27

### Changed

- Repinned `prisant-powertools` to `v0.19.2`. `/plab-wrap-session` 1.14.0 starts only when you ask for a wrap, and its instructions are short enough to survive a long session. `/plab-continue-session` 1.8.1 resumes correctly after a branch is merged and deleted. `/plab-usage-audit` 1.1.2 prices the current models.

## 2026-12-25

### Changed

- Repinned `nonfiction-studio` to `v0.9.1`. The plugin no longer carries a quality tier, because agent-skills-toolkit is retiring its tiers. CI still runs the same checks, and its skills and agents behave as they did in `v0.9.0`. The license now names Prisant Labs as the copyright holder.
- Repinned `prisant-powertools` to `v0.19.1`. The plugin no longer carries a quality tier, because agent-skills-toolkit is retiring its tiers. CI still checks it against that toolkit's core rules and three house rules. All 18 skills behave as they did in `v0.19.0`.

## 2026-12-24

### Changed

- Repinned `prisant-powertools` to `v0.19.0`. `/plab-init-project` 1.4.0 asks its questions first, writes finished files, and shows every change to an existing file before making it. A repository that an earlier version set up may have a `CLAUDE.md` that does not load `AGENTS.md`, and a run with `--dry-run` reports it. The `--no-onboard` option and the `code-python` and `code-node` types are removed. `/plab-docs-refresh` 1.1.0 also finds a code block that never closes.

## 2026-12-16

### Changed

- Repinned `prisant-powertools` to `v0.18.0`. Three new skills plan, write and refresh a repository's documentation: `/plab-docs-plan`, `/plab-docs-write` and `/plab-docs-refresh`. `/plab-ship` 1.3.0 fixes two cases in which its screen missed a credential. `/plab-guide` 2.3.0 no longer renders PDFs with Microsoft Edge, and needs Chrome or Chromium. The entry's description names the documentation skills and now ends `Released 2026-12-16.`

## 2026-12-12

### Changed

- Repinned `prisant-powertools` to `v0.17.0`. `/plab-ship` 1.2.0 can release through a repository that releases on merge, deciding per branch whether to bump the version and leaving the tag and the GitHub Release to the workflow; in a repository that has not opted in, it works as before. The entry's description now ends `Released 2026-12-12.`

## 2026-12-12

### Changed

- Repinned `nonfiction-studio` to `v0.9.0`. Authors get a pre-publication checklist that reports the AI-use disclosure, the permissions log, the sensitivity review and the final pass, and records their sign-offs only on a yes to each one. An evidence entry can now say who set its risk.
- Repinned `nonfiction-studio` to `v0.8.0`. Authors can now mark how risky each claim is and let routine gaps warn instead of block, keep a log of material that may need a rights holder's permission, and type their sign-offs so that only a final-pass sign-off makes a chapter final. The AI-use log no longer counts writes that never happened.
- Repinned `nonfiction-studio` to `v0.7.0`. Authors can now see a measured record of who wrote each paragraph, keep a ledger of the promises the book makes its reader and check that each is paid, and open the book board, the promise map and the provenance record as pages in a browser.

## 2026-12-11

### Changed

- Repinned `nonfiction-studio` to `v0.6.0`. Authors can now draft the AI-use disclosure that Amazon KDP asks for from the book's own AI-use log, confirming every category before anything is written.

## 2026-12-09

### Changed

- Repinned `nonfiction-studio` to `v0.5.0`. Authors can now run a deep chapter check that adds a voice review and a continuity review, and every skill now waits for its agent to finish before it reads the agent's output.

## 2026-12-07

### Changed

- Repinned `nonfiction-studio` to `v0.4.0`. Authors can now ask for a developmental read of the whole book, in chapter order, that reports how the book reads without editing any chapter.
- Repinned `nonfiction-studio` to `v0.3.1`. When an author asks the drafting partner for a formatted citation, it now points to the skill that builds endnotes and a bibliography, instead of to a citation agent that was never shipped.

## 2026-12-04

### Changed

- Repinned `nonfiction-studio` to `v0.3.0`. A check of one chapter now reads the whole book, so it warns when that chapter capitalizes a name differently from another chapter. The progress board and status line draw small bars and symbols, with an `--ascii` mode. Two new guides cover starting a new book and adopting an existing one.
- Repinned `prisant-powertools` to `v0.16.0`. A session resumed with `plab-continue-session` now titles itself in the Claude desktop app from the work it takes up, and a resumed session's log records whether the plan it resumed was followed. The entry's description now ends `Released 2026-12-04.`

## 2026-11-30

### Changed

- Repinned `nonfiction-studio` to `v0.2.4`. The quality gate warns when a claim's source record is missing, a corrected source reopens its claims once instead of at every session, and an author can name a cached claim for a re-check.

## 2026-11-25

### Changed

- Repinned `prisant-powertools` to `v0.15.1`. Its listings now end their description with the release date; no skill changed. The entry's `Released 2026-11-25.` line is unchanged, because v0.15.1 was released the same day.
- Repinned `prisant-powertools` to `v0.15.0`. The Codex plugin page now shows a website, a developer, descriptions and suggested prompts; no skill changed.
- The `prisant-powertools` entry gains `"category": "development"` and a link to the Prisant Labs organization in its author.
- The `prisant-powertools` entry's description ends with `Released 2026-11-25.`, the date of v0.15.0, because no plugin manifest field carries a release date. Restamp it at each repin.

## 2026-11-24

### Changed

- Repinned `nonfiction-studio` to `v0.2.3`. `ns-gate --chapter` naming a chapter that does not exist now stops with an error instead of reporting a pass.

## 2026-11-17

### Changed

- Repinned `nonfiction-studio` to `v0.2.2`. A chapter with no claim markers is now reported as unmarked instead of 100 percent covered, and `nfs-fact-check` no longer halts on a chapter with open claims.
- Repinned `prisant-powertools` to `v0.14.1`. `/plab-ship` no longer stops a merge because the branch edited a document that also holds an open decision. It stops only when the branch changes that decision's own entry.

## 2026-11-12

### Changed

- Repinned `prisant-powertools` to `v0.14.0`. Session logs now record which session wrote them, resuming asks which session to continue when several left handoffs, and every wrap ends with a summary in the conversation. `plab-org-profile-readme`, a manual-only skill that keeps an organization's profile README current, ships for the first time, which makes fifteen skills, eight of them manual-only.

## 2026-11-06

### Changed

- Repinned `prisant-powertools` to `v0.13.0`. It adds `plab-ship`, a manual-only skill that documents, verifies, screens and merges finished branches in one pass, with an optional release, and opens its report in plain English. No existing skill changed.

## 2026-11-03

### Changed

- Repinned `prisant-powertools` to `v0.12.0`. `plab-wrap-session` now writes its session log before it asks any hygiene question, then asks every proposal in one numbered batch and amends the log with the answers. `plab-continue-session` no longer reports a pull request merged during a wrap as new work. `plab-usage-audit` dates its recommendation ids, `plab-project-pulse --week` ranks work by readiness for a long autonomous run, and `plab-current-status` reports each open pull request's CI state. No skill was added or removed. Update with `claude plugin marketplace update prisant-labs` and `claude plugin update prisant-powertools@prisant-labs`, or in Codex with `codex plugin marketplace upgrade prisant-labs`.

## 2026-10-30

### Changed

- Repinned `prisant-powertools` to `v0.11.1`, a patch release of fixes. `plab-wrap-session` and `plab-continue-session` list the newest tags correctly again; from v0.10.0 on they had sorted tags as text and left out every two-digit minor version. `plab-release-plan` now names a release plan's final status `complete`, the word the schema accepts. No skill was added or removed. Update with `claude plugin marketplace update prisant-labs` and `claude plugin update prisant-powertools@prisant-labs`, or in Codex with `codex plugin marketplace upgrade prisant-labs`.
- Repinned `prisant-powertools` to `v0.11.0`. The release adds two manual-only skills: `plab-usage-audit` audits a week of your own Claude Code usage, and `plab-project-pulse` rolls every repository you keep into one weekly pulse. It also fixes the defects a 2026-08-29 audit found in `plab-guide`, `plab-init-project` and `plab-spec`, and makes the six manual-only skills manual-only in Codex as well as in Claude Code. The entry's description now names the two new skills. Update with `claude plugin marketplace update prisant-labs` and `claude plugin update prisant-powertools@prisant-labs`, or in Codex with `codex plugin marketplace upgrade prisant-labs`.
- Repinned `prisant-powertools` to `v0.10.1`. The release is metadata only: the plugin's own manifests now credit Prisant Labs, and its Codex manifest names it Prisant Power Tools. No skill changed. Update with `claude plugin marketplace update prisant-labs` and `claude plugin update prisant-powertools@prisant-labs`, or in Codex with `codex plugin marketplace upgrade prisant-labs`.
- Gave the `prisant-powertools` entry a `displayName` of "Prisant Power Tools" and an `author` of "Prisant Labs". Before this, plugin listings showed the name derived from the `prisant-powertools` key ("Prisant powertools") and credited the plugin's own manifest author ("JP"). Entry display fields override the plugin's `plugin.json`, and they are the only fields a listing can show before install, because the entry's source is a git URL. No reinstall is needed; `claude plugin marketplace update prisant-labs` picks the change up.

## 2026-10-28

### Changed

- Repinned `prisant-powertools` to `v0.10.0`. The release adds `plab-current-status`, a manual-only skill that writes a dated, ranked status snapshot of a repository, and adds `--answered-since` to `plab-resolve-open-items`'s backlog sweep. Update with `claude plugin marketplace update prisant-labs` and `claude plugin update prisant-powertools@prisant-labs`, or in Codex with `codex plugin marketplace upgrade prisant-labs`.

## 2026-10-19

### Changed

- Renamed the `prisant-utilities` entry to `prisant-powertools` and pinned it to `v0.9.0`, following the plugin's own rename. Its repository moved to `prisant-labs/prisant-powertools`, and GitHub redirects the old URL. An existing install moves by installing the new key and uninstalling the old one: `/plugin install prisant-powertools@prisant-labs`, then `/plugin uninstall prisant-utilities@prisant-labs`. In Codex, run `codex plugin add prisant-powertools@prisant-labs`, then `codex plugin remove prisant-utilities@prisant-labs`. No change to how the marketplace is added.

## 2026-10-16

### Changed

- Repinned `nonfiction-studio` from `v0.2.0` to `v0.2.1`. Every earlier release shipped a Stop hook that sent Claude back to work at the end of each turn, up to nine times in a row; 0.2.1 removes it. The release needs no migration. Existing installs update with `/plugin update nonfiction-studio@prisant-labs`. No change to how the marketplace is added.

## 2026-10-13

### Changed

- Repinned `nonfiction-studio` from `v0.1.1` to `v0.2.0`. The release adds `nfs-adopt`, which adopts a manuscript you already have without changing your files. It also moves each book's records from the hidden `.studio/` folder to a visible `_nonfiction-studio/` folder. That move is a breaking change for a book created by 0.1.x: after updating, run `/nonfiction-studio:nfs-doctor migrate` once in that book. Existing installs update with `/plugin update nonfiction-studio@prisant-labs`. No change to how the marketplace is added.

## 2026-09-25

### Changed

- Repinned `nonfiction-studio` from `v0.1.0` to `v0.1.1`. On a marketplace install, the CLI-backed skills (quick-scan, tour, check-chapter, doctor, fact-check, new-book, build-apparatus, status-dashboard) could not find their own command-line tools; 0.1.1 fixes that. Existing installs update with `/plugin update nonfiction-studio@prisant-labs`. No change to how the marketplace is added.

## 2026-09-24

### Changed

- Pinned `nonfiction-studio` to `v0.1.0`, its first release. Its repository is now public, so the entry installs: `/plugin install nonfiction-studio@prisant-labs`. The entry gains `version`, `homepage`, and `license` fields to match the other listing.
- The marketplace owner is named in full, Jonathan Prisant.

## 2026-08-28 (later)

### Changed

- Repinned `prisant-utilities` from `v0.5.0` to `v0.5.1`. Tracked specs no longer cite gitignored working notes, and a machine path containing the maintainer's username was removed from a published spec. No change to how the marketplace is added or how the plugin is installed.

## 2026-08-28

### Changed

- Repinned `prisant-utilities` from `v0.4.3` to `v0.5.0`. `plab-spec` and `plab-release-plan` are now auto-discoverable rather than explicit-invocation only, and release-plan folders are named by sequence and theme rather than by version. No change to how the marketplace is added or how the plugin is installed.

## 2026-08-26

### Changed

- **Marketplace renamed from `agent-plugins` to `prisant-labs`.** The manifest registered itself
  after its repository, while the sibling `product-on-purpose` marketplace in an identically-named
  repository registers after its organisation. A marketplace is keyed by its manifest name, so the
  two displayed inconsistently and this one's install target read `@agent-plugins`.

  The repository slug is unchanged, so `/plugin marketplace add prisant-labs/agent-plugins` still
  reads the same. Only the install target moves, to `/plugin install <plugin>@prisant-labs`.

  **This is an identity change, not a display change.** An install registered under the old name
  must be removed and reinstalled; it does not migrate on update.

- Repinned `prisant-utilities` from `v0.4.2` to `v0.4.3`, which carries the matching install-line
  corrections across its README and eight skill usage docs, plus a new `docs/status-skills.md`.

## 2026-08-25 (CI only)

### Changed

- Repinned `prisant-utilities` from `v0.4.1` to `v0.4.2`. CI moved its SARIF upload to
  codeql-action v4; the v3 action targets Node 20 and its line deprecates in December 2026. No skill
  or plugin surface change, so nothing about installing or using the plugin differs.

## 2026-08-25 (later)

### Changed

- Repinned `prisant-utilities` from `v0.4.0` to `v0.4.1`. Session-log body prose is no longer
  hard-wrapped, which matters most for the continuation prompt: it is meant to be pasted into a chat
  box, and hard wraps arrived ragged. It also restores grep, since a search for any phrase longer
  than the wrap width had been failing silently.

## 2026-08-25

### Changed

- Repinned `prisant-utilities` from `v0.3.0` to `v0.4.0`, the "gates that cannot fail open" release.
  Both `plab-wrap-session` self-check detectors are now committed, canary-verified scripts that
  report clean, findings, or broken, and refuse to report clean when they cannot prove they still
  work. The path-citation gate also stopped flagging prose: measured on a real log it went from 6
  false positives out of 7 flags to 2 out of 4.
- Also in this pin: the session-log format gained a `(blocked since YYYY-MM-DD)` contract on Waiting
  on You items with carry-forward across wraps, same-arc log supersession, and capture-lite
  consumption. `plab-wrap-session` 1.6.0, `plab-continue-session` 1.4.0.

## 2026-08-24

### Changed

- Repinned `prisant-utilities` from `v0.2.0` to `v0.3.0`. Three skills migrated in from a private
  library and are now installable: `plab-spec` 1.2.1 writes a feature specification with numbered
  acceptance criteria each cited to a source, `plab-release-plan` 1.3.0 scopes a release and gates
  the tag on hygiene checks plus a doc-update checklist, and `plab-init-project` 1.3.0 scaffolds
  agent infrastructure into a repository. Five skills becomes eight.
- All three ship with `disable-model-invocation: true`, so they never fire on their own. Type
  `/plab-spec`, `/plab-release-plan` or `/plab-init-project`. Their trigger phrases ("spec", "init",
  "set up project", "plan the release") are ordinary words in conversation about a repository, and
  all three write files into one.
- The catalog description for the entry now covers specification and release planning, which the
  previous four-area wording did not.

## 2026-08-18

### Fixed

- Plugin `source` entries and the README install command switched from the GitHub `owner/repo` shorthand to explicit HTTPS git URLs. The shorthand form clones over SSH by default, which fails with "Permission denied (publickey)" on any machine without an SSH key registered for GitHub, even though every repo listed here is public. HTTPS needs no key.

### Changed

- Repinned `prisant-utilities` from `v0.1.2` to `v0.2.0`. Session logs can now be archived by month:
  `/plab-wrap-session --organize` files logs from closed months into `YYYY-MM/` subfolders, keeping the
  current and previous month flat. Nothing moves without confirmation and nothing is ever deleted.
  Deep and final wraps also raise it on their own, so the command does not have to be remembered.
  `/plab-continue-session` reads the flat store and the month folders as one set ordered by filename,
  so resuming is unaffected before, during, or after archiving. Skills: `plab-wrap-session` 1.5.0 and
  `plab-continue-session` 1.3.0. Both ship together because the reader has to understand month folders
  before anything is filed into one. No format change: existing logs need no migration. Existing
  installs pick this up on `/plugin update`.
- Repinned `prisant-utilities` from `v0.1.1` to `v0.1.2`. A correctness release for the session pair:
  `plab-wrap-session` 1.4.1 and `plab-continue-session` 1.2.1. Both skills had listed status questions
  ("what did we do?", "where were we?") among their activation triggers, so asking for an answer could
  get you a procedure instead of an answer. Both now decline those and respond directly. Quick-mode and
  blocked-mode wraps also stop emitting session logs that the wrap skill's own self-check rejects. No
  format change: logs written by the previous versions read and parse identically, so nothing already
  written needs migrating. Existing installs pick this up on `/plugin update`.

## 2026-08-17

### Changed

- Repinned `prisant-utilities` from `v0.1.0` to `v0.1.1`.

### Added

- **`prisant-utilities`**, pinned to `v0.1.0`. Five agent skills for session continuity, structured analysis, guide authoring, and cross-LLM peer review, carrying the `plab-` prefix. Source is `github: prisant-labs/prisant-utilities` at the tag, not `main`, so consumers track releases rather than unreleased work.
- README row for the new entry.

## 2026-08-07

### Added

- Initial catalog with `nonfiction-studio`.
