<p align="center">
  <img src="psos-symbol.png" width="84" alt="">
</p>

# PlaySpectrum OS (PSOS)

**PlaySpectrum OS is an Arch Linux gaming distribution designed to install directly on your PC and boot into Lumen.** Pick up a controller, choose your profile, and browse PC games and console collections from the couch.

**In development** · [Tour Lumen](#tour-lumen) · [Testing status](#testing-status) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md) · [Share feedback](#share-feedback)

![Lumen Home on Linux showing a PC campaign and three Game Boy Advance titles](lumen-home-linux.png)

*Lumen Home running on Linux with a test profile. The selected PC game still needs setup.*

**No public installer yet.** This repository is a preview. [Request a test for your PC, game, or controller](https://github.com/Bryantad/PlaySpectrum-OS/issues/new?template=test-request.yml).

## Tour Lumen

- **Home** keeps your recent games, the Store, Game Library, and Settings together. Each player gets their own profile, preferences, and recent games.
- **Game Library** brings together Steam installs, local PC games, and console titles. Search by name, pick cover art, and check what each game needs to run.
- **Emulator collections** let you browse by console and adjust settings for each system.
- **Control Center** puts sound, network settings, downloads, and notifications within reach.
- **Controller profiles** save player assignments and calibration. Available controls vary by emulator.

### RetroNetwork+

RetroNetwork+ is the social hub for retro gaming on PSOS. Use one ID to add friends, chat in a party, and take turns in the Live Arcade on your local network.

We're working to bring online multiplayer back to classic games, one title at a time. [See how Live Arcade works](RETRO_NETWORK_PLUS.md).

![RetroNetwork+ Home in Lumen with Arcade, friends, and party controls](retronetwork-plus.png)

*RetroNetwork+ Home in the offline Windows showcase.*

#### Live Arcade

| Arcade lobby | Live cabinet |
| --- | --- |
| [![Night Shift Arcade and Skyline Social in the room browser](arcade-lobby.png)](arcade-lobby.png) | [![Signal Catch with Player 2 at the controls, Player 1 in line, and chat open](live-arcade.png)](live-arcade.png) |
| Browse rooms in the Windows showcase. Players here are simulated. | Player 2 takes a turn in Signal Catch while Player 1 waits. We ran both clients on one Windows PC. |

### Windows interface preview

The Windows preview shows Lumen with **63 games from a local collection across 11 platforms**. Game sessions and system actions are simulated.

| Game Library | Emulator shelf |
| --- | --- |
| [![Game Library with search, platform filters, and cover art](library-windows-preview.png)](library-windows-preview.png) | [![PlayStation 2 titles above the console selector](emulators-windows-preview.png)](emulators-windows-preview.png) |

## Testing status

| Test | What we observed |
| --- | --- |
| [Installed boot in QEMU](first-boot-linux.png) | PSOS booted from its installed virtual disk into Lumen Home. |
| [OpenTTD overlay in a Linux guest](lumen-openttd-linux.png) | The Control Center appeared over the running game in Gamescope. It opened and closed automatically. This was not a controller-input test. |

**Physical hardware:** An earlier internal test build booted on a Ryzen 9 3900X / GeForce RTX 5060 Ti desktop. That was a separate build and does not verify a complete installation or gameplay setup for this preview.

**Still to verify on a physical PC:** Installation and reboot on physical storage, display and controller behavior, and the full Guide-button loop: open Lumen over a running fullscreen game, navigate without sending inputs to the game, then close the menu and regain game control.

A game appearing in the library doesn't guarantee compatibility. You'll need your own games and any required firmware, BIOS files, or keys.

[Hardware tests](HARDWARE.md) · [Game and emulator compatibility](COMPATIBILITY.md) · [Changelog](CHANGELOG.md)

## Share feedback

**What would you play on PSOS?** [Suggest a game, controller, or PC to test](https://github.com/Bryantad/PlaySpectrum-OS/issues/new?template=test-request.yml). You can also [report a bug or request a feature](https://github.com/Bryantad/PlaySpectrum-OS/issues/new/choose).

For security concerns, [report privately](SECURITY.md).

## License

Lumen and RetroNetwork+ are proprietary. Their source code is private. This repository shares documentation and screenshots.

[Rights notice](LICENSE.md) · [Branding and media](BRANDING.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)
