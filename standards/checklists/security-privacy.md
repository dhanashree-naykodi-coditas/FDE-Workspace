# Security and Privacy Review

- [ ] Data inventory: what personal, financial or sensitive data is collected, why, and where it flows.
- [ ] Data minimisation and retention: collect only what is needed; deletion/retention rules defined.
- [ ] Authentication: strong, standard mechanism; session/token lifetime and revocation.
- [ ] Authorisation: every endpoint and screen checks role and ownership (no access to others' data).
- [ ] Input validation and output encoding; protection against injection and XSS.
- [ ] Secrets are not in code or git; rotation plan exists.
- [ ] Encryption in transit; encryption at rest for sensitive data.
- [ ] Payments and money movement: use the provider's hosted/standard flow; no card data stored by us; audit trail.
- [ ] Logging: security events logged; no secrets or personal data in logs.
- [ ] Abuse and fraud controls (rate limits, duplicate-offer checks, role misuse).
- [ ] Third-party services and SDKs reviewed for data sharing.
- [ ] Applicable regulations identified with the client (for example data-protection law).
- [ ] Dependency vulnerabilities checked (`dependencies.md`).
- [ ] Incident response: who is told, how, and how fast.
