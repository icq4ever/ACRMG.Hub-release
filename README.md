# ACRMG Hub: downloads

> **This repository is only for distributing the ACRMG Hub app.** It holds the Windows installers and the terms of use, not the app's source code. The "Source code" archives GitHub adds to each release contain only this page, the changelog and the terms.

**ACRMG Hub** is a free Windows app that finds, downloads and installs community-made stages for Assetto Corsa Rally.

**[Download the installer](https://github.com/icq4ever/ACRMG.Hub-release/releases)** · [How to use it](https://hub.acrmg.com/en/guide) · [What is new](CHANGELOG.md) · [Terms of use](TERMS.md) · [Privacy](https://hub.acrmg.com/en/privacy)

The app is in beta: expect rough edges.

## What you need

- Windows
- Your own copy of Assetto Corsa Rally
- [PowerShell 7](https://aka.ms/powershell), which is free. The app tells you if it is missing.
- Several GB of free space, best on the drive the game is on

## Install

1. Download `ACRMGHub-<version>-windows-x64-setup.exe` from the [releases page](https://github.com/icq4ever/ACRMG.Hub-release/releases). Do not take it from anywhere else.
2. Run it, choose your language and accept the terms. No administrator rights are needed. `.acrmgpack` files then open in the app with a double click.
3. The installer is not signed yet, so Windows may warn you. If the file came from this page, click **More info**, then **Run anyway**.

To check the file first, compare its SHA-256 with the one in the release notes:

```powershell
Get-FileHash .\ACRMGHub-<version>-windows-x64-setup.exe
```

**Update:** close the app and run the newer installer. There is no need to uninstall the old version.

**Uninstall:** use Windows Settings, under Apps. Stages you installed stay in the game. To take them out, remove them in the app before you uninstall it.

## Terms in short

The full [terms of use](TERMS.md) apply. This is only a summary:

- The app is free. Do not sell it, pass on a changed version of it or offer it for download elsewhere; link to the releases page instead.
- Each `.acrmgpack` file belongs to its author. What you may do with it is what its licence says.
- `.acrmgpack` files for supporters are for your personal use only.
- Never pass on the game files the app makes (`.pak`, `.ucas`, `.utoc`): they hold the game's own content.
- The app, the hub and the stages come without warranty.

The English text is the binding one. Translations: [Deutsch](terms/de.md) · [Español](terms/es.md) · [Français](terms/fr.md) · [Italiano](terms/it.md) · [日本語](terms/ja.md) · [한국어](terms/ko.md) · [Polski](terms/pl.md)

The open-source software in the app keeps its own licences. They are in the app under **About** and in `LICENCES.txt` in its folder.

## Problems and requests

Please [open an issue here](https://github.com/icq4ever/ACRMG.Hub-release/issues). Issues are public: do not post your licence key or email address there.

Problems with the app that makes stages go to [ACR Map Generator's issues](https://github.com/icq4ever/ACRMapGenerator/issues).

To make stages of your own, see [ACR Map Generator](https://github.com/icq4ever/ACRMapGenerator).

---

ACRMG Hub is an independent project. It is not made, endorsed or supported by the makers or the publisher of Assetto Corsa Rally.
