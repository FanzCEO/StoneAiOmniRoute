# Security

The canonical security policy for this repository lives at the repo root:
[`SECURITY.md`](../SECURITY.md). This file is the `docs/` entry point required
by the Perfect Repo standard (§5); the summary below matches that policy and
the code in this tree. Where the two disagree, the root policy governs.

## Reporting a vulnerability

Do **not** open a public issue. Report through GitHub Security Advisories for
the upstream project, as directed in the root `SECURITY.md`
(https://github.com/diegosouzapw/OmniRoute/security/advisories/new), with a
description, reproduction steps, and potential impact. Response targets and
supported versions (3.8.x active) are listed in the root policy.

## Authentication and secret-handling surface (as implemented)

- Dashboard login uses password auth with JWT tokens in HttpOnly cookies;
  API-key auth is HMAC-signed. Provider OAuth uses PKCE where supported.
  See the root policy and `docs/architecture/AUTHZ_GUIDE.md`.
- Route-guard tiers classify routes as PUBLIC / CLIENT_API / MANAGEMENT
  (`docs/security/ROUTE_GUARD_TIERS.md`).
- Secrets are supplied only via environment variables (`.env`, created from
  `.env.example`); `.env*` files are gitignored except the `*.example`
  templates. Never commit a real credential or paste one into an issue.
- A secrets check exists in the repo tooling (`npm run check:secrets`,
  `scripts/check/check-secrets.mjs`) and gitleaks config (`.gitleaks.toml`).

## License boundary

Upstream code is MIT (`LICENSE`). StoneAI-specific integration material is
proprietary FanXora material per `FANXORA-NOTICE.md`; that notice does not
restrict rights granted by the upstream MIT license.
