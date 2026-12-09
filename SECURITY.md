# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
[Report a vulnerability](https://github.com/meysam81/submit-hackernews/security/advisories/new).
Do not open a public issue for one.

Say what you found, how to reproduce it, and what an attacker gains. Once a fix is released the
advisory is published, with credit if you want it.

## Scope

The code in this repository, the release binaries, the GitHub Action and the
`ghcr.io/meysam81/submit-hackernews` image. This tool handles a Hacker News username and password,
so anything that leaks, logs or sends them somewhere other than `news.ycombinator.com` is in scope.

Out of scope: refusals by Hacker News itself (rate limits, duplicate detection), findings that need
a compromised host or CI runner, and reports from automated scanners without a demonstrated impact.

Only the latest release is supported.
