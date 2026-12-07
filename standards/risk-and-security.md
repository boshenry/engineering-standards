# Risk and security baseline

Classify the actual deployment, data and access, not the owner's identity:
- Tier 1: isolated local prototype; no real sensitive data or public exposure.
- Tier 2: production or public application.
- Tier 3: multi-tenant, sensitive data, privileged access, financial or business-critical systems.
Escalate when risks increase. Record owner, classification, scope, threats, treatment and review date.

All tiers: secure defaults, dependency lockfiles where supported, secret detection, lint, applicable tests and static analysis. Tier 2/3: authentication and authorization, data minimization, retention, encrypted transport, protected credentials, backup/restore, monitoring, staging and release approval as applicable. Tier 3: tenant isolation tests, threat model, risk register, independent security assessment before initial launch and material security changes.

Use ISO/IEC 27001:2022 and ISO/IEC 27002:2022 as governance references; use OWASP ASVS 5.0 for web security verification and OWASP API Security Top 10 for APIs. Maintain a risk-based control mapping, applicability rationale, evidence, owner and residual risk. The organization's ISMS, Statement of Applicability and risk acceptance remain management responsibilities.

Suggested Annex A mapping (verify applicability against the licensed standard): A.5.8 project security; A.5.15–18 access; A.8.8 vulnerabilities; A.8.13 backup; A.8.15–16 logging/monitoring; A.8.24 cryptography; A.8.25–29 development and testing; A.8.31–33 environment separation, change management and test information.

Never log secrets or unnecessary personal data. Use scoped credentials, encrypted storage for sensitive tokens, key rotation, secure sessions, server-side resource authorization and negative access tests. For MCP, APIs and webhooks enforce scoped permissions, validation, rate limits and auditability. Verify webhook signatures and replay protection; prevent SSRF including redirect and DNS rebinding risks. Require human approval for sensitive external actions.
