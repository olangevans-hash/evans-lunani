# Project Release Checklist
Use this checklist before presenting a project as released or production-ready.

## Scope and accuracy
- [ ] README describes the actual application and intended users.
- [ ] Implemented features are separated from planned features.
- [ ] Known limitations are disclosed.
- [ ] No invented customer ratings, testimonials or performance claims appear.

## Security and privacy
- [ ] No passwords, API keys, tokens, private keys or personal records are committed.
- [ ] Environment-specific settings are externalised.
- [ ] Debug mode and development-only settings are disabled for production.
- [ ] Authentication and authorisation have been reviewed where applicable.
- [ ] User input and uploaded files are validated where applicable.
- [ ] Dependencies and known vulnerabilities have been reviewed.

## Setup and operation
- [ ] Supported language and framework versions are documented.
- [ ] Installation instructions have been tested from a clean environment.
- [ ] Required environment variables are documented with safe example values.
- [ ] Database setup and migrations are documented.
- [ ] Start-up and deployment instructions are accurate.

## Quality assurance
- [ ] Automated tests have been run and results recorded.
- [ ] Critical user journeys have been manually checked.
- [ ] Error states and empty states have been considered.
- [ ] Accessibility and responsive layouts have been reviewed where applicable.
- [ ] Screenshots or demo links show the real implementation.

## Release
- [ ] A meaningful version or release note is prepared.
- [ ] Licence is clear.
- [ ] Security reporting instructions are available.
- [ ] The repository has no unrelated generated files or local databases.
