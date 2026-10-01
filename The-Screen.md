# The screen

The screen itself is one model, shared by Glass and glass-evo and set in one place: the Glass Manager's Screen tab. What the player has (panels, inputs, backlight), the rotation, the pointer and the touch mapping are described on the Glass wiki's [Screen](https://github.com/foonerd/glass/wiki/Screen) page, and apply to glass-evo as they do to Glass's display.

glass-evo holds the screen in one of two ways, by what the player has: on a Raspberry Pi it draws on the screen itself, with no X server; on x86 it draws on a plain X server brought up for it, since the picture may reach the screen there through X alone. Rotation, pointer and touch are set the same way in both.

On a player with glass-evo the same tab adds:

- **The screen's owner**, the kiosk or glass-evo: [[Choosing-the-Glass-interface]].
- **Face size**: normal, large for a hand at arm's length, car for a glance while driving. It scales every piece of the face together.
- **How the screen looks**: the looks to choose from and their adjustments, on [[Face-Themes]].

Backlight and idle timing, which the Touch Display plugin sets while the kiosk runs, are not yet glass-evo's to set; this page gains them when they are.
