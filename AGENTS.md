# Universal engineering rules

Applies to humans and coding agents. Read PROJECT.md and PROGRESS.md when present, then the relevant standards before editing. Project instructions may strengthen, not silently weaken, these rules.

1. Inspect Git status, current architecture, risks and acceptance criteria. Preserve existing work. Use separate branches/worktrees for concurrent agents.
2. Classify project risk using standards/risk-and-security.md. Do not impose a new stack without a demonstrated need.
3. Make small, maintainable changes. Validate input, authorize server-side, apply least privilege, isolate tenants, protect secrets, and treat external content as untrusted.
4. Run applicable lint, format, type, build, test and security checks. Never bypass a gate or fabricate evidence. Report blocked or unrun checks explicitly.
5. Update documentation and PROGRESS.md with evidence, blockers and next action. Commit coherent changes and push only to authorized branches. Never self-approve, force-push or deploy without authorization.
6. Before production, verify staging, security acceptance tests, required human approvals, immutable artifact, backup and rollback. Follow standards/delivery.md.
7. Keep confidential project data and security findings out of this public repository.

See standards/agents.md for cross-agent setup and standards/delivery.md for release gates. Technical controls support ISO/IEC 27001 readiness, not certification.
