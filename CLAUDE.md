# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) and other AI assistants when working in this repository.

## Project status

**Vladimir** is currently an empty/bootstrap repository. As of this writing it contains only:

- `README.md` — a placeholder with the project title.
- `CLAUDE.md` — this file.

There is **no source code, build system, dependency manifest, test suite, or CI configuration yet**. The technology stack, architecture, and conventions have not been chosen.

> **Important:** Because the project has not been scaffolded, do not assume or invent a language, framework, or directory layout. When the first real code lands, **update this file** to document the actual structure, commands, and rules (see "Keeping this file current" below).

## Repository structure

```
.
├── README.md     # Project title / placeholder
└── CLAUDE.md     # Guidance for AI assistants (this file)
```

## Development workflow

### Branching

- The default branch is `master`.
- Do **not** commit directly to `master`. Create a feature branch for all work.
- When a task specifies a target branch, develop and push to exactly that branch. Never push to a different branch without explicit permission.
- Create the branch locally if it does not exist yet.

### Commits

- Write clear, descriptive commit messages explaining *why* a change was made.
- Keep commits focused; avoid mixing unrelated changes.

### Pushing

- Push with `git push -u origin <branch-name>`.
- On transient network failures, retry a few times with exponential backoff (2s, 4s, 8s, 16s).

### Pull requests

- Do **not** open a pull request unless the user explicitly asks for one.

## Key rules for AI assistants

1. **Do not fabricate.** This repo has no established stack. Do not document build/test/lint commands, frameworks, or architecture that do not exist. Describe only what is actually present.
2. **Keep changes scoped** to what the user requested.
3. **Respect the branch requirements** above — develop on the designated branch, never force-push or rewrite shared history without explicit instruction.
4. **Update this file** whenever the project's structure, tooling, or conventions change so it stays an accurate map of the codebase.
5. **No secrets** in commits. Never hardcode credentials, tokens, or keys.

## Keeping this file current

When the project gains real code, replace the placeholder sections above with concrete details, including at minimum:

- **Overview** — what the project does and its high-level architecture.
- **Tech stack** — language(s), framework(s), and runtime versions.
- **Setup** — how to install dependencies and configure the environment.
- **Common commands** — build, run, test, lint, and format commands.
- **Project layout** — what lives in each top-level directory.
- **Testing** — how to run the test suite and where tests live.
- **Conventions** — code style, naming, and any project-specific patterns.
