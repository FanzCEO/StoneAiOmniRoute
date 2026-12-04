# Security — stoneai-omniroute-intel-20261110

## Reporting Vulnerabilities
Report security issues to support@fanzunlimited.com. Do not open public issues.

## Secrets Management
- All secrets stored in environment variables
- No credentials in source code
- Use Infisical for centralized secret management

## Authentication
- Follow FANZ security standards (ch.195)
- Parameterized queries only
- Rate limiting on auth endpoints

## Dependencies
- Run `npm audit` regularly
- Keep dependencies updated
- Review Dependabot PRs before merging
