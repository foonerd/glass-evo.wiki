# On a remote display

A Glass remote display is another machine showing a player's meters: a second Raspberry Pi with a screen in another room, a PC by the desk. It comes in two flavours.

- **Standalone**, from [Glass's releases](https://github.com/foonerd/glass/releases): the player's theme and nothing over it.
- **Bundle**, from [glass-evo's releases](https://github.com/foonerd/glass-evo/releases): the same display with the Glass interface in it, the clock and the date when the player stands still and the bar of controls, in the look the player has.

| | Standalone | Bundle |
| --- | --- | --- |
| Linux (x64, armv8, armv7) | yes | yes, from glass-evo 0.1.18 |
| Windows (10 or later, 64 bit) | yes | yes, from glass-evo 0.1.19 |
| Android (7 or later) | yes | yes, from glass-evo 0.1.20 |

For a device with nothing installed, Anymote shows the same face in any browser, served by the player's manager at `/anymote`.

## Installing the bundle on Linux

Download `glass-evo-<version>-<arch>.tar.gz` for the machine (`x64` for a PC, `armv8` for a 64-bit Raspberry Pi OS, `armv7` for a 32-bit one), unpack it and run its installer as the user who will run the display:

```sh
tar xzf glass-evo-<version>-<arch>.tar.gz
glass-evo-<version>-<arch>/remote/linux/install.sh
```

SDL2 is needed (`sudo apt install libsdl2-2.0-0`). The installer is Glass's own and says which flavour it installed. The bundle takes the standalone's place and the standalone the bundle's when its archive is installed again: the settings, the cache and the menu entries (**Glass Remote**, **Glass Remote Settings**) stay. `install.sh --service` also starts the display with the session, for a screen on the wall. Glass's [Remotes](https://github.com/foonerd/glass/wiki/Remotes) page has everything else a remote does.

## Installing the bundle on Windows

Download `glass-evo-<version>-windows-x64.zip`, unpack it whole and run its installer in a PowerShell window, as the user who will run the display:

```powershell
powershell -ExecutionPolicy Bypass -File glass-evo-<version>-windows-x64\remote\windows\install.ps1
```

The display and the installer scripts are signed, as Glass's are. The installer says which flavour it installed; the bundle takes the standalone's place under the same Start menu entries (**Glass Remote**, **Glass Remote Settings**), and the settings stay. `install.ps1 -Startup` also starts the display with the session. The clock reads Windows' local time.

## Installing the bundle on Android

Download `glass-evo-<version>-android.apk` to the phone or tablet, open it, and allow the install when Android asks about apps from this source. It is the same app as Glass's standalone remote, **Glass Remote**, signed with the same key: it installs over the standalone and keeps its players and settings, and the standalone installs over it again. Android itself refuses an app built on an older Glass than the one installed (the app's version, under its name in Android's app information, names the Glass it is built on and, on a bundle, "with glass-evo" and its version): change flavour to one built on the same Glass or a newer one, or uninstall first. The bar comes at a touch. Android 7 or later.

## What it shows, and when

The remote's settings page, on port 5583 of the remote, says "with glass-evo" and the version under its title, and has **The Glass interface**:

- **what the player's screen shows** (as installed): the face is drawn on the remote when glass-evo holds the player's own screen, and not when the kiosk does;
- **the Glass interface always**: the face on this remote whatever the player's own screen does;
- **the theme alone**: the remote as the standalone is.

The look is the player's: the remote brings the look chosen on the player's Screen tab, a face theme of the user's included, with the theme, and follows a change of it. The face is laid on the remote as on the player: the clock and the date while the player stands still, the picture behind them black past the countdown, the bar when the screen is touched or clicked.

The controls need a touch screen or a mouse on the remote; the clock needs neither. The player needs Glass 0.8.20 or later.
