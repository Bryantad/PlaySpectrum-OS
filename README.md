<p align="center">
  <img src="psos-symbol.png" width="84" alt="">
</p>

# PlaySpectrum OS (PSOS)

**An Arch Linux gaming distribution for the living room.** Lumen brings PC games and console collections together on one home screen. Switch profiles, browse your library, and open the Control Center for sound, network, and session controls.

**In development** · [Tour Lumen](#tour-lumen) · [Testing status](#testing-status) · [Share feedback](#share-feedback)

![Lumen Home on Linux showing a PC campaign and three Game Boy Advance titles](lumen-home-linux.png)

*Lumen Home running on Linux with a test profile. The selected PC game still needs setup.*

## Tour Lumen

- **Lumen Home** puts recent games, the Store, Game Library, and Settings on one shelf. Each local profile keeps its own recent games and preferences.
- **Game Library** brings together Steam installs, local PC games, and console titles. Search by name, choose a cover, or open a game's details to check its runtime and setup requirements.
- **Emulator collections** group games by system. Press **Down** on Home to browse consoles, then choose a system to see its games and settings.
- **Lumen Control Center** opens with **F1** in the shell. Check downloads, adjust sound, view notifications, or switch back to Home.
- **Controller profiles** save player assignments and calibration. Available controls vary by emulator.

### Windows interface preview

These two views use PSOS Qt components and a snapshot of **63 local titles across 11 platforms**. Game sessions and system actions are simulated.

| Game Library | Emulator shelf |
| --- | --- |
| [![Game Library with search, platform filters, and cover art](library-windows-preview.png)](library-windows-preview.png) | [![PlayStation 2 titles above the console selector](emulators-windows-preview.png)](emulators-windows-preview.png) |

## Testing status

**Can I install PSOS?** This repository is a preview of the project. The source tree and installer are not included here. These captures show two separate Linux development tests.

| Installed system in QEMU | Lumen over OpenTTD |
| --- | --- |
| [![First boot into Lumen Home with an empty recent games shelf](first-boot-linux.png)](first-boot-linux.png) | [![The passive Lumen Control Center over an OpenTTD map in Gamescope](lumen-openttd-linux.png)](lumen-openttd-linux.png) |
| A networked test installation booted from its virtual disk and reached Home using Weston. | A separate Linux test displayed Lumen over a running game under Gamescope. The menu opened and closed automatically. |

**Next hardware test** — Open Lumen with the Guide button, navigate without sending input to the game, then close the menu and confirm the player regains control.

A game appearing in the library does not establish compatibility. Bring your own games and any required firmware, BIOS files, or keys. PSOS does not include commercial games or proprietary system files.

## Share feedback

Which game, controller, or handheld would you like to see tested? [Open a GitHub issue](https://github.com/Bryantad/PlaySpectrum-OS/issues/new) with the model or title and what you want to try.

If you have a development build, include the build revision, hardware or VM, graphics driver, and steps to reproduce the issue. For a game report, include the runtime version and how far you got. Remove account details and personal file paths from screenshots and logs.

## License

PSOS code is licensed under the MIT License. Third-party software, game names, and artwork belong to their respective owners.
