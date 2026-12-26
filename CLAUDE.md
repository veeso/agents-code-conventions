# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a monorepo of **Claude Code skills** that enforce language-specific coding conventions. Each subdirectory is an independent skill package with its own README, LICENSE, and installation instructions. There is no build system, no test suite, and no application code — only skill definitions and supporting files.

## Repository Structure

| Directory                  | Skill(s)                                     | Language/Target                                |
| -------------------------- | -------------------------------------------- | ---------------------------------------------- |
| `rust-conventions/`        | `rust-conventions`, `fetch-rust-conventions` | Rust `.rs` files                               |
| `gleam-conventions/`       | `gleam-conventions`                          | Gleam `.gleam` files                           |
| `cargo-toml-conventions/`  | `cargo-toml-conventions`                     | `Cargo.toml` files                             |
| `js-conventions/`          | `js-conventions`                             | JavaScript `.js`, `.mjs`, `.cjs`, `.jsx` files |
| `ts-conventions/`          | `ts-conventions`                             | TypeScript `.ts`, `.tsx` files                 |
| `md-conventions/`          | `md-conventions`                             | Markdown `.md` files                           |
| `zizmor-conventions/`      | `zizmor-conventions`                         | GitHub Actions workflows / `action.yml`        |
| `pr-conventions/`          | `pr-conventions`                             | Pull requests (`gh pr create`)                 |
| `issue-conventions/`       | `issue-conventions`                          | Issues (`gh issue create`)                     |
| `conventional-commits/`    | `conventional-commits`                       | Git commits (`git commit`)                     |
| `adversarial-review/`      | `adversarial-review`                         | Adversarial review of changes / PRs            |
| `plan-implementation/`     | `plan-implementation`                        | Implementation plans (superpowers-based)       |
| `rebase/`                  | `rebase`                                     | Rebases and conflict resolution (`git rebase`) |
| `structuring-mobile-apps/` | `structuring-mobile-apps`                    | Native iOS and Android app architecture        |

## How Skills Work

Each skill lives in a `<name>/<name>/SKILL.md` directory structure. The `SKILL.md` frontmatter (`name`, `description`) controls when Claude Code activates it. Skills reference guideline text files that contain the actual rules.

## Key Files

- **`rust-conventions/rust-conventions/rust-guidelines.txt`** — ~100-line generated digest of Microsoft's upstream mdBook (one line per `M-` rule: ID, title, rationale), built by `rust-conventions/scripts/make-digest.py`. **Never hand-edit.** Updated via `bash rust-conventions/scripts/fetch-guidelines.sh`.
- **`rust-conventions/rust-conventions/custom-guidelines.txt`** — User-maintained `X-` prefix conventions. Never overwritten by the fetch script.
- **`gleam-conventions/gleam-conventions/conventions-patterns-anti-patterns.djot`** — Direct copy of the [official Gleam conventions document](https://github.com/gleam-lang/website/blob/main/pages/documentation/conventions-patterns-and-anti-patterns.djot). **Never hand-edit.** Update by re-fetching from upstream (see Commands).
- **`js-conventions/js-conventions/js-guidelines.txt`** — Auto-fetched Airbnb JavaScript Style Guide. **Never hand-edit.** Updated via `bash js-conventions/scripts/fetch-guidelines.sh`.
- **`js-conventions/js-conventions/prettierrc.json`** — Prettier config derived from Airbnb conventions. Hand-maintained.
- **`js-conventions/js-conventions/eslint.config.js`** — ESLint 9 flat config using `eslint-config-airbnb-extended`. Hand-maintained.
- **`ts-conventions/ts-conventions/ts-guidelines.txt`** — Auto-fetched Google TypeScript Style Guide (HTML→Markdown). **Never hand-edit.** Updated via `bash ts-conventions/scripts/fetch-guidelines.sh`.
- **`ts-conventions/ts-conventions/custom-guidelines.txt`** — User-maintained `X-` prefix conventions for TypeScript. Never overwritten by the fetch script.
- **`md-conventions/md-conventions/md-guidelines.txt`** — Auto-fetched markdownlint rules documentation. **Never hand-edit.** Updated via `bash md-conventions/scripts/fetch-guidelines.sh`.

## Guideline Prefix Systems

- **Rust**: `M-` = Microsoft upstream (auto-generated), `X-` = custom extensions (manually maintained)
- **Gleam**: Uses the official Gleam conventions djot document directly (no prefix system — rules are organized by tier: Conventions, Patterns, Anti-patterns)
- **JavaScript**: `AIRBNB-` = Airbnb Style Guide (auto-fetched), rules identified by section number (e.g., `AIRBNB-2.1`)
- **TypeScript**: `GOOGLE-` = Google Style Guide (auto-fetched), rules identified by section anchor (e.g., `GOOGLE-IDENTIFIERS`); `X-` = custom extensions (manually maintained in `custom-guidelines.txt`, e.g., `X-EXPLICIT-RETURN-TYPES`)
- **Markdown**: `MD-` = markdownlint rules (auto-fetched), rules identified by rule number (e.g., `MD-001`)
- **GitHub Actions**: `ZIZMOR-` = zizmor audits (manually maintained), rules identified by audit name (e.g., `ZIZMOR-TEMPLATE-INJECTION`); skill mandates running `zizmor` until zero findings
- **Pull Requests**: no prefix system — `pr-conventions` governs how PRs are opened (`gh pr create`) and how the body is written (plain language, no AI dashes or arrows, never write test cases)

## Commands

```bash
# Update Microsoft Rust guidelines from upstream
bash rust-conventions/scripts/fetch-guidelines.sh

# Update Airbnb JavaScript guidelines from upstream
bash js-conventions/scripts/fetch-guidelines.sh

# Update Google TypeScript guidelines from upstream
bash ts-conventions/scripts/fetch-guidelines.sh

# Update Gleam conventions from upstream
curl -sL https://raw.githubusercontent.com/gleam-lang/website/main/pages/documentation/conventions-patterns-and-anti-patterns.djot \
  -o gleam-conventions/gleam-conventions/conventions-patterns-anti-patterns.djot

# Update markdownlint rules from upstream
bash md-conventions/scripts/fetch-guidelines.sh
```

## Adding New Conventions

### New Rust `X-` convention

Add to `rust-conventions/rust-conventions/custom-guidelines.txt`:

```markdown
## Convention Name (X-MY-CONVENTION) { #X-MY-CONVENTION }

<why>Reason this convention exists.</why>
<version>1.0</version>

Description of the convention.
```

### New skill package

Follow the existing directory pattern: `<skill-name>/<skill-name>/SKILL.md` with a guideline text file alongside it. Add a `README.md` and `LICENSE` at the package root.

The `SKILL.md` frontmatter must carry `name`, `description`, and `license` — CI fails the `validate-frontmatter` job if any of the three is missing.

**Always update the root `README.md` when adding a skill**: add a row to the "Available Skills" table, an install line under "Install a specific skill", and a row to the "Guideline Systems" table if the skill uses a prefix. Run `uvx fmt-md-tables -i README.md` afterward to keep tables aligned.

**Always update the CI workflow when adding a skill**: add an entry to the `test-install` matrix in `.github/workflows/test-skills-installation.yml`:

```yaml
- skill: my-new-skill
  expected_files: "my-guidelines.txt"
```

Use the `name` from the skill's frontmatter (not the directory name — e.g. `rust-conventions/fetch-conventions/` installs as `fetch-rust-conventions`). Set `expected_files` to the space-separated companion files that must ship with the skill, or `""` when the skill is a single `SKILL.md`. Also update the "Repository Structure" table above.
