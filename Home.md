# glass-evo

The native face for Volumio players: browse, queue and playback on the device's own screen, drawn by Glass's engine, with no browser on the device. Part of the [evo framework](https://evoframework.org) family. A greenfield project: there is nothing to install yet, and these pages fill in as the work lands.

## What it is

Volumio installs and runs as it always has, its Node backend and every plugin included. The [Glass](https://github.com/foonerd/glass) plugin is the driver, and the Glass interface is a choice: a switch in the plugin fetches glass-evo and hands the device screen to it, with the kiosk browser off while it is on, and back when it is off. A player that keeps Volumio's kiosk keeps it, with Glass as the display it is today.

On the screen, the face brings:

- Now playing with Glass's meters and the community's themes.
- Browse across every source a plugin provides, the queue, transport and volume.
- Every settings page, rendered from the same UIConfig data the web interface renders, so a plugin needs nothing of its own to appear.
- The idle faces when nothing plays: a clock, the weather, and what themes bring.

Phones and computers keep Volumio's web interface in their own browsers. Remotes show the same face through Glass's channel, and the browser is a second target from the start.

## The look

The look follows the artwork: the cover fills the screen softly blurred, the controls sit on frosted glass above it, and the colours are sampled from the artwork, so the whole face changes mood with every album. The design language is [Artwork One](https://community.volumio.com/t/artwork-one-a-new-interface-for-volumio-os-work-in-progress/77568)'s, credited; the screen set follows [Now Playing](https://github.com/patrickkfkan/volumio-now-playing).

## Relation to Glass

glass-evo is built on Glass's crates rather than beside them: the renderer, the theme engine, the channel and the fonts. The screen itself, its driver, rotation, pointer, touch and backlight, is one model shared by both and set in the Glass Manager's Screen tab, so a player set up for Glass is set up for the face.

## Status

Early releases, for testing on players where the Glass interface has been chosen: Glass's display with the face over it. A bar of controls on demand (previous, play or pause, next, volume, and More with repeat, random and mute), a clock when the player stands still, a face size for a hand at arm's length or a glance while driving, and from 0.1.5 a look that follows the artwork, frosted glass, the user's own colours, and [[Face-Themes]] for the community to make; from 0.1.8 four looks ship to choose from, each to be adjusted in plain words. From Glass 0.8.0 the Manager gets glass-evo itself and hands the screen to it, on a Raspberry Pi and on x86: [[Choosing-the-Glass-interface]]. From 0.1.14, with Glass 0.8.10, the Glass Manager's Face tab and Anymote show the face too, drawn by glass-evo itself in the browser, and a tablet on Anymote can be a Glass interface whatever the player's own screen does. From 0.1.13 a clock is as large as it is set and can fill the screen. From 0.1.11, on Glass 0.8.2, the face is lighter on the player: it costs nothing while it shows nothing, a standing clock is drawn when it changes, a player standing still is drawn fifteen times a second, and the clock no longer flashes between two tracks. From 0.1.18, with Glass 0.8.20, a Glass remote display on Linux shows the face too, installed as a bundle in the standalone remote's place: [[On-a-Remote-Display]]. Browse, the queue and search follow. The [changelog](https://github.com/foonerd/glass-evo/blob/main/CHANGELOG.md) has what lands.

## Pages

- [[Home]]: this page.
- [[Choosing-the-Glass-interface]]: the switch, what it takes over and what it gives back.
- [[The-Screen]]: rotation, pointer, touch and backlight, shared with Glass, and what glass-evo adds to the Screen tab.
- [[Face-Themes]]: the looks that ship, the look panel, and how to make a face theme.
- [[On-a-Remote-Display]]: the face on a Glass remote display, the bundle beside the standalone remote.
- [[Credits]]: where the ideas came from.
