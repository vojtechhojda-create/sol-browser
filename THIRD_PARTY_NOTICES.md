# Third-party notices

## Upstream: Firefox / Gecko

Sol patches modify the Firefox ESR source tree (tag `FIREFOX_153_8_0esr_RELEASE`).
That tree is licensed under the Mozilla Public License 2.0 and bundles many
third-party components, each under its own license. Their notices are part of
the upstream tree (for example `toolkit/content/license.html` and the
`third_party/` directories) and are carried into every Sol build.
Sol build artifacts must keep these notices.

## Added by Sol patches

The patch series adds Sol-authored code and assets (branding, themes, the
`about:sol` page, the New Tab styling, the Sol Ad Block extension). Files
added by the patches carry the MPL 2.0 header.

## Open items (to be confirmed by the maintainer)

- `browser/extensions/sol-adblock/extension/lists/domains.txt` (added by patch
  0005): the origin and license of this domain list are not documented in the
  patch. Record its source and license here before any public release.
- Fonts, logo and icon assets: confirm that every asset in `browser/branding/sol`
  is Sol-authored or has a compatible license.

This file must be updated whenever a patch adds or bundles third-party code,
fonts, images or data.
