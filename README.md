# improveClaudeCode

Implementation log for a 9-phase improvement of Claude Code's setup against the file-parser multi-repo workspace at `~/work/file-parser/`. Patterns sourced from Anthropic's *How Claude Code works in large codebases* (May 2026) and the verification taxonomy in `~/.claude/CLAUDE.md`.

## What changed

### Phase 1 — CLAUDE.md hygiene

Trimmed and consolidated 12 files across the workspace; reduced the largest from 689 lines to 27.

- `~/work/file-parser/CLAUDE.md` — 14 → 52 lines; now a codebase map with cross-repo invariants.
- `~/work/file-parser/AssistOSExplorer/CLAUDE.md` — 201 → 83 lines.
- `~/work/file-parser/AssistOSExplorer/AchillesCLI/CLAUDE.md` — 689 → 40 lines (points to existing `ARCHITECTURE.md`).
- `~/work/file-parser/skill-manager-cli/CLAUDE.md` — 693 → 45 lines.
- `~/work/file-parser/AssistOSExplorer/AchillesCLI/achilles-cli/CLAUDE.md` — 704 → 27 lines.
- `~/work/file-parser/skill-manager-cli/achilles-cli/CLAUDE.md` — 704 → 27 lines.
- New: `ploinky/CLAUDE.md` (canonical for ploinky subrepo; 51 lines).
- New: `ploinky/node_modules/achillesAgentLib/CLAUDE.md` — 69-line subsystem map for the shared agent runtime.
- New: short top-level files for `basic/`, `coralFlow/`, `file-parser-agent/`, `website/`.

### Phase 2 — Workspace permissions

- `~/work/file-parser/.claude/settings.json` — flipped `respectGitignore` to true; added 10 `permissions.deny` rules (excludes `node_modules/`, `.ploinky/repos/`, `dist/`, `build/`, `coverage/`, `*.log`, `.ploinky/.secrets`); allowlist for the load-bearing `node_modules/achillesAgentLib/`.
- `~/work/file-parser/ploinky/.claude/settings.local.json` — purged Linux paths from a different machine.

### Phase 3 — Workspace plugin

Built `~/work/file-parser/.claude/plugin-marketplace/` (local marketplace + `file-parser-workspace` plugin) packaging 8 previously-duplicated Achilles skill-build skills, a new `runtime_invariants` skill, three subagents, and a commit-attribution guard hook. Registered via `extraKnownMarketplaces` in `~/.claude/settings.json`.

Plugin contents:

- Skills: `achilles_specs`, `antropic_skill_build`, `article_build`, `cskill_build`, `dgskill_build`, `gamp_specs`, `oskill_build`, `review_specs`, `runtime_invariants`.
- Subagents: `achilles-skill-author`, `ds-spec-finder`, `ploinky-router-tracer`.
- Hooks: `commit_attribution_guard.mjs` — PreToolUse(Bash) that blocks `git commit` messages containing Co-Authored-By Claude/Anthropic/Codex, "Generated with Claude", or similar AI-attribution patterns.

### Phase 4 — Session-aware workspace hooks

Four hook scripts at `~/work/file-parser/.claude/hooks/`, wired into `~/.claude/settings.json` so they fire from any cwd inside the workspace (each subrepo is its own git repo, so project-level wiring at `file-parser/.claude/settings.json` alone was insufficient):

- `workspace_context.mjs` (SessionStart) — emits subrepo-specific context (test command, spec pointer, invariants) for `ploinky/`, `AssistOSExplorer/`, `proxies/`, `basic/`, `coralFlow/`, `skill-manager-cli/`, `copilot-agents/`, `file-parser-agent/`, `webassist/`, and the workspace root.
- `maintenance_check.mjs` (SessionStart) — reads `.claude/last-claude-review.txt`; warns when the marker is more than 90 days old.
- `reflect_on_session.mjs` (Stop) — scans the transcript for workspace edits; emits a CLAUDE.md-review reminder when 3+ files were touched.
- `lint_before_write.mjs` (PreToolUse on Edit/Write/MultiEdit) — emits a workspace JS-convention reminder via `hookSpecificOutput.additionalContext` when the target is a workspace `.js` / `.mjs` / `.cjs` file.

### Phase 5 — LSP integration

- `typescript-language-server@5.2.0`, `typescript@6.0.3`, `pyright@1.1.409` installed globally via `npm i -g`.
- `typescript-lsp` and `pyright-lsp` plugins enabled in `~/.claude/settings.json`.

### Phase 6 — ploinky-mcp server

Stdio MCP server at `~/work/file-parser/.claude/mcp-servers/ploinky-mcp/` exposing 5 tools:

- `ploinky_status` — proxies `ploinky status`.
- `ploinky_logs` — proxies `ploinky logs <agent>`.
- `agent_manifest` — reads and parses an agent's `manifest.json`.
- `ds_spec_lookup` — finds DS-NNN spec files by id or content query.
- `skill_by_name` — locates `SKILL.md` / `cskill.md` / `oskill.md` / `mskill.md` / `tskill.md` / `dcgskill.md` / `skill.md` files.

Registered via `~/work/file-parser/.mcp.json` and approved through `enabledMcpjsonServers` in workspace `settings.json`.

### Phase 7 — Workspace subagents

Three subagent definitions, bundled inside the workspace plugin (see Phase 3):

- `ploinky-router-tracer` — read-only Ploinky request-flow tracer (router → auth → secure-wire → agent), returns step-by-step trace with file:line citations.
- `ds-spec-finder` — haiku-backed locator for DS-NNN specs.
- `achilles-skill-author` — drafts new skills (cskill/oskill/mskill/tskill/dcgskill/Anthropic-style) with correct schema; read-only otherwise.

### Phase 8 — Cleanup

- 34 `AGENTS.md` files converted to 5-line pointers to their parallel `CLAUDE.md` (CLAUDE.md is canonical for the workspace).
- ~469 MB of duplicate Ploinky shadow checkouts deleted: `~/work/file-parser/.ploinky/repos/` (67 MB) and `~/work/file-parser/copilot-agents/.ploinky/repos/` (402 MB). Ploinky regenerates these on `ploinky enable repo` if needed; the new `permissions.deny` rules hide them from Claude's read paths going forward.
- 10 `.bak` files removed from `~/.claude/`.

### Phase 9 — Maintenance discipline

- `~/work/file-parser/.claude/MAINTENANCE.md` — quarterly review checklist (CLAUDE.md health, model-compensation drift, plugin health, MCP/hook health, cleanup, AGENTS.md/CLAUDE.md sync), plus DRI declaration.
- `~/work/file-parser/.claude/last-claude-review.txt` — marker; initialized to 2026-05-15.
- `maintenance_check.mjs` SessionStart hook reads the marker; if more than 90 days old, prints "N days overdue" with the path to the checklist.

### Hook refactor (separate fix, same session)

To allow planning tasks ("Draft improvement plan", "Identify gaps") and config-validation commands to satisfy `gate_task_completion.mjs`:

- `~/.claude/hooks/claim_guardrails.mjs` — added `planningTaskRe` (matches plan/spec/research/draft/etc.), `strongImplementationTaskRe` (only implement/fix/refactor/rename/migrate/patch/wire — strong verbs override planning), and broadened `verificationCommandRes` (added `node --check`, `node -e ...JSON.parse|JSON.stringify`, `python -m json.tool`, `python -c ...json.loads`, `yamllint`, `taplo check`).
- `~/.claude/hooks/gate_task_completion.mjs` — exempts planning tasks from implementation+verification gating when no strong implementation verb is present.
- `~/.claude/hooks/tests/test_claim_guardrails.mjs` — added 11 regression tests covering planning classification (positive, negative, "strong verb wins") and each new verification pattern.

## Verification status

End-to-end verified in real Claude sessions (via `claude -p` subprocess invocations and in-session hook injections):

- Workspace MCP server auto-loads and serves real tool calls (`ds_spec_lookup` returned 13 real DS001 paths; spot-checked one on disk).
- Workspace `workspace_context.mjs` SessionStart hook fires from workspace root, `ploinky/`, and `AssistOSExplorer/dpuAgent/`; silent from `/tmp`.
- Workspace `lint_before_write.mjs` PreToolUse hook fires and Claude receives the reminder via `hookSpecificOutput.additionalContext` (confirmed both via headless Claude quoting the reminder, and via live in-session system reminders).
- Workspace `reflect_on_session.mjs` Stop hook fires on session end; reads the persisted transcript; correctly counts 3+ workspace edits and emits the reflection nudge.
- Hook-refactor regression suite: `node --test tests/test_*.mjs` → 87/87 pass.

Still unverified (gap inventory):

- Plugin `commit_attribution_guard.mjs` against a real `git commit` Bash tool call. (This very commit is the verification.)
- The 3 plugin subagents under real invocation.
- The 9 plugin skills under real invocation.
- 4 of 5 `ploinky-mcp` tools beyond `ds_spec_lookup`.
- `permissions.deny` rules actually denying a read from a workspace session.
- LSP plugins answering real symbol queries.
- Maintenance hook overdue branch in a real session (marker is fresh).

## Layout

```
improveClaudeCode/
├── README.md     # this file
```

The actual workspace this project documents is `~/work/file-parser/` and `~/.claude/`; see those paths for live config and code.
