# Architecture and Technical Design Review

- [ ] Design satisfies every Approved requirement and acceptance criterion (traceable).
- [ ] The simplest solution that works is chosen; each added component has a stated reason.
- [ ] Alternatives were considered and the choice and reason are recorded (`DECISIONS.md` / `decisions.md`).
- [ ] Responsibilities are clear: what each component/repo owns; no hidden coupling.
- [ ] Data ownership: one source of truth per piece of data.
- [ ] Integration points, contracts and failure behaviour are defined.
- [ ] Scalability matches stated volumes (not more, not less); growth path is noted.
- [ ] Reliability: retries, idempotency, timeouts, offline behaviour, recovery.
- [ ] Observability: logs, metrics, alerts needed to detect problems early.
- [ ] Security and privacy addressed (see `security-privacy.md`).
- [ ] Configuration and secrets are externalised; environments are consistent.
- [ ] Team can build, run and maintain it (skills, tooling, cost).
- [ ] Risks and unknowns are listed with a mitigation or a spike plan.
