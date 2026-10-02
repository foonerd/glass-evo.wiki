# Choosing the Glass interface

The Glass interface is a choice, never a default: the kiosk stays the player's interface until the screen is handed to glass-evo, and comes back when it is given back. It is a preview: verified on a Raspberry Pi 5 with a DSI screen and the Touch Display plugin, and on an x86 player; other screens are untried.

## Getting it

In the Glass Manager, on the **System** tab, under Glass's own release (Glass 0.8.0 or later): **Get glass-evo**. The release is downloaded from GitHub, checked against its checksum, and installed; nothing changes on the screen. The same panel updates it, goes back to the version before, and removes it.

![glass-evo on the Manager's System tab](images/system-glass-evo.png)

Glass and glass-evo each name the least of the other they work with, and the Manager keeps to it: a glass-evo that needs a later Glass is not installed, and an upgrade of Glass that needs a later glass-evo installs that first.

## Handing the screen over, and back

On the **Screen** tab:

- **Use glass-evo on the screen** hands the screen over. The kiosk and the plugins that run one are turned off through the player's own plugin manager, and every change is recorded with what it was before.
- **Give the screen back to the kiosk** restores exactly what the take changed, and only where it is still as the take left it.

Each asks once before it goes. The status sheet's Screen section names the owner and what the last take changed.

![The Screen tab with glass-evo on the screen](images/screen-glass-evo.png)

## How the screen is held

- **On a Raspberry Pi** glass-evo draws on the screen itself. No X server runs and no browser: the memory they took is free.
- **On x86** the picture may reach the screen through an X server alone, the graphics card having no kernel driver. There the kiosk and its browser are stopped and a plain X server is brought up in their place, with glass-evo as its only client. Giving the screen back stops it before the kiosk starts its own.
- **Where there is nothing to draw on**, neither a screen the kernel drives nor an X server, the Screen tab says so and the take is not offered.

## When the screen goes back by itself

While glass-evo owns the screen the kiosk is off, so glass-evo is the player's only interface on it. Where it cannot be, the kiosk must: the screen goes back without being asked when glass-evo failed to start three times in a row, when its component is gone, or when Glass is turned off or removed. An upgrade of Glass keeps the screen. The Screen tab says why it went back.

The way back is always in the Manager, from any browser on the network: `http://<player>.local:5582/`, the Screen tab.

See also [[The-Screen]] and [[Face-Themes]].

## In a browser: the Face tab and Anymote

From glass-evo 0.1.14 with Glass 0.8.10 the component carries the face for a browser as well: Glass's pipeline for a page with the face over the theme, one module the Manager serves to its Face tab and to Anymote. What those pages show is chosen on the Manager's Screen tab, "The Face tab and Anymote show":

- **what the player's screen shows** (as it comes): the face while glass-evo holds the screen, the theme alone while the kiosk does;
- **the Glass interface, always**: the face in the browser whoever holds the player's screen. A phone or a tablet on Anymote is then a Glass interface by itself: the clock when the player stands still, the bar and its sheet at a touch, in the look chosen for the player;
- **the theme alone**: as before there was a choice.

The face in a page is the face on the screen, the same code compiled for the browser: the look, the sizes, the clock's and the date's patterns are the player's, and a touch on a button acts on the player. An open page follows a change of the choice, or of the screen's owner, at once.

