# Security Policy

## Scope

These skills are defensive workflow documents. They are intended to help people build and review their own applications more safely.

Do not use this repository to:

- attack third-party systems;
- bypass access controls;
- harvest credentials;
- scan systems without authorization;
- publish secrets or private data.

## Reporting a Problem

If you find a private credential, sensitive data, or unsafe instruction in this repository, please open a GitHub issue with a minimal description.

Do not paste the secret itself in the issue. Describe the file and the surrounding context instead.

## Secret Handling

If you accidentally committed a real secret in a fork or derivative project:

1. revoke or rotate the secret immediately;
2. remove it from the current files;
3. inspect Git history;
4. assume the secret may have been copied;
5. prefer a real secret manager for future projects.

