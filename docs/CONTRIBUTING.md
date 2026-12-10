# Contributing

The canonical contribution guide for this repository lives at the repo root:
[`CONTRIBUTING.md`](../CONTRIBUTING.md). This file is the `docs/` entry point
required by the Perfect Repo standard (§5) and summarizes the commands that
guide defines, verified against `package.json` in this tree.

## Repository identity

- This tree is the StoneAI OmniRoute intelligence mirror
  (`FanzCEO/StoneAiOmniRoute`, branch `release/v3.8.51`, package `omniroute`
  version `3.8.51`).
- Upstream OmniRoute is MIT-licensed (`LICENSE`, Copyright (c) 2026
  diegosouzapw). StoneAI-specific additions are covered by
  [`FANXORA-NOTICE.md`](../FANXORA-NOTICE.md); upstream MIT rights are not
  changed by that notice.

## Setup and commands (from `package.json`)

Prerequisites per the root guide: Node `>=22.22.3 <23` or `>=24.0.0 <27`,
npm 10+.

```bash
npm install
cp .env.example .env        # fill in; never commit .env
npm run dev                 # development server (default port 20128)

npm run build               # production build
npm run lint                # eslint
npm run test:unit           # unit tests (node:test via tsx)
npm run test:scoped         # scoped tests via scripts/quality/test-scoped.sh
npm run typecheck:core      # core TypeScript check
```

`JWT_SECRET` and `API_KEY_SECRET` must be generated locally (see the root
guide); they are never committed.

## Branch / PR flow

Follow `docs/ops/BRANCHING_MODEL.md` and
`docs/ops/CONTRIBUTION_GOLDEN_PATH.md` in this tree, and the pull request
template at `.github/pull_request_template.md`. CI workflows under
`.github/workflows/` already run the repo's lint/test/typecheck gates; this
standardization pass adds no new workflow.

## Related docs

- Architecture: [`ARCHITECTURE.md`](ARCHITECTURE.md) and
  [`architecture/REPOSITORY_MAP.md`](architecture/REPOSITORY_MAP.md)
- Environment variables: [`reference/ENVIRONMENT.md`](reference/ENVIRONMENT.md)
  (names are also in [`.env.example`](../.env.example))
- Security: [`SECURITY.md`](SECURITY.md) in this folder
