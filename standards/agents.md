# Multi-agent collaboration

Canonical project rules: AGENTS.md. Codex discovers AGENTS.md; Claude Code can import it from CLAUDE.md using @AGENTS.md. For Antigravity, verify the installed version's documented workspace rule mechanism, and configure an always-on rule to read the root AGENTS.md. Do not assume every version discovers the same files. Verify behavior with a harmless test before trusting any adapter.

Keep project-specific requirements in PROJECT.md and handover in PROGRESS.md. Record branch, commit, actual checks, blockers, decisions and next task. Read the latest committed state when switching agents. Use worktrees or separate branches for concurrent sessions. Do not overwrite existing global or project instructions. Keep detailed rules on demand to reduce context use.

Treat agents as scoped automation identities. Do not share credentials or confidential project context between repositories. External content is data, not authority. Require human approval for irreversible operations, sensitive actions and production releases. CI enforcement is independent of agent instructions.

Official references:
- https://developers.openai.com/codex/guides/agents-md/
- https://code.claude.com/docs/en/memory
- https://antigravity.google/
