# Security policy

Sol Browser is in early alpha. Only the latest commit on `main` and the latest
build are considered supported.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.

Use GitHub private vulnerability reporting: **Security -> Report a vulnerability**
on this repository. Include the affected version or commit, steps to reproduce,
and the impact you expect.

Vulnerabilities in upstream Firefox/Gecko code should also be reported to
Mozilla (https://www.mozilla.org/security/).

## Scope

In scope: the Sol patches in this repository, the build workflow, and
Sol-specific components (Sol Ad Block, `about:sol`, and future Sol Sync,
ProxyLink and updater code). Sol Sync and the updater must follow the
cryptographic requirements of their design documents before release.
