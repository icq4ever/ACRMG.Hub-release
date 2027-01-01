# Changelog

What changed in ACRMG Hub, for the people who use it. The newest version is at the top. The installers are on the
[releases page](https://github.com/icq4ever/ACRMG.Hub-release/releases).

The layout follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.11-beta] - 2027-01-02

### Fixed

- **Installing stopped with "Could not find file ... T_RallyWales.uasset"** on stages of a location with a logo of its own but no tile picture of its own. Install such a stage again.

## [0.1.10-beta] - 2027-01-02

### Added

- **Downloads and installs can be paused.** When a serious problem is found in a stage or in a version of this app, the hub can stop new downloads and installs, and the app shows why. Stages you have installed are not touched.
- **The app tells the hub its own version number**, so that an unsafe version can be asked to update.

### Fixed

- **Stages made by others are safer to open.** Names are only ever shown as text, and the window stays on the app's own page.
- **Stages no longer go out of the game** when you choose another work folder.
- **Cancel while installing or removing a stage** no longer leaves the game and the app out of step.
- **Other mods:** a stage mod with `[ ]` in its file name no longer stops the install, and rally plates from other mods stay on the cars.
- **When some of the game's files cannot be extracted**, the install stops there and says what to check.
- **The marks of a location stay in line.** The supporters' sign is at the left of a card, and the others are at its right. In the list it has a column of its own.

## [0.1.9-beta] - 2026-12-31

### Fixed

- **Installing stopped with "the level's actor list is not in its data"** on some stages with many spectators. The stages were right, the spectators' voices were written in the wrong place. Install such a stage again.

## [0.1.8-beta] - 2026-12-31

### Fixed

- **Installing stopped with "distance calls became a row"** on stages with many crests, jumps or other calls without a corner. The stages were right, the check after the build was not.
- **Stages on La Réunion** have France's flag in the game's menu, and the sky of their own time zone.

## [0.1.7-beta] - 2026-12-31

### Fixed

- **Installing next to a launcher or mod manager that merges the stage mods' menus** (seen with an `AcrLauncherTables_9_P` file in the game) stopped with "registry build / verify failed: nothing was installed", when you had stages from ACRMG or the hub already. It installs now, and the other mods' stages stay in the menu.

## [0.1.6-beta] - 2026-12-31

### Added

- **Living spectators:** the spectators beside the road move and can be heard, as on the game's own stages. For stages exported with ACRMG 0.14.0-beta or later, unless their maker turned it off. Stages from older files keep their still spectators.

### Changed

- **Installing is faster** when you have stages with variants, such as a reverse. Every install checks all your installed stages, and that check now takes seconds where it took up to a minute for each of those. It still checks the same things.
- Problems with the app now go to [its own issues page](https://github.com/icq4ever/ACRMG.Hub-release/issues). The terms of use say so too.

## 0.1.5-beta - 2026-12-30

### Added

- **Drive:** opens the game straight at an installed stage. Choose the variant, car, time and weather first. The button is on the cards, in the list and on a location's page.
- **Recommended:** locations the hub recommends have a badge, and **Recommended only** shows just those.
- **Supporter stages** can be filtered in Browse, and have a ribbon on the map.
- **Credits:** one click copies a location's credits and licence, for the description of a video or stream.
- **Refresh:** a button beside Map, Cards and List reads the hub again. The app also does so by itself while it is open, so new versions and changed names show without a restart.
- The installer can put a shortcut on the desktop.

### Changed

- "Pack" is now called what it is: the file is an **.acrmgpack file**, and what you share are **stages**. **My packs** is now **My stages**. The word was too easily mistaken for the game's `.pak` files. The files themselves have not changed.
- **Sharing during the beta:** only approved stage makers can register new locations (sets of stages). To ask for approval, write to hub@acrmg.com. New versions of locations already on the hub need no approval.
- **Terms of use:** they now name the approval above, and that a licence key comes with each payment of €5 or more on Ko-fi. They say ".acrmgpack file" in place of "pack".
- The list uses the width of the window, with the same columns in Browse and Installed.
- The cards beside the map are easier to read.
- Your account shows until when your licence key is valid, or that it has no end date.
- Sharing a stage is explained in three steps, with the setting your file needs so that others can download it.

### Fixed

- A licence's last day was shown one day early in time zones behind UTC, such as those of the Americas.
- When the hub's limit of new locations a day is reached, the app now says so in your language.
- When a location is blocked on the hub, the app says so in your language.

## 0.1.4-beta - 2026-12-30

### Fixed

- On some PCs the globe and the maps did not appear.
- When a PC cannot draw the map for another reason, the app tells you why. Cards and List work without it.

## 0.1.3-beta - 2026-12-30

### Added

- **Ratings:** log in and rate a location you installed, with a comment if you like. The average is on the map, the cards and the list.
- **Sorting** by rating, length or country.
- The app tells you when a new version is out. Older versions do not.
- The version is in the window's title.

### Fixed

- The elevation graph of reverse stages.

## 0.1.2-beta - 2026-12-30

### Changed

- A licence key now belongs to your hub account. Enter it once; on another PC, just log in.

## 0.1.1-beta - 2026-12-30

### Added

- For authors: a new version of a location that is on the hub already is shown as an update, with a button to register it.

## 0.1.0-beta - 2026-12-30

The first beta, for testers.

[0.1.11-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.11-beta
[0.1.10-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.10-beta
[0.1.9-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.9-beta
[0.1.8-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.8-beta
[0.1.7-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.7-beta
[0.1.6-beta]: https://github.com/icq4ever/ACRMG.Hub-release/releases/tag/v0.1.6-beta
