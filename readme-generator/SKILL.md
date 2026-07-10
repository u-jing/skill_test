---
name: readme-generator
description: Analyzes a project's files, manifests, and structure to draft or refresh its README.md. Use when the user asks to "create a README", "write project documentation", "document this repo", or when a repo has no README (or a stale one) and needs one before a release/handoff.
---

# README Generator

A portable skill for drafting or updating a project's `README.md`. It relies
only on capabilities that essentially every coding agent has — list/search
files, read file contents, and write/edit files — so it works in Claude
Code, Cursor, Cline, Windsurf, aider, or any similar tool without
modification.

## When to use this skill

- The repository has no `README.md`, or the existing one is a stub / clearly
  out of date compared to the current code.
- The user asks for project documentation, a project overview, setup
  instructions, or "explain how to run this."
- Before a release, open-sourcing a repo, or handing a project off to
  someone else.

Do **not** use this for API reference docs, changelogs, or contributing
guides — those are separate documents. If those are requested, apply the
same investigative approach but write them to their own file
(`CONTRIBUTING.md`, `CHANGELOG.md`, etc.).

## Step 1 — Detect the project type

Look for manifest/config files at the repo root and note what they imply:

| File found | Ecosystem | Look for |
|---|---|---|
| `package.json` | Node/JS/TS | `scripts`, `dependencies`, `bin`, monorepo workspaces |
| `pyproject.toml`, `setup.py`, `requirements.txt` | Python | entry points, `console_scripts`, package name |
| `Cargo.toml` | Rust | `[package]` name/description, `[[bin]]` |
| `go.mod` | Go | module path, `cmd/` directory |
| `pom.xml`, `build.gradle*` | Java/Kotlin | artifact id, main class |
| `Gemfile` | Ruby | gemspec |
| `composer.json` | PHP | |
| `*.csproj`, `*.sln` | .NET | |
| `Dockerfile`, `docker-compose.yml` | Containerized service | exposed ports, entrypoint |
| `.github/workflows/*` | CI setup | test/build/lint commands actually used in CI (these are ground truth for install/test commands) |

If multiple manifests exist, it's likely a monorepo — plan for a top-level
README plus a note about per-package docs, rather than trying to cover
every package in depth.

## Step 2 — Gather signals before writing anything

Don't guess — read the actual files:

1. **Name & purpose**: manifest `name`/`description` field, top-level
   docstring/comment, or the most-recently-touched core module.
2. **Install/setup**: the real command from CI config or a lockfile
   (`package-lock.json`, `poetry.lock`, `Cargo.lock`, ...) — don't invent a
   package manager the project doesn't use.
3. **Run/usage**: `scripts` in `package.json`, a `Makefile`, `justfile`,
   `tox.ini`, or the CLI entry point's `--help` output/argument parser.
4. **Tests**: whatever command CI actually runs (`.github/workflows`,
   `.gitlab-ci.yml`, etc.), not an assumed default.
5. **Existing docs**: any current `README.md`, `docs/` folder, or inline
   module docstrings — reuse accurate content instead of rewriting it from
   scratch.
6. **License**: a `LICENSE`/`LICENSE.md` file at the root.
7. **Environment variables / config**: `.env.example`, config schema files,
   or `os.environ` / `process.env` usage in the entry point.

If a signal can't be found (no tests configured, no license file), omit
that section rather than inventing content.

## Step 3 — Draft the structure

Use only the sections that are actually supported by what you found in
Step 2. A typical order:

1. **Title + one-line description** (what it does, for whom)
2. **Badges** — only if CI/coverage/package-registry badges already exist
   elsewhere in the repo; don't fabricate badge URLs
3. **Features** — 3-6 bullets, only for user-facing behavior, not internal
   implementation details
4. **Requirements** — runtime/language version, external services (DB,
   Redis, etc.) the project depends on
5. **Installation** — the exact command(s) from Step 2.2
6. **Usage** — a minimal runnable example (CLI invocation, code snippet, or
   API call) that matches the real entry point
7. **Configuration** — environment variables / config options, if any
8. **Project structure** — only for repos non-trivial enough that a map
   helps (skip for a single-file script)
9. **Testing** — the real test command
10. **License** — name + link, matching the actual `LICENSE` file

Keep it proportional to the project: a small script gets a short README: a
production service gets fuller install/config/testing sections. Prefer
concrete, copy-pasteable commands over prose.

## Step 4 — Write the file

- If no `README.md` exists, create one at the repo root.
- If one exists, preserve any accurate, still-true content (especially
  hand-written context a human added, like project philosophy or design
  rationale) and update only what's stale or missing. Don't silently delete
  sections you didn't verify — flag them to the user instead if unsure.
- Use plain Markdown compatible with GitHub/GitLab rendering (standard
  headers, fenced code blocks with language tags, relative links to other
  files in the repo).

## Step 5 — Confirm with the user

Report back concisely: what sections were added/changed, and call out
anything you couldn't verify (e.g., "no test command found in CI — testing
section omitted, add one if you have a command in mind").
