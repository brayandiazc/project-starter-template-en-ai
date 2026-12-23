# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

This is the CHANGELOG of the template repo [brayandiazc/project-starter-template-en-ai](https://github.com/brayandiazc/project-starter-template-en-ai).
It is reset when you instantiate: your project inherits the template's
tooling, not its life (see `TEMPLATE-USAGE.md`).

## [Unreleased]

## [2.4.0] - 2026-12-23

### Fixed

- **`/instantiate` offered to keep a permission that no longer exists.** It asked about
  the `ask:[Bash]` in `settings.json`, removed in 2.0.0. Now it describes what is there
  and recommends keeping it.

### Changed

- **The agent asks before making changes.** `settings.json` sets the `default` mode:
  without it, recent Claude Code versions start in `auto`, which does not consult you.
  `docs/conventions/ai-agents.md` explains where and how to turn it off.

## [2.3.3] - 2026-12-23

### Fixed

- **The agent works only with this repository.** When instantiating, it could go to the
  person's other repositories and bring back their brand, legal texts and stack. Now
  `AGENTS.md` and `/instantiate` forbid it, and the skill leaves legal, design and
  anything undecided as a pending base instead of settling it.

## [2.3.2] - 2026-12-21

### Fixed

Five bugs that were fixed in the template this one split from, and were still here.
All with tests, except the backup, tested by hand with fake commands.

- **`git-guardrails.sh` could be bypassed with a `;` without spaces.** `git status;git
commit` on `main` went through unblocked: shlex kept the `;` glued to the word. The
  line is now split on `;` outside quotes.
- **`check-release.sh` approved a PR to `main` with unversioned work** if
  `## [Unreleased]` was over ~64 KB: `printf | grep -q` with `pipefail` gets SIGPIPE and
  the condition turns false. Same pattern in `check-changelog.sh`. Now, herestrings.
- **A release that failed halfway was never retried.** `gh release create` creates the
  tag and then validates the notes (cap: 125,000 characters). With the tag in place,
  `release.yml` and `check-release.sh` took the version as published. Now they ask
  about the release, and long notes are trimmed with a link to the CHANGELOG.
- **The test suite could write to the real repository** when pushing from a worktree
  (git passes `GIT_DIR` to the pre-push), and failed with `tag.gpgsign` enabled in the
  git config of whoever ran it. Git's variables are cleared and its own config is used.
- **`backup-db.sh` uploaded dumps unencrypted**, although `SECURITY.md` promises
  encrypted backups; it now encrypts them with `age` (new variable `AGE_RECIPIENT`).
  Also, the cleanup deleted **one** old backup per night if `aws` read standard input,
  and an empty dump was uploaded as if it were a backup.

## [2.3.1] - 2026-09-22

### Fixed

- **`check-design-tokens.sh` did not look at `design/`, the only place in the template
  with views.** `design/` was not in `DIRS` and the root is only walked one level deep,
  so in this repository the check came out **green saying "found no views or styles to
  check"** without opening a single file. The swatch gallery that teaches the rule was
  the only one that did not have to follow it. Turning it on surfaced two more defects
  in the check itself, both fixed:
  - **`//` comments inside a `<script>` were not stripped** in markup files, only in
    `.js`/`.css`. Documenting the rule violated it.
  - **A function of your own named `rgb()` counted as a color.** A CSS color always
    opens with a number, a sign or `from`; `rgb(color)` opens with an identifier.

  Five new tests cover the three cases and the pair that must not change.

### Changed

- **`TEMPLATE-USAGE.md` states the template's maintenance status.** A repository with
  recent commits reads as active even when it is not, and that is a promise nobody made.

## [2.3.0] - 2026-09-07

### Added

- **`check-labels.sh` — that the labels in `LABELS.md` actually exist in the
  repository.** `LABELS.md` is the single source and `setup-labels.sh` creates them from
  its tables, but creating them is a **manual** step, once per repository, and nothing
  checked that it had been done. All five repos in this family had only GitHub's default
  labels: not one of the eleven declared ones existed.

  This is not cosmetic. `dependabot.yml` declares `sin-changelog` on its PRs so the
  changelog job lets them through — without the label created, Dependabot cannot apply
  it, the gate takes them down anyway, and **the fix looks done because the file says the
  right thing**. The manual escape hatch did not work either: you cannot put a label that
  does not exist on a PR.

### Fixed

- **`template-update-check.yml` blew up with a cryptic `git clone`** when the origin
  repository no longer resolved. A repo gets renamed and the `repo=` in
  `.template-origin` stays behind: GitHub redirects for a while, but once somebody claims
  the old name it stops resolving. It now warns that it may have been renamed and says
  which file to touch.

## [2.2.0] - 2026-09-07

### Fixed

- **Dependabot could not pass the CHANGELOG gate.** The `changelog` job requires an entry
  from every PR that touches the project; the bot touches the manifest and the lockfile,
  does not write changelogs and cannot learn to. Its PRs died with the build and the scans
  green. The exception was already designed —the `sin-changelog` label— nothing was just
  applying it: now they are born with it.
- **The escape hatch only worked when applied before opening the PR.** `PR_LABELS` comes
  from the event payload, so adding `sin-changelog` by hand triggered nothing and a re-run
  replayed the old payload, without the label — exactly backwards from when you find out
  you need it. `quality.yml` now listens for `labeled` and `unlabeled`. It costs a run per
  label change; an emergency exit unusable in the emergency costs more.

### Changed

- **Dependabot PRs come grouped**, one with every bump instead of one per package. Merging
  N separate bumps in a chain leaves a lockfile nobody ever built: git does not flag a
  conflict —each bump touches a different spot in the file— and CI does not see it either,
  because each PR is built on its own branch and never on the result of merging them all.
  The price, written next to it in `dependabot.yml`: if one bump in the group breaks, the
  whole group is blocked.

## [2.1.0] - 2026-09-07

### Added

- **`check-git-flow.sh` — that `develop` exists on the remote.** `CONTRIBUTING.md`
  requires every working branch to be born from `develop` and `AGENTS.md` repeats it;
  nothing checked it. A `develop` that only exists locally satisfies the rule when you
  branch and breaks it when you open the PR: `gh pr create --base develop` fails with
  "Base ref must be a branch", and the obvious way out of that error — opening it against
  `main` — is exactly what the convention forbids. The failure landed late and its
  apparent fix broke the flow.
- **`check-workflow-identity.sh` — that no workflow claims to be another repository.**
  Template-repo-only workflows are gated with `if: github.repository == 'user/repo'`.
  When one is copied between repositories that condition travels along as is, and then
  the job does not fail: it **skips**. In a PR's checks list a grey "skipping" reads
  almost like a green, so a check can go months without running once. It only has an
  opinion in the template repo: in an instance, the condition names the template on
  purpose.

  The two are the same criterion said twice: **a rule that only lives in prose does not
  hold**, and a check that does not run is worse than one that fails, because the failing
  one tells you. The test bench goes from 280 to 292 cases.

## [2.0.0] - 2026-09-07

### Added

- **`design/` — visual identity with semantic tokens**, plus `DESIGN.md` at the root
  (generated from `design/tokens.css`, never by hand) so any AI agent can read the design
  system. **Framework-agnostic on purpose**: the tokens are standard CSS custom
  properties and the hook into a specific library lives in a single block marked as an
  adapter, which you replace. Design can be built however you like.
  With them come `docs/architecture/screens.md` (view map), the `designer` subagent and
  the `/identity` and `/prototype` skills.
- **`spec-guardrails.sh`**: with no spec in `specs/` —or with a half-filled
  `proposal.md`— you cannot edit code on `feat/*` or `fix/*`. With it, `specs/` stops
  being a recommendation.
- **Seven new checks**, because a rule that is only kept by reading is not kept:
  `check-changelog`, `check-design-tokens`, `check-hooks-enabled`, `check-instructions`,
  `check-project-tests`, `check-release` and `design-md.sh`. The test bench goes from
  zero to 280 cases.
- **`.githooks/pre-commit` and `pre-push`**: the same checks as CI, before pushing.
  Locally they are free; in Actions, they are minutes.
- **`docs/conventions/workflow.md`** — the full work cycle, from spec to release. It does
  not say what to build nor with what: that belongs to the project.

### Changed

- **`architecture/` answers what the project builds; `conventions/`, how the work is
  done.** The pairs that were always filled in and pruned together got merged.

  **If you are updating a project that already used an earlier version, this table is
  what has to be applied by hand.** A renamed document is not replaced: **it is
  duplicated**. Both stay —yours with content and the new one empty—, both are valid
  markdown, the links resolve and no check detects it.

  | Before                                  | Now                            | What to do with your content                                                                                                                            |
  | --------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `docs/architecture/design.md`           | `docs/architecture/screens.md` | Migrate the screen map and delete the old one. `design.md` is now reserved for each spec's **technical** design (`specs/*/design.md`)                   |
  | `docs/conventions/design-system.md`     | `docs/conventions/ui.md`       | Merge: `ui.md` gathers design system, brand and layouts                                                                                                 |
  | `docs/conventions/branding.md`          | `docs/conventions/ui.md`       | Same                                                                                                                                                    |
  | `docs/conventions/views-and-layouts.md` | `docs/conventions/ui.md`       | Same                                                                                                                                                    |
  | `docs/conventions/authentication.md`    | `docs/architecture/auth.md`    | Move the cross-cutting rules into `auth.md`'s "Rules" section and delete the old one. The pair was filled in and pruned together — the same table twice |
  | `docs/README.md`                        | `AGENTS.md`                    | It was a second copy of the documentation map, and the two drifted apart                                                                                |
  | `docs/glossary.md`                      | —                              | Removed (orphan). If yours has content, move it to `docs/product/business-model.md`                                                                     |
  | `.claude/skills/refactor/`              | —                              | Removed: it duplicated the `/simplify` builtin. If your copy has its own rules, move them to `docs/conventions/`                                        |
  | `.claude/agents/explorer.md`            | —                              | Removed: it duplicated the built-in `Explore` agent                                                                                                     |
  | `.claude/agents/code-reviewer.md`       | —                              | Removed: it duplicated the built-in `/code-review` skill                                                                                                |
  | `.github/labeler.yml`                   | —                              | Removed: orphan configuration; no workflow read it                                                                                                      |

- **`docs/architecture/stack.md` is the single source of the stack**, with the why behind
  each choice in `docs/decisions/`. The conventions no longer point at any catalog: this
  template **documents the decisions of whoever uses it, it does not propose stacks**.
- **The two principles of working with AI** —verify > recall; fewer unreviewed decisions
  = less risk— move to `conventions/ai-agents.md`, which is what they are about.
- **`AGENTS.md` is the single documentation index.** `docs/README.md` was a second copy
  of the same map, and the two drifted apart.
- **Every subagent declares its model**, and the template leaves them all on `inherit`:
  the allocation depends on your plan, not on this template. The criterion for going up
  or down —"does the error get caught on its own?"— is in `conventions/ai-agents.md`.
- **The service variables in `.env.example` go by category, not by provider**
  (`PAYMENTS_API_KEY`, `STORAGE_*`, `ERROR_TRACKING_DSN`…), and `scripts/backup-db.sh`
  speaks generic S3 instead of naming a provider.

### Deprecated

### Removed

- The `explorer` and `code-reviewer` subagents and the `/refactor` skill: they
  **duplicated functionality Claude Code ships out of the box** (`Explore`,
  `/code-review`, `/simplify`), in poorer versions.
- `docs/glossary.md` (orphan: nothing referenced it) and `.github/labeler.yml`
  (82 lines of configuration for an auto-labeling workflow that never existed — no
  workflow read it).
- `.github/FUNDING.yml`, `.github/CODEOWNERS.example` and the `support_question` and
  `documentation_request` issue templates. Bug, feature and task remain.

### Fixed

- **Two `quality.yml` steps carried no `!cancelled()`** and hid the ones after them when
  they failed: the point of the single job is to see every problem at once.
- **`check-design-tokens.sh` could only read one framework.** It now detects the
  **notation** —hyphenated utility, preprocessor variable, custom property— instead of a
  library, so a project that does not use the template's stops passing green without a
  single one of its violations being looked at. And it does not swallow the system's own
  tokens: `--neutral` is a role, not a color.

### Security

## v1.4.0 and earlier

The history up to `v1.4.0` lives in the repository's [release notes](https://github.com/brayandiazc/project-starter-template-en-ai/releases).
It is not reconstructed here: making it up would be worse than not having it.

<!--
Version comparison links:
[Unreleased]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.4.0...HEAD
[2.4.0]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.3.3...v2.4.0
[2.3.3]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/brayandiazc/project-starter-template-en-ai/compare/v1.4.0...v2.0.0
-->
