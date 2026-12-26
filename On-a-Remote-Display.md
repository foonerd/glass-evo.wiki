# On a remote display

A Glass remote display is another machine showing a player's meters: a second Raspberry Pi with a screen in another room, a PC by the desk. It comes in two flavours.

- **Standalone**, from [Glass's releases](https://github.com/foonerd/glass/releases): the player's theme and nothing over it.
- **Bundle**, from [glass-evo's releases](https://github.com/foonerd/glass-evo/releases): the same display with the Glass interface in it: the clock and the date when the player stands still, and the bar of controls, in the look the player has.

| | Standalone | Bundle |
| --- | --- | --- |
| Linux (x64, armv8, armv7) | yes | yes |
| Windows (10 or later, 64 bit) | yes | yes |
| Android (7 or later) | yes | yes |

For a device with nothing installed, Anymote can show the same face in any browser, served by the player's manager at `/anymote`: a setting on the player's Screen tab says when ([[Choosing-the-Glass-interface]]).

## Installing the bundle on Linux

Download `glass-evo-<version>-<arch>.tar.gz` for the machine (`x64` for a PC, `armv8` for a 64-bit Raspberry Pi OS, `armv7` for a 32-bit one), unpack it and run its installer as the user who will run the display:

```sh
tar xzf glass-evo-<version>-<arch>.tar.gz
glass-evo-<version>-<arch>/remote/linux/install.sh
```

SDL2 is needed (`sudo apt install libsdl2-2.0-0`). The installer is Glass's own and says which flavour it installed. The bundle carries the movie's decoder beside the display, as Glass's archives do, so the film in a theme's box shows with no ffmpeg on the machine; the Glass wiki's [Remotes](https://github.com/foonerd/glass/wiki/Remotes#the-movie-on-a-remote) page says how a remote decodes it and how to use the machine's own ffmpeg instead. The bundle takes the standalone's place and the standalone the bundle's when its archive is installed again: the settings, the cache and the menu entries (**Glass Remote**, **Glass Remote Settings**) stay. `install.sh --service` also starts the display with the session, for a screen on the wall. Glass's [Remotes](https://github.com/foonerd/glass/wiki/Remotes) page has everything else a remote does.

## Installing the bundle on Windows

Download `glass-evo-<version>-windows-x64.zip`, unpack it whole and run its installer in a PowerShell window, as the user who will run the display:

```powershell
powershell -ExecutionPolicy Bypass -File glass-evo-<version>-windows-x64\remote\windows\install.ps1
```

The display, the installer scripts and the movie's decoder beside the display (`evovpeg.exe` and `evovprobe.exe`, which the bundle carries as Glass's archive does) are signed, as Glass's are. The installer says which flavour it installed; the bundle takes the standalone's place under the same Start menu entries (**Glass Remote**, **Glass Remote Settings**), and the settings stay. `install.ps1 -Startup` also starts the display with the session. The clock reads Windows' local time.

## Installing the bundle on Android

Download `glass-evo-<version>-android.apk` to the phone or tablet, open it, and allow the install when Android asks about apps from this source. It is the same app as Glass's standalone remote, **Glass Remote**, signed with the same key: it installs over the standalone and keeps its players and settings, and the standalone installs over it again. Android itself refuses an app built on an older Glass than the one installed (the app's version, under its name in Android's app information, names the Glass it is built on and, on a bundle, "with glass-evo" and its version): change flavour to one built on the same Glass or a newer one, or uninstall first. The bar comes at a touch. Android 7 or later. Android's question for access to the device's files comes when a themes folder on the device is read and the access is missing, and album art shows on Android, as the Glass wiki's [Remotes](https://github.com/foonerd/glass/wiki/Remotes#on-android) page says.

## What it shows, and when

The remote's settings page, on port 5583 of the remote, ends the line under its title with "with glass-evo" and the version, and has a panel the standalone has not, **The Glass interface**, with one choice, "This remote shows":

| Choice | While glass-evo owns the player's screen | While the kiosk owns it |
| --- | --- | --- |
| **the Glass interface while glass-evo holds the player's screen** | the theme with the face over it | the theme alone |
| **the Glass interface always** (as installed) | the theme with the face over it | the theme with the face over it |
| **the theme alone** | the theme alone, as the standalone | the theme alone |

A fresh install shows the interface always, whoever holds the player's screen. A remote that has its settings keeps its choice through an upgrade, and the bundle installed over the standalone takes the standalone's settings, which follow the player's screen. The choice is this remote's own, kept on the remote, and apart from the player's "The Face tab and Anymote show", which is for the browser views. The page's Status panel says how it stands now and why: **Glass interface: shown** or **not shown**, with what this remote is set to and whose the player's screen is, and where the kiosk holds that screen, the choice that shows the interface whatever the player's screen does. The remote's log says the same. The first choice follows the player's screen as it changes hands, however the remote takes its theme.

The same panel has a switch, **Change how this remote takes its theme from the Themes gallery**, off as installed. On, the gallery's header on this remote names Player, Own and Folder, the three ways of the page's Theme panel, the one in force lit, and a touch on another changes to it ([Glass's Remotes page](https://github.com/foonerd/glass/wiki/Remotes) has the whole of it).

It has a second switch, **Open the player's Volumio page from the sheet**, off as installed. On, the sheet behind More has one more tile on this remote, **Volumio**, at the top of a column of its own at the sheet's left, and a touch on it opens the player's own Volumio page in the browser the machine opens an address with. The sheet shuts and the remote keeps running behind the browser. The other tiles stand where they stand without it ([Glass's Remotes page](https://github.com/foonerd/glass/wiki/Remotes) has the whole of it).

With the face shown, the remote is laid out as the player's screen is:

- **While the player stands still**: the theme standing still, with the clock and the date over it where the look has them, and the bar of controls under them.
- **While it plays**: the theme alone, until the screen is touched or clicked; the bar then comes, and leaves again by itself.
- **While the player is away**: the still screen, whatever was playing, and no bar. A small mark, a pulled plug, stands where the bar's last control stands, in the controls' colour, and moves with the look's burn-in guard. The sheet and any page that was open shut, and a touch does nothing, since no control could reach the player; on a screen that went black a touch still wakes it. The remote takes its player for away after ten seconds without a link to it. The moment the link is back the mark goes and the bar is as it was: one that stays on the still screen comes back by itself, one that leaves comes at a touch.
- **A touch on the picture does not play or pause.** It brings the bar or sends it away while music plays, and does nothing while the player stands still; a theme's own controls act as before. On the standalone remote, and on a bundle that shows the theme alone, a touch beside a theme's controls plays or pauses the player.

A remote that shows the interface starts while its player is switched off, too: it shows the still screen in the player's look from what its last sync brought, with the mark, some two seconds after it starts, and follows the player by itself when the player answers ([Glass's Remotes page](https://github.com/foonerd/glass/wiki/Remotes) has the whole of it). The forecast on a remote started this way is the remote's own: it shows the last reading it kept for as long as that holds, and asks the forecast's sources itself for the place the player last named, at once where the kept reading is older than half an hour or none is kept, and every half hour after, until the player answers.

The look is the player's: the remote brings the look chosen on the player's Screen tab, a face theme of the user's included, with the theme, and follows a change of it. The clock tells the remote's own time. The forecast is the player's reading while the player is there. With the player switched off the remote reads it itself, for the player's place and in the player's unit, so the forecast stays current on the remote's screen; a reading leaves the screen when it ends, three hours after it was read, only where no newer one has come.

The controls need a touch screen or a mouse on the remote; the clock needs neither.

## Upgrading the bundle

A bundle brings itself up to date from its own settings page: the **Version** panel says "glass-evo" with its version and the Glass it is built on, and looks at glass-evo's latest release when asked, a minute after every start and once a day. It follows glass-evo's releases, so it stays the bundle. The panel has **Offer test releases**, the same switch as the player's System tab and the standalone remote's: on, the bundle is offered the newest of glass-evo's last ten releases, a test release among them and said so beside its version, as soon as it is published; off, as it is unless said, the latest release only. The switch is applied with the other settings and kept in the remote's configuration.

<p align="center"><img src="images/bundle-version.png" width="720" alt="The bundle's Version panel with Offer test releases on"></p>

| On | What "upgrade" does |
| --- | --- |
| Linux | Fetches the release's archive, checks it against the release's checksum, tries the new display, puts it in place of the one that runs (kept beside it as `glass.prev`) and starts again as it, in its own process, however it was started; its settings page follows the restart and reloads itself. |
| Windows | The same from the release's zip; the display before is kept as `glass.prev.exe`. |
| Android | The panel links the new release's package; Android's own installer asks and installs it over the app, the settings kept. |

On Linux and Windows a new version that cannot hold on is given up at its third start for the one before. The Glass Manager's Remotes tab marks a remote for which a later release is out. The bundle looks for its release on the player first and on GitHub second: the player's Manager keeps archives for remotes under "Install from a file" on its System tab, glass-evo's among them, and the bundle takes the newer of the two, held to the signature inside the archive, so a bundle that cannot reach GitHub upgrades from its player; the panel says when the release offered is from the player's shelf. The Glass wiki's [Remotes](https://github.com/foonerd/glass/wiki/Remotes#upgrading-a-remote) page has the whole of it.

## What is blocked

The bundle's page has **Controls on this remote** beside **This remote shows**: as the player's look says, shown, or hidden, the remote's own word over the look's `buttons.show`, for a screen that takes a finger while the player's does not, or the other way round. It also has the same **Connection** panel as the standalone remote's: each path to the player tried from the remote's side, the frames path judged from both ends by a probe the player sends on request, and the firewall rules for this remote printed in the terms a firewall takes. It has the standalone's **Assets**, **Prerequisites** and **Report** panels too, the stickers on the Connection rows with them, and a report from the bundle opens its GitHub issue at glass-evo's repository. The Assets rows carry stickers, missing in red, and a file the display does without is marked optional; the files brought are behind the **Show every file** switch and each row names the meters that name the file. A release of the bundle is signed, and the bundle holds its own upgrade to the signature as the standalone remote does; a release before signing installs as before. The bundle's Version panel has "Install from a file" as the standalone remote has, for a remote that cannot reach GitHub: the bundle's own archive for this machine, verified by the signature inside it, with no network; the Glass wiki's Remotes page has the steps. The Glass wiki's Remotes page has the rows and their words; they are the same here.

## Taking it out again

Installing the standalone over the bundle puts the standalone back, with the settings kept. To remove the display altogether: `remote/linux/uninstall.sh` on Linux and `remote\windows\uninstall.ps1` on Windows, each from the unpacked archive (`--purge` and `-Purge` remove the settings and the cache as well); on Android, uninstall **Glass Remote**.
