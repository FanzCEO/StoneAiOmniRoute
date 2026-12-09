# Deployment — stoneai-omniroute-intel-20261110

## Prerequisites
- Node.js 20+ (or appropriate runtime)
- Git

## Build
```bash
npm install
npm run build
```

## Environment
Copy `.env.example` to `.env` and fill in required values. Never commit `.env`.

## Deploy
Deploy via the configured CI/CD pipeline or manually per platform requirements.

## Rollback
Revert to previous commit and redeploy. Keep backups of working state.
