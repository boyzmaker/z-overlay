# Z

A small overlay for Dota 2's Midway of Madness (Dark Carnival), by BYZE.

**Website and download: https://boyzmaker.github.io/z-overlay/**

- **Run**: pick your hero, loadout, souvenir and role, and get a build plan with the reasons for it
- **Augments for your souvenir**, with pictures and the numbers for every rarity, and a list of every augment in the game
- **Upgrade trees** for all 31 heroes
- **Shuffle tracker** that starts by itself and follows the prizes in Mystery Shuffle
- **Scan** that reads the game picture to fill in what it can

Z only looks at the picture of the game window and Dota's official Game State Integration. It doesn't read the game's memory or change its files, except for adding the Game State Integration config if you press that button.

## Install

1. Download `Z.exe` from the [latest release](../../releases/latest) and put it in a folder of its own.
2. Open it. Windows may warn that the program is unknown, because it isn't signed.
3. Z sits in the system tray. Right-click its icon for the menu.

| Key | What it does |
| --- | --- |
| F8 | Show or hide Z |
| Home | Scan the game |
| F7 | Start or stop the shuffle tracker by hand |

You can change the keys in Settings. If they don't work in Dota, Steam is probably running as administrator; Z says so and offers a fix.

## Updates

Z checks for a new release when it starts and offers an **Update now** button. You can also check, or turn this off, in Settings.

[What's new in each version](CHANGELOG.md).

See [THIRD_PARTY.md](THIRD_PARTY.md) for credits.
