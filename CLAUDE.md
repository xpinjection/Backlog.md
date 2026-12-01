# Backlog.md

Markdown-native task manager written in TypeScript on Bun: a CLI, TUI, browser UI, and optional MCP adapter.

- Read [MANIFESTO.md](MANIFESTO.md) before changing product behavior or architecture. If a request conflicts with it, stop and ask. Don't edit it unless explicitly asked.
- Backlog.md is the product here, not your workflow. Skip `backlog instructions`, creating or updating Backlog tasks, and Groma unless asked, even where `AGENTS.md` or other docs require them. Reading task specs is fine (see [Specs](#specs)).
- Don't hand-edit files in `backlog/` or `groma/`. If asked to change them, use the `backlog` or `groma` CLI.

## Specs

The project follows Spec-Driven Development in a spec-anchored way: each task has a spec that stays in the repository after implementation. Together they form the full log of implemented tasks:

| Directory | Specs |
| --- | --- |
| `backlog/tasks/` | Current tasks, both implemented and still open |
| `backlog/completed/` | Older implemented tasks |
| `backlog/archive/tasks/` | Archived tasks, whether implemented, canceled, or never started |

- Files are named `back-<id> - <Title>.md`. Use `status` in the frontmatter, not the directory, to tell whether a task is implemented (`Done`). A few statuses are out of date, so check Git history when it matters.
- Specs have a description and acceptance criteria, and often an implementation plan, notes, and a final summary.
- Before changing existing behavior, search all three directories by keyword, task ID, or source path to learn why it works that way. Read only the relevant specs.
- Each spec describes one change, so newer tasks can supersede older ones. If the latest relevant spec and the code disagree, report it instead of assuming either is right.

## Commands

```sh
bun install
bun run check:types    # type check
bun run check          # Biome format, lint, and import checks; no types or tests, doesn't write
bun run test [file]    # full suite or one file; prefer over bare `bun test`, it sets the 10s timeout
bun run cli <args>     # run the CLI from source
bun run build          # build the standalone binary into dist/
```

Before finishing a code change, run `check:types`, `check`, and the affected tests. If you change packaging, platform-specific code, or the TUI, also run the matching checks from [ci.yml](.github/workflows/ci.yml).

## Product rules

- The CLI and shared product model come first. The TUI and browser follow the same semantics, and no feature may exist only in MCP or require an agent.
- Keep validation, defaults, parse-error handling, locking, and mutation behavior consistent across similar stores and interfaces.
- Task state stays human-readable Markdown.
- Users run the shipped binary in other repositories and can't see this source. Put conventions their agents need in CLI help or `src/guidelines/cli-instructions/`, and in MCP where applicable.
- Public contracts are documented CLI behavior, MCP tools/resources and schemas, configuration, help, and shipped instructions. Internal TypeScript exports aren't, so don't add compatibility shims for them.
- In the UI, use one clear heading or label. Don't add subtitles or helper text unless asked or needed to prevent a mistake.

## Code

- Build the smallest complete change, readable by a junior developer new to the project. Suggest extra fallbacks, hardening, compatibility code, or extension points separately instead of adding them.
- Find the code that owns the behavior before adding files, layers, or dependencies. Share code only when the meaning is the same, and remove code your change makes obsolete.

## Tests

- Test observable behavior and public contracts, not private details or decorative wording. Extend existing coverage first; adding no tests is fine if it already proves the change.
- Don't unit-test a single function with cognitive complexity of 5 or less unless the behavior depends on a regex. Tests of a supported flow may still exercise it.
- Use isolated fixtures and temporary directories with cleanup, never this repo's live `backlog/`.
- For bug fixes, show the regression test failing before the fix when practical.
- Investigate failures before rerunning. Don't weaken assertions, narrow scenarios, raise timeouts, or add retries to get a pass. If a test fails only in the full suite, look for shared state.
- [run-ci-tests.ts](scripts/run-ci-tests.ts) runs DOM tests in a separate serial pass. Keep that split.

## Git

- Work on a feature branch. Get approval before anything lands on `main`.
- The pre-commit hook can rewrite staged files with Biome, so check the final commit diff before pushing.
- Keep PR descriptions brief: only reasons, tradeoffs, limitations, and dependencies the diff doesn't show. Don't list changed files or passing checks.
- Don't bump the root `package.json` version or push release tags. Publishing a GitHub Release handles versioning.
