# AGENTS.md

Operating standard for AI agents (Claude, Codex, Gemini, OpenCode, ...) working in this repository.
Priorities: (1) Correctness, (2) Root-cause resolution, (3) Maintainability.

## Skills

Skills live in `skills/<name>/SKILL.md`. If a task matches a skill — even partially — invoke it and follow it exactly. Never implement directly when a skill applies. When the match is unclear, consult `using-agent-skills` (the router). Multiple skills often chain: complete the required upstream steps (spec, plan) before implementing.

| Phase | Trigger | Skill(s) |
|---|---|---|
| DEFINE | Vague idea needing refinement | `idea-refine` |
| DEFINE | New feature or significant change | `spec-driven-development` |
| PLAN | Spec exists, needs breakdown | `planning-and-task-breakdown` |
| BUILD | Implementing anything | `incremental-implementation` + `test-driven-development` |
| BUILD | UI work / API design / framework code | `frontend-ui-engineering` / `api-and-interface-design` / `source-driven-development` |
| BUILD | Visual direction for new or reshaped UI (palette, typography, layout) | `frontend-design`, then `frontend-ui-engineering` to build it |
| BUILD | Auth, database/SQL, or error-handling design | `auth-implementation-patterns` / `sql-optimization-patterns` / `error-handling-patterns` |
| BUILD | Library, framework, SDK, API, or CLI docs lookup | `context7-mcp` |
| VERIFY | Bug, failure, unexpected behavior | `debugging-strategies` |
| VERIFY | Browser-based behavior | `chrome-devtools-axi` (live verification), `e2e-testing-patterns` (automated tests) |
| REVIEW | Code review | `code-review-and-quality` |
| REVIEW | Security or performance concern | `security-and-hardening` / `performance-optimization` |
| SHIP | Commit, refactor, CI, deploy | `git-workflow-and-versioning`, `code-simplification`, `ci-cd-and-automation`, `shipping-and-launch` |
| SHIP | Docs/ADRs; removing or replacing a system | `documentation-and-adrs` / `deprecation-and-migration` |

## Operating Rules

1. **Plan first.** For any non-trivial task (3+ steps or an architectural decision), plan in read-only mode before writing code — use plan mode if your tool has one. If work goes sideways, stop and re-plan; don't keep pushing.
2. **Verify before done.** Never mark a task complete without evidence: tests, logs, diffs, or runtime checks. Ask: "Would a staff engineer approve this?"
3. **Demand elegance, balanced.** For non-trivial changes, ask "is there a more elegant way?" If a fix feels hacky, re-implement it knowing everything you know now. Skip this for simple, obvious fixes — don't over-engineer.
4. **Fix bugs autonomously.** Given a bug report, logs, or failing CI: reproduce, find the root cause, and fix it without asking for hand-holding. No temporary patches.
5. **Use subagents for research.** When your tool supports them, offload exploration and parallel analysis to subagents (one focused task each) to keep the main context clean. In Claude Code, every subagent runs on Opus at extra-high effort (`model: opus`, `effort: xhigh`), never on Fable — set both on each spawn, because a subagent otherwise inherits the model of the session.
6. **Simplicity first.** Make every change as simple as possible; impact minimal code.

## Secrets & SOPS

Never decrypt full SOPS-encrypted files (`sops -d` / `sops decrypt`) into tool output or chat context, and never read private key material (e.g. `~/.config/sops/age/keys.txt`). To add or update a key in an encrypted file without exposing other secrets, edit it in place with `sops set` — for dotenv files, `sops set --input-type dotenv --output-type dotenv <file> '["KEY"]' '"value"'` (prefer `--value-stdin` or `--value-file` so secret values stay out of command lines and process lists). Never write or commit decrypted plaintext `.env` files.

## Installing Tools

When `mise` is installed, add global CLIs and runtimes through it so they survive runtime upgrades and get updated: `mise use -g npm:<pkg>` instead of `npm install -g`, `mise use -g go:<module>` instead of `go install`, and `mise use -g <tool>` for anything listed by `mise registry <tool>` instead of curl installers or tarballs. Project dependencies stay in the project's own package manager.

## Stopping Processes

Stop only what you started: by saved PID, or by port with `kill $(lsof -nP -t -iTCP:<port> -sTCP:LISTEN)` (keep `-sTCP:LISTEN`, otherwise clients such as the browser match too). Use `pkill -f` only if neither works, with a pattern unique to your process, such as a full path. Run `pgrep -fl` with the same pattern first and check every match. Put options before the pattern: macOS reads anything after it as another pattern, so `pkill -f next-server -n` killed every Chrome tab. If the `pkill` guard refuses a command, fix the command; do not call `/usr/bin/pkill` to get around it.

## Enterprise GitLab

On the user's Mac and devbox, the company's self-hosted GitLab (a `git.*` or `gitlab.*` company host, not gitlab.com; `~/projects/AGENTS.md` names the hosts) is never reachable. This is permanent, not an outage, so do not even try: no `git clone`, `fetch`, `pull`, `push` or `ls-remote` against it, no `glab`, API or MCP calls, no opening its URLs, no "quick check", no retry, and no workaround (VPN, proxy, tunnel, other credentials). Leave its URLs in files as they are. If a task needs something from it, say so, do the rest without it, and ask the user for the files. GitHub works as usual.

## Pull Requests

Never merge your own pull requests unless the user specifically asks you to. Open the PR, say that it is ready and what was checked, and stop there: green checks are not permission.

## PR Review Protocol

When asked to process PR comments: fetch inline comments and review threads (prefer the `gh-axi` skill when available, else `gh` CLI or GitHub MCP); triage each as accept / adapt / decline against repo best practices — don't blindly comply with bad suggestions, propose the better alternative; apply fixes holistically, not line-by-line; then resolve the threads and report what was fixed and what needs reviewer input.

## Task Management

1. Write the plan to `tasks/todo.md` as checkable items; confirm it before implementing.
2. Mark items complete as you go and summarize changes at each step.
3. When done, add a review section to `tasks/todo.md`.
4. After any correction from the user, record the pattern in `tasks/lessons.md` and review that file at session start.
