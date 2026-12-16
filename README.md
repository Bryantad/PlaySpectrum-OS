<p align="center">
  <img src="PSOS_Orbit_Alpha/public/art/psos-symbol-transparent.png" width="84" alt="">
</p>

# PlaySpectrum OS (PSOS)

**An Arch Linux gaming distribution for the living room.** Lumen is the PSOS interface. Browse PC games and console collections from the couch, switch profiles, and open the Control Center for sound, network, and session controls.

**In development** · [Build the desktop shell](#build-the-desktop-shell) · [Testing status](#testing-status) · [Contribute](#contribute)

![Lumen Home on Linux showing a PC campaign and three Game Boy Advance titles](docs/screenshots/lumen-home-linux.png)

*Lumen Home running on Linux with a test profile. The selected PC game still needs setup.*

## A tour of PSOS

- **Lumen Home** puts recent games, the Store, Game Library, and Settings on one shelf. Each local profile keeps its own recent games and preferences.
- **Game Library** brings together Steam installs, local PC games, and console titles. Search by name, choose a cover, or open a game's details to check its runtime and setup requirements.
- **Emulator collections** group games by system. Press **Down** on Home to browse consoles, then choose a system to see its games and settings.
- **Lumen Control Center** opens with **F1** in the shell. Check downloads, adjust sound, view notifications, or switch back to Home.
- **Controller profiles** save player assignments and calibration. The [controller guide](docs/PSOS-UNIFIED-EMULATOR-CONTROLLERS.md) explains how each emulator uses them.

| Game Library | Emulator shelf |
| --- | --- |
| [![Game Library with search, platform filters, and cover art](docs/screenshots/library-windows-preview.png)](docs/screenshots/library-windows-preview.png) | [![PlayStation 2 titles above the console selector](docs/screenshots/emulators-windows-preview.png)](docs/screenshots/emulators-windows-preview.png) |

*Windows interface preview using PSOS Qt components and a snapshot of 63 local titles across 11 platforms. Game sessions and system actions are simulated.*

## Testing status

PSOS is a development project. **There is no recommended daily-use installer yet.** The safest way to explore the interface is to build the desktop shell in an existing Linux session.

| Installed system in QEMU | Lumen over OpenTTD |
| --- | --- |
| [![First boot into Lumen Home with an empty recent games shelf](docs/screenshots/first-boot-linux.png)](docs/screenshots/first-boot-linux.png) | [![The passive Lumen Control Center over an OpenTTD map in Gamescope](docs/screenshots/lumen-openttd-linux.png)](docs/screenshots/lumen-openttd-linux.png) |
| A networked test installation booted from its virtual disk and reached Home using Weston. | A separate Linux test displayed Lumen over a running game under Gamescope. The menu opened and closed automatically. |

Physical hardware testing is still in progress. The next controller test needs to show that the Guide button opens Lumen, that menu input stays out of the game, and that closing the menu returns control to the player.

A game appearing in the library does not establish compatibility. Bring your own games and any required firmware, BIOS files, or keys. PSOS does not include commercial games or proprietary system files.

## Build the desktop shell

Use a Linux desktop with CMake 3.24+, a C++20 compiler, Rust and Cargo, D-Bus development files, and Qt 6.5+ with Quick, QML, Quick Controls, Quick Dialogs, Multimedia, Network, and WebEngine Quick. Install `mpv` for menu music.

From the repository root, build Lumen and its Rust service, then launch with a separate profile directory.

```sh
cmake -S PSOS_Orbit_Alpha/qt-shell -B build/lumen
cmake --build build/lumen --parallel
PSOS_STATE_DIR="$HOME/.local/share/psos-preview" ./build/lumen/psos-orbit-desktop
```

Use the **arrow keys** to navigate, **Enter** to select, and **Esc** to go back. Open **Game Library → Add game** to choose a file or folder. **Ctrl+R** refreshes the library.

## Contribute

For a bug report, include the revision, hardware or VM, graphics driver, input device, steps to reproduce, and what happened. For a game report, include the runtime version and how far you got, such as reaching the title screen or returning to Home. Remove personal paths and account details from screenshots and logs.

| Area | Start here |
| --- | --- |
| Qt Quick interface | [Lumen shell](PSOS_Orbit_Alpha/qt-shell/README.md) · [QML screens](PSOS_Orbit_Alpha/qt-shell/qml/) |
| Game discovery and launch | [Game Runtime Manager](crates/grm/) · [Emulator runtimes](docs/EMULATOR-RUNTIMES.md) |
| Profiles and sessions | [System Core](crates/system-core/) · [Orbit Service](crates/orbit-service/) |
| Linux distribution | [Architecture](docs/ARCHITECTURE.md) · [ArchISO profile](psos_arch/README.md) |

The earlier [Windows desktop](docs/BUILD.md) and [browser prototype](PSOS_Orbit_Alpha/README.md) remain available for reference.

## License

PSOS code is [MIT licensed](LICENSE). Third-party software, game names, and artwork belong to their respective owners. See the [license inventory](docs/LICENSES.md) for component details.
