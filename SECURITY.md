# Security Policy

Security is important across the projects maintained in this portfolio. This policy explains how to report a vulnerability and how sensitive information should be handled.

## Supported scope

This repository is a portfolio and documentation repository. It does not currently provide a production service or define a guaranteed security-support period.

For a vulnerability affecting a specific project, identify the relevant project repository, affected version or commit, and the impact. Project-specific security support will depend on that project's development and release status.

## Reporting a vulnerability

Please report suspected vulnerabilities privately by email:

**[olangevans@gmail.com](mailto:olangevans@gmail.com)**

Include, where possible:

- A clear description of the suspected vulnerability.
- The affected repository, project, file, version or commit.
- Steps to reproduce the issue in a safe test environment.
- The potential security impact.
- Any suggested mitigation.

Please do not disclose the vulnerability publicly before a fix or coordinated disclosure has been discussed. Do not include real passwords, access tokens, private keys, personal data or other secrets in the report.

## Credential and data handling

Never commit any of the following to a public repository:

- Passwords, API keys, access tokens, private keys or certificates.
- Database credentials or production connection strings.
- Personal, confidential, customer or learner records.
- Private configuration files containing secrets.
- Financial account credentials or broker login details.

Use environment variables and untracked local configuration files for sensitive settings. Add secret-bearing files to the Git ignore rules. If a secret is exposed, revoke or rotate it immediately; deleting it in a later commit does not make the exposed credential safe.

## Safe development practices

- Use demo or test environments when experimenting with integrations.
- Validate and sanitise user-supplied data.
- Apply appropriate authentication and authorisation before handling protected data.
- Keep dependencies and frameworks updated.
- Avoid publishing private data in screenshots, logs, sample databases or issue reports.
- Review repository contents before every public push.

## Response expectations

A report will be reviewed when received. No fixed response or remediation timeframe is promised. The reporter may be contacted for clarification or additional reproduction details.

Thank you for helping keep these projects and their users safer.
