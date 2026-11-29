# Sol Browser

**Light for the web.**

Sol Browser is an independent web browser built on the Gecko engine
(Firefox ESR 153.8). It is not a theme or a set of CSS tweaks on top of
Firefox: Sol is developed as its own product, with its own identity, UI,
sync, updater, installer and ProxyLink integration. Many of these parts are
still planned (see [Status](#status)).

Sol Browser is **not affiliated with, endorsed by or sponsored by Mozilla**.
"Firefox" and "Mozilla" are trademarks of the Mozilla Foundation.

## This repository

This repository does **not** contain the browser source tree. It contains the
**Sol patch series** and the build workflow. The build fetches the upstream
tag `FIREFOX_153_8_0esr_RELEASE` from
[mozilla-firefox/firefox](https://github.com/mozilla-firefox/firefox) and applies
the patches in `sol-patches/` on top of it.

```
sol-patches/            numbered patch series (0000 = build fix, 0001+ = Sol)
.github/workflows/      sol-build.yml - Windows build via GitHub Actions
```

Patch rules:

- `0000` is applied with `git apply` (build fix, not a Sol feature).
- `0001` and later are applied in order with `git am --3way`.

This is a standalone repository (not a GitHub fork) with its own history.

## Building

Builds run in GitHub Actions: **Actions -> Sol Windows build -> Run workflow**.

| Input | Meaning |
| --- | --- |
| `apply_sol_patches` | `false` builds unmodified ESR first, `true` applies the Sol series and uses `browser/branding/sol` |
| `upstream_tag` | upstream Firefox tag, default `FIREFOX_153_8_0esr_RELEASE` |
| `rust_version` | Rust toolchain pin after bootstrap, empty keeps what bootstrap installs |

The output is a ZIP package (`sol-windows-package` artifact) produced by
`./mach package`. An installer is not built yet.

## Status

Early alpha. Patches 0000-0010 are the current series: build fix, branding,
built-in themes, Sol Ad Block, `about:sol` welcome page, settings, and the Sol
New Tab page. Everything else is planned and not implemented.

## License

Sol patches are licensed under the [Mozilla Public License 2.0](LICENSE),
the same license as the upstream code they modify. See [NOTICE](NOTICE) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
