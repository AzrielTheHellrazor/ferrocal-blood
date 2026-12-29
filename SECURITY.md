# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `0.1.x` / `main` | Yes |

## Reporting a Vulnerability

`ferrocal-blood` is a pure-Blood scientific library (`caps: []`, zero FFI) with a local CLI (`ferrocal_cli`).

If you discover a security issue (for example, a parser crash, unbounded memory allocation on untrusted `.tdb`/`.dat`/`.json` inputs, or unexpected file access in the CLI):

1. Open a private security advisory via GitHub's **Security -> Advisories -> Report a vulnerability** page on `https://github.com/AzrielTheHellrazor/ferrocal-blood/security/advisories/new`.
2. Include a minimal reproducing input file or test case and the Blood toolchain version (`blood --version`).
3. Do not disclose the issue publicly until a fix has been released or coordinated.

You will receive an acknowledgment within 72 hours.
