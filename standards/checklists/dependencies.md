# Dependency Vulnerability Review

- [ ] Dependency list is complete (direct and, via the lock file, transitive).
- [ ] Run the ecosystem's audit tool (for example `npm audit`, `pip-audit`) and record the result and date.
- [ ] Critical/High vulnerabilities are fixed, replaced, or have a documented, approved exception.
- [ ] Versions are pinned via lock files; updates are deliberate.
- [ ] Licences are compatible with the client's use.
- [ ] Libraries are maintained (recent releases, active issues) and widely used.
- [ ] Container base images and OS packages are included in the review.
- [ ] Re-check before every release and after adding a dependency.
