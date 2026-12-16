<p align="center">
  <img src="psos-symbol.png" width="84" alt="">
</p>

# PlaySpectrum OS (PSOS)

**PlaySpectrum OS is an Arch Linux gaming distribution designed to install directly on your PC and boot into Lumen.** Pick up a controller, choose your profile, and browse PC games and console collections from the couch.

**In development** · [Tour Lumen](#tour-lumen) · [Testing status](#testing-status) · [Share feedback](#share-feedback)

![Lumen Home on Linux showing a PC campaign and three Game Boy Advance titles](lumen-home-linux.png)

*Lumen Home running on Linux with a test profile. The selected PC game still needs setup.*

## Tour Lumen

- **Home** keeps your recent games, the Store, Game Library, and Settings together. Each player gets their own profile, preferences, and recent games.
- **Game Library** brings together Steam installs, local PC games, and console titles. Search by name, pick cover art, and check what each game needs to run.
- **Emulator collections** let you browse by console and adjust settings for each system.
- **Control Center** puts sound, network settings, downloads, and notifications within reach.
- **Controller profiles** save player assignments and calibration. Available controls vary by emulator.

### RetroNetwork+

RetroNetwork+ is the social hub for retro gaming on PSOS. Use one ID to add friends, chat in a party, and take turns in the Live Arcade on your local network.

We're working to bring online multiplayer back to classic games, one title at a time.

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

**A public installer is not available yet.** We're testing bare-metal installation, graphics support, and controller navigation. The Linux screenshots below come from two separate virtual machine tests.

| Installed system in QEMU | Lumen over OpenTTD |
| --- | --- |
| [![First boot into Lumen Home with an empty recent games shelf](first-boot-linux.png)](first-boot-linux.png) | [![The passive Lumen Control Center over an OpenTTD map in Gamescope](lumen-openttd-linux.png)](lumen-openttd-linux.png) |
| After installation, PSOS booted from the virtual disk into Lumen Home. | Lumen appeared over a running game in Gamescope. The menu opened and closed automatically. |

One milestone we're working toward is opening Lumen with the Guide button, navigating the menu without affecting the game, and handing control back to the player when the menu closes.

A game appearing in the library doesn't guarantee compatibility. You'll need your own games and any required firmware, BIOS files, or keys.

## Share feedback

**What would you play on PSOS?** [Suggest a game, controller, or PC to test](https://github.com/Bryantad/PlaySpectrum-OS/issues/new). Include the game title or hardware model and what you'd like to try.

## License

PSOS code is licensed under the MIT License. Third-party software, game names, and artwork belong to their respective owners.
