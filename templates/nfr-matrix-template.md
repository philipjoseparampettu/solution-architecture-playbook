# Non-Functional Requirements (NFR) Matrix: {System / RFP Name}

> **When to use:** During discovery, vendor evaluation, RFPs, or capacity sizing before choosing a solution.
> **Why:** Converts vague expectations ("fast", "secure", "reliable") into measurable, verifiable targets.
> **How:** Assign a unique ID (`NFR-01`) to each row, specify Must/Should/Could priority, and link IDs in your SAD/ADRs.

| ID | Category | Requirement Statement | Priority (MoSCoW) | Target Metric / SLA | Verification Method | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NFR-01** | Availability | {System must remain reachable on LAN during normal hours} | Must | {e.g., 99.5% uptime} | {Uptime check / container restart policy} | {Draft} |
| **NFR-02** | RPO (Data Loss) | {Maximum tolerable age of last offsite backup} | Must | {e.g., <= 24 hours} | {Cron log + `rclone` timestamp check} | {Draft} |
| **NFR-03** | RTO (Recovery Time) | {Maximum time to restore core services from backup} | Must | {e.g., <= 2 hours} | {Semi-annual dry-run restore test} | {Draft} |
| **NFR-04** | Capacity / Cost | {Offsite cloud footprint must fit within free tier} | Must | {e.g., <= 13.5 GiB of 15 GiB} | {`rclone about` quota check} | {Draft} |
| **NFR-05** | Security / Privacy | {Zero plaintext secrets in Git or cloud backup targets} | Must | {0 leaked credentials} | {Exclusion filter audit + `git status`} | {Draft} |
| **NFR-06** | Performance | {Page load / API response time under normal load} | Should | {e.g., < 500 ms p95} | {Manual or synthetic timing check} | {Draft} |
| **NFR-07** | Maintainability | {Routine backups and updates require minimal manual steps} | Should | {Automated; < 1 hr/month ops} | {Review of cron & `systemd` timers} | {Draft} |
| **NFR-08** | Compliance / MDM | {Remote access respects managed device policies} | Must | {No VPN bypass on MDM phones} | {Device profile verification} | {Draft} |

## Notes & Tradeoffs
- {Document any NFR conflicts — e.g., NFR-04 (free storage quota) vs. NFR-02 (full-fidelity video offsite backup).}
