# Security Policy

**MOODY MUSIC (`moodymusic-labs`)** takes the security of our audio streaming platform, developer APIs (`api.moodymusic.xyz`), developer portal (`labs.moodymusic.xyz`), and public SDK/plugin releases seriously.

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub Issues, Discussions, or Pull Requests.**

To report a security issue privately, use one of the following channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Open a private security advisory directly in the affected repository under the **Security → Advisories** tab.
2. **Direct Security Contact:** Email **[support@moodymusic.xyz](mailto:support@moodymusic.xyz)** with the subject prefix `[SECURITY]`.

### What to Include

- Affected repository, release tag (e.g., `v1.0.0`), endpoint, or SDK method
- Step-by-step reproduction instructions or a minimal proof of concept
- Potential security impact and any suggested remediation
- Whether any credentials or live user data were involved (never include real user tokens or production secrets in reports)

---

## Response Targets

| Milestone | Target SLA |
| :--- | :--- |
| Initial Acknowledgment | Within **48 hours** |
| Triage &amp; Severity Assessment | Within **5 business days** |
| Coordinated Fix &amp; Disclosure | Prioritized by severity (`Critical` / `High` expedited) |

---

## Scope & Safe Harbor

### In Scope

- `moodymusic-labs/Moody-SDK` (`@moodymusic/sdk`)
- `moodymusic-labs/MOODY-NODELINK` (`@moodymusic/nodelink-source`)
- `moodymusic-labs/MOODY-LAVALINK-PLUGIN` (`moody-lavalink-plugin`)
- Official public surfaces: `moodymusic.xyz`, `player.moodymusic.xyz`, `labs.moodymusic.xyz`, and `api.moodymusic.xyz`

### Out of Scope

- Automated vulnerability scanners generating high-volume traffic or denial-of-service attempts
- Social engineering, phishing, or physical attacks against personnel or infrastructure
- Issues caused by third-party user-hosted bot code or modified unofficial builds
- Reports containing exposed user secrets that were tested beyond minimal proof-of-concept validation

---

## Credential Hygiene

If you accidentally commit or paste a `mmd_live_*` / `mmd_test_*` API key, OAuth client secret, or bearer token into a public issue or PR:

1. **Revoke and rotate** the key immediately in **[labs.moodymusic.xyz](https://labs.moodymusic.xyz)**.
2. Contact **[support@moodymusic.xyz](mailto:support@moodymusic.xyz)** so maintainers can scrub sensitive references.
