# Threat Model & Security Controls: {System / Exposure Name}

> **When to use:** Before exposing a service beyond LAN (Cloudflare Tunnel, reverse proxy, port forward), integrating external APIs/OAuth, or storing sensitive data.
> **Why:** Identifies attack surfaces, trust-boundary gaps, and required mitigations *before* go-live.
> **How:** List assets and trust boundaries, evaluate threats using STRIDE, and document concrete controls and residual risk.

## 1. Scope & Assets to Protect
- **Sensitive Data:** {e.g., Financial records (Firefly III), PDFs (Paperless-ngx), family photos (Immich), `.env` secrets, API keys}
- **Compute / Infrastructure:** {e.g., Pop!_OS host (`192.168.2.17`), Docker socket, backup drives}

## 2. Trust Boundaries
- **Boundary 1 (Public Internet -> Edge):** {e.g., Cloudflare Tunnel / HTTPS 443}
- **Boundary 2 (Personal Tailnet -> Host):** {e.g., Tailscale WireGuard mesh}
- **Boundary 3 (LAN -> Host):** {e.g., Home Wi-Fi devices, including MDM-managed work phone}
- **Boundary 4 (Host -> Cloud Storage):** {e.g., `rclone` -> Google Drive API}

## 3. STRIDE Threat Analysis

| ID | STRIDE Category | Threat / Attack Scenario | Boundary | Likelihood | Impact | Mitigation / Control | Residual Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-01** | Spoofing | Unauthorized user logs into exposed web app | Boundary 1 | Medium | High | Enforce Cloudflare Access (email OTP allowlist) + MFA | Low |
| **T-02** | Tampering | Compromised container alters backup files or host | Boundary 3 | Low | Critical | Read-only volume mounts where possible; `rclone copy` (no destructive sync to cloud) | Low |
| **T-03** | Repudiation | Unlogged admin changes or data deletion | All | Low | Medium | Retain `rclone` / Docker / access logs; Git audit trail for configs | Low |
| **T-04** | Information Disclosure | `.env`, API tokens, or PII synced to GitHub or Google Drive | Boundary 4 | Medium | Critical | Explicit `--exclude` lists, `.gitignore`, secret rotation on accidental paste | Low |
| **T-05** | Denial of Service | Large uploads/abuse exhaust disk or cloud quota | Boundary 1 / 4 | Medium | Medium | Rolling-year filter, quota guard, rate limiting / Access auth | Low |
| **T-06** | Elevation of Privilege | Mixing personal services onto employer-managed MDM device | Boundary 3 | Low | Medium | Do not bypass MDM VPN blocks; isolate work phone to LAN-only if needed | Low |

## 4. Residual Risk Sign-Off
- **Accepted Risks:** {List any risks intentionally accepted and why}
- **Review Trigger:** {Re-run when adding a new exposed service, third-party integration, or user}
