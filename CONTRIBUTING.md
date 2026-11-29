# Contributing

Sol Browser is developed as a numbered patch series on top of Firefox ESR 153.8.

## Rules

- Base: tag `FIREFOX_153_8_0esr_RELEASE`.
- Patch `0000` is a build fix applied with `git apply`. Patches `0001` and later
  must be valid `git am` patches (`git format-patch`) and apply with `git am --3way`.
- Write patches one at a time. Each patch description lists the changed files,
  the reason, and how it was verified.
- Read the ESR 153.8 code first. Do not guess about upstream behavior.
- Do not change `.github/workflows/sol-build.yml` without maintainer approval.
- Do not add Mozilla history or the upstream source tree to this repository.
- Do not add third-party code or assets without updating `THIRD_PARTY_NOTICES.md`.

## Before opening a pull request

1. Apply the full series to a clean `FIREFOX_153_8_0esr_RELEASE` checkout.
2. Run the Sol build workflow with `apply_sol_patches = true`.
3. Describe how you verified the change.

By contributing you agree that your contribution is licensed under MPL 2.0.
