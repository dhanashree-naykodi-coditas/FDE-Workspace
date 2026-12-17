---
name: fde-security-privacy-review
description: Use to review a design, module or code change in an FDE project for security and privacy risks, and to record findings with severity.
---

# Security and Privacy Review

## Steps
1. Scope: which module, repo, data and users are involved. Read the design and, if reviewing code, the changed files only.
2. Build a short **data inventory**: personal, financial and sensitive data, where it is stored and who can see it.
3. Walk `<WS>\standards\checklists\security-privacy.md` item by item. Also run the dependency check from `checklists\dependencies.md` when code or dependencies changed.
4. For each finding record: area, description, severity (Critical/High/Medium/Low), concrete fix, status. Put them in the module's `review.md` (project-level findings in `architecture/security.md`).
5. Summarise to the user: blockers first. Critical or High items must be resolved or explicitly accepted by the user before Gate B/C.

## Rules
- Never store or print secrets; reference names only.
- Regulations that may apply are questions for the client; do not assert legal conclusions.
