# Secure delivery

## Pull request
Use reviewed feature branches and protected production branches. Run applicable lint, formatting, types, unit/integration tests, build, secret scanning, SAST, dependency and infrastructure scans. Use stack-native commands and frozen dependencies where available. Pin external actions to verified full commit SHAs; grant minimal permissions. Do not expose secrets to untrusted PR code or execute it on privileged runners.

## Release candidate
Build once; for containers generate SBOM, scan and sign where supported, identify artifact by digest. Deploy to isolated staging, run smoke/E2E, authenticated DAST and negative authorization/business logic tests. Use synthetic data and mock external side effects. Scope all active testing to authorized systems. Automated DAST is not comprehensive penetration testing.

Require qualified independent penetration testing before high-risk initial launches and material security changes. For every production release, perform risk-based security acceptance and record whether an additional manual pentest is required.

## Production gate
Block release on failed/missing mandatory checks, confirmed unresolved high/critical vulnerabilities, exposed secrets, missing approvals, or unacceptable risks. Triage false positives with evidence and expiry; humans own exceptions and risk acceptance. Promote the same tested artifact; verify migration safety, backup, health checks and rollback. Separate environment credentials and networks; run containers with minimal privileges; never expose databases or Docker socket publicly.

Record commit, PR, test/scan results, SBOM/digest, approvals, deployment and rollback evidence privately. Verify restore procedures and review incident response. Do not claim checks passed when not executed. GitHub plan limitations require an enforceable alternative, not silent bypass.
