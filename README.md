# Create: Astral

[![Mod Loader](https://img.shields.io/badge/Mod%20Loader-Fabric-blue?style=for-the-badge "Fabric")](https://fabricmc.net/use/installer/)
[![CurseForge Downloads](https://img.shields.io/curseforge/dt/681792?style=for-the-badge&logo=curseforge&color=%23F16436)](https://www.curseforge.com/minecraft/modpacks/create-astral)
[![Discord](https://img.shields.io/discord/813762487253860373?style=for-the-badge&logo=discord&label=Discord%20server&color=%235865F2)](https://info.createastral.uk/discord)

Welcome to the official Git repository for the Create: Astral modpack.

Suggestions and Bugs should go in [Issues](https://github.com/Laskyyy/Create-Astral/issues), be as detailed as possible, so things can be easy to add or fix!

This repository does not include mods, only metadata files which are used when compiling the pack for CurseForge. This is done to make the modpack more Git-friendly.

> [!IMPORTANT]
> **Please read the [contributor wiki](https://github.com/Laskyyy/Create-Astral/wiki) before starting on any contributions!**

## Translating Create: Astral

The modpack is currently being translated using [Shortrail Translate](https://translate.shortrail.uk/engage/create-astral-modpack/), a web tool designed to ease translating for both developers and translators. Please get involved if you can!

### Translation status

[![Translation status](https://translate.shortrail.uk/widget/create-astral-modpack/multi-auto.svg)](https://translate.shortrail.uk/engage/create-astral-modpack/)

> [!TIP]
> If your language is missing, please get in contact with us in our [Discord server](https://info.createastral.uk/discord), and we'll get it set it up.

> [!NOTE]
> You will need either a GitHub account or a Shortrail account in order to contribute translations.

## Useful documents on this repository

- [Changelog](CHANGELOG.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [License](LICENSE.md)
- [Code style guidelines](CODE_STYLE.md)

## External resources this repository uses

- [packwiz](https://packwiz.infra.link/) - used in constructing the modpack from this lightweight repository into a launchable instance, as well as managing mod updates.
- [Shortrail Translate](https://translate.shortrail.uk) - an instance of [Weblate](https://weblate.org), hosted by a Create: Astral developer, used for managing translations.

This section may not be complete - if there are other external resources used within this repository that should be credited, please open a Pull Request with updates to this file.

## Other interesting links

- [Official Discord server](https://info.createastral.uk/discord)
- [Curseforge page](https://www.curseforge.com/minecraft/modpacks/create-astral)

## Automatic Builds

This repository is configured to automatically build the client and server pack via GitHub actions.
The [serverpack](serverpack) folder gets special treatment in this, as its contents get lifted to the
root directory during this build phase
