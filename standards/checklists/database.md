# Database Design Review

- [ ] Entities and relationships trace to requirements; names are consistent and meaningful.
- [ ] Keys, constraints, uniqueness and foreign keys enforce the business rules where possible.
- [ ] Normalisation is appropriate; deliberate denormalisation is justified.
- [ ] Money stored as integer minor units or decimal; currency explicit.
- [ ] Time stored in UTC with a clear rule for local business days and cutoffs.
- [ ] Status fields have a defined set of values and allowed transitions.
- [ ] Audit trail / history for financial and rule-sensitive changes; soft-delete vs delete decided.
- [ ] Indexes match real queries; expected data volume and growth estimated.
- [ ] Migrations are versioned, reviewed, and reversible or have a rollback plan; existing data is handled.
- [ ] Personal data is minimised, classified, and protected (encryption, access, retention).
- [ ] Backup, restore and retention are defined.
