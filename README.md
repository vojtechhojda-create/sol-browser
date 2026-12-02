<div align="center">
  <img src="sol-avatar-dark.png" alt="Sol Browser" width="128" />

# Sol Browser

**Light for the web.**

Sol Browser je nezávislý webový prohlížeč postavený na Firefox ESR 153.8 a Gecko.

[![Downloads](https://img.shields.io/github/downloads/vojtechhojda-create/sol-browser/total?label=Downloads&style=flat-square)](https://github.com/vojtechhojda-create/sol-browser/releases)
[![Stars](https://img.shields.io/github/stars/vojtechhojda-create/sol-browser?label=Stars&style=flat-square)](https://github.com/vojtechhojda-create/sol-browser/stargazers)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg?style=flat-square)](LICENSE)

</div>

## O projektu

Tento repozitář neobsahuje celý zdrojový strom Firefoxu. Obsahuje 
**číslo­vanou řadu patchů pro Sol** a workflow pro sestavení Windows verze.

Build načte upstream tag `FIREFOX_153_8_0esr_RELEASE` z projektu Mozilla Firefox a postupně na něj aplikuje patche ze složky `sol-patches/`.

> [!IMPORTANT]
> Sol Browser není spojený s Mozillou, ani není Mozillou podporovaný nebo schválený. Firefox a Mozilla jsou ochranné známky Mozilla Foundation.

## Funkce

- vlastní Sol branding, ikony a název
- Sol Dark, Sol Light a Sol Waves motivy
- vestavěný Sol Ad Block
- vlastní stránka `about:sol`
- vlastní Sol New Tab
- vlastní Sol menu, nastavení a styly rozhraní

## Stav projektu

> **Early alpha — projekt není určený jako primární prohlížeč.**

Aktuálně jsou implementovány branding, motivy, Ad Block, uvítací stránka a Sol New Tab. Finální instalátor, Sol Sync, updater a další plánované funkce jsou stále ve vývoji.

## Sestavení

Buildy probíhají přes GitHub Actions:

**Actions → Sol Windows build → Run workflow**

| Vstup | Význam |
|---|---|
| `apply_sol_patches` | `false` sestaví nezměněné ESR; `true` aplikuje Sol patche |
| `upstream_tag` | upstream Firefox tag, výchozí `FIREFOX_153_8_0esr_RELEASE` |
| `rust_version` | Rust toolchain, výchozí `1.99.1` |

Výsledek se objeví jako artefakt **`sol-windows-package`** – ZIP vytvořený příkazem `./mach package`.

## Jak fungují patche

- `0000-*` — buildovací oprava použitá přes `git apply`
- `0001-*` a další — Sol patche aplikované přes `git am --3way`

Patche se vždy aplikují ve správném číselném pořadí.

## Příspěvky a bezpečnost

- [Pravidla pro přispívání](CONTRIBUTING.md)
- [Bezpečnostní politika](SECURITY.md)
- [Report chyby](https://github.com/vojtechhojda-create/sol-browser/issues/new?template=bug_report.md)
- [Návrh funkce](https://github.com/vojtechhojda-create/sol-browser/issues/new?template=feature_request.md)

## Licence

Sol patche jsou vydané pod [Mozilla Public License 2.0](LICENSE).

Viz také [NOTICE](NOTICE) a [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
