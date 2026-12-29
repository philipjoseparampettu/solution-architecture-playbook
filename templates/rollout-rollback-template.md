# Rollout & Rollback Plan: {Change / Migration Name}

> **When to use:** Before high-impact or irreversible changes: DB migrations, major container upgrades, switching forks, storage/mount changes, or network/firewall edits.
> **Why:** Eliminates guesswork under pressure by verifying backups upfront and defining exact abort criteria.
> **How:** Complete every Pre-check and Rollback command *before* starting the change. Do not proceed if rollback is untested.

| Metadata | Details |
| :--- | :--- |
| **Change Window** | YYYY-MM-DD HH:MM – HH:MM |
| **Target System / Host** | {e.g., Immich on Pop!_OS (`192.168.2.17`)} |
| **Rollback Decision Deadline** | {e.g., T+45 minutes if verification fails} |

## 1. Pre-Flight Checks (Stop if any fail)
- [ ] **Fresh DB backup taken & verified non-empty:** `{command / path}`
- [ ] **Config & `.env` snapshot saved outside repo:** `{path}`
- [ ] **Active cron / `flock` jobs paused or confirmed idle:** `ls -l /tmp/*.lock`
- [ ] **Sufficient disk space confirmed:** `df -h /mnt/immich_ext`
- [ ] **Rollback image tags / binary versions recorded:** `{exact previous version}`

## 2. Rollout Steps
1. **Pause dependent services/jobs:** `{command}`
2. **Apply configuration / image / schema change:** `{command}`
3. **Start services and tail logs:** `{command}`

## 3. Verification Gates (Must all pass)
- [ ] **Service health:** `{URL / HTTP 200 / docker ps healthy}`
- [ ] **Data integrity:** {Spot-check recent records/photos, counts match pre-change}
- [ ] **Backup dry-run succeeds:** `{command --dry-run}`
- [ ] **No new errors in logs over 10 minutes:** `{log check command}`

## 4. Rollback Triggers (When to Abort)
- {e.g., Schema migration fails or throws corruption errors}
- {e.g., Core UI/API unavailable past Rollback Decision Deadline}
- {e.g., Data loss, missing albums/records, or broken permissions}

## 5. Rollback Steps
1. **Stop failed containers/services:** `{command}`
2. **Restore config / previous image tag:** `{command}`
3. **Restore database from pre-flight dump (if schema changed):** `{command}`
4. **Restart services and verify health:** `{command}`
5. **Re-enable cron / automation:** `{command}`

## 6. Post-Change Follow-Up
- [ ] Document outcome / lessons learned in `docs/adr/` if design changed
- [ ] Remove temporary snapshot files after 7 days of stable operation

## Day 2 Handoff & Decommissioning (Optional - Include for Major Launches or Legacy Sunsets)
- **Day 2 Verification:** On-call/support owner briefed, alert routing tested, budget/quota alerts active
- **Decommissioning / Sunset Checklist (if retiring an old app or SaaS):**
  - [ ] Read-only freeze announced and verified
  - [ ] Final data export and compliant archival completed
  - [ ] IAM/SSO, API keys, webhooks, and service accounts revoked
  - [ ] DNS records, firewall/tunnel rules, and monitoring checks removed
  - [ ] Contract/licensing termination notice window confirmed
