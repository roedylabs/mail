# Security policy

Roedy Mail is archived and no longer maintained. **No version receives security fixes anymore**, not even the last release v0.5.0. Its successor is [Roedy Webmail](https://github.com/roedylabs/webmail), which runs behind [Roedy Hub](https://github.com/roedylabs/hub).

## Supported versions

| Version | Supported |
|---|---|
| 0.5.0 (last release) | ❌ |
| older releases | ❌ |

## Reporting a vulnerability

Vulnerabilities in Roedy Mail are no longer fixed, and reports to this repository are no longer handled.

Roedy Hub took over parts of Roedy Mail's code, and Roedy Webmail succeeds it. If a vulnerability you find in Roedy Mail may also affect one of them, report it privately to that project as its security policy describes – never via public issues, pull requests or discussions:

- Roedy Hub: [security policy](https://github.com/roedylabs/hub/security/policy) · [report a vulnerability](https://github.com/roedylabs/hub/security/advisories/new)
- Roedy Webmail: [security](https://github.com/roedylabs/webmail/security)

## Notes for operators

- Existing installations keep working, but vulnerabilities found from now on will not be fixed. Do not set up new installations; plan to move to Roedy Webmail and Roedy Hub once they are released.
- Until then, stay on v0.5.0 and keep the host, the reverse proxy and Stalwart up to date.
- Secrets do not belong in the repository or in images: use `ROEDY_SECRET_KEY` or `ROEDY_SECRET_KEY_FILE`, or back up the key `/data/secret.key` (mode 0600) created on first start. The key is deliberately not part of the app backups.
- The reverse proxy terminates TLS; only set `ROEDY_TRUST_PROXY` when a trusted proxy sits in front.
- Anyone who can read the container logs can set up an instance that is not yet set up with the setup token. The token becomes invalid with the first administrator.
