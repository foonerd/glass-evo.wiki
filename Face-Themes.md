# Face themes

A face theme sets how glass-evo's own pieces look and read: the bar of controls, the sheet above it, the clock and the date. It is a folder with one text file, `face.txt`, written the way meter themes are: sections of `key = value`. What a theme leaves out keeps the built-in look, and what the user sets in the Glass Manager goes over the theme, key for key. A meter theme may bring such a file for itself ([below](#a-look-a-meter-theme-brings)).

The format is provisional until the first full preview of glass-evo: names may still move, and this page moves with them. A key a face does not know is passed over, so a theme written for a later glass-evo still draws on an earlier one.

## A theme, whole

```ini
[theme]
name = Example
description = The built-in look, written out

[colours]
tint = artwork
accent = artwork
ink = #f2f2f5

[glass]
bar = 0.75
sheet = 0.78
hairline = 0.12
frost = auto

[buttons]
ink = ink
opacity = 1.0

[clock]
show = on
format = %H:%M
ink = ink
opacity = 0.86
glass = 0.55
tint = tint
face = type
dial = station
unlit = 0.08
hands = ink
marks = ink
second = accent
disc = style
card = #17171a

[date]
show = off
place = top
format = %A %-d %B
ink = ink
opacity = 0.86
glass = 0.55
tint = tint

[measure]
bar = 72
clock = 144
date = 40
```

That is the built-in look written out, every key at the value it has when a theme leaves it out; [`themes/Example/face.txt`](https://github.com/foonerd/glass-evo/blob/main/themes/Example/face.txt) in the repository is the same file with a note on every key. Start from it and change what you want.

## The keys

| Key | Values | What it sets |
| --- | --- | --- |
| `theme.name` | text | The theme's name, the same as its folder's: letters, digits, spaces and `_ - . ( )`, up to 64. |
| `theme.description` | text | A line about the look, shown under its name where it is chosen. |
| `colours.tint` | `artwork` or `#rrggbb` | The colour of glass. `artwork` takes it from the cover of what plays, made dark. |
| `colours.accent` | `artwork` or `#rrggbb` | The colour of what is lit: a mode that is on, the More button while its sheet is open. `artwork` takes the cover's most vivid colour; a cover with no colour to speak of gives a near white. |
| `colours.ink` | `#rrggbb` | Text and icons. |
| `glass.bar`, `glass.sheet` | 0.1 to 1 | How much of the glass shows over the picture. Never under a tenth, so a control cannot be made invisible while it still takes a touch. |
| `glass.hairline` | 0 to 1 | The line along a glass's inner edge. |
| `glass.frost` | `auto`, `on`, `off` | Whether what lies under the glass is frosted while the theme moves. `auto` follows the board: on where a frame has room for it, off on the small ones. |
| `buttons.ink` | `ink` or `#rrggbb` | The icons' own colour; `ink` is the theme's ink. |
| `buttons.opacity` | 0.1 to 1 | The icons' opacity. |
| `clock.show` | `on`, `off` | Whether there is a clock when nothing plays. |
| `clock.format` | a pattern | What the clock says: `%H:%M` is 13:05, `%H:%M:%S` adds the seconds, `%-I:%M %p` is 1:05 PM. |
| `clock.ink` | `ink` or `#rrggbb` | The clock's own colour. |
| `clock.opacity` | 0.1 to 1 | The clock's opacity. |
| `clock.glass` | 0 to 1 | How much of the glass behind the clock shows, and behind a date standing with it; 0 for no glass. |
| `clock.tint` | `tint` or `#rrggbb` | The colour of the clock's glass; `tint` is the theme's tint. |
| `date.show` | `on`, `off` | Whether the date shows when nothing plays. |
| `weather.show` | `on`, `off` | Whether today's forecast stands under the date, where a place is chosen on the Manager's Screen tab (from 0.1.39). It is set in the date's size, ink and glass. |
| `clock.place`, `date.place`, `weather.place` | cells of the grid | From 0.1.40: the cells an element occupies on the idle screen's grid, rows then columns, each a name or a range: `middle left-right` the middle row, `middle-bottom centre-right` four cells, `top-bottom left-right` all nine. Empty: as before the grid (the clock in the middle of what is left; the date by its three words `top`, `above`, `below`, which stay; the forecast under the date wherever the date is). |
| `clock.align`, `date.align`, `weather.align` | `left`, `centre`, `right` and `top`, `middle`, `bottom` | Where the element stands inside the cells it occupies; the middle unless said. |
| `measure.weather` | units | The forecast's own height; empty, the date's. |
| `idle.split.columns`, `idle.split.rows` | three shares | The grid's split: the columns' shares of the width, left to right, and the rows' of the height above the bar, top to bottom, in percent or any measure (`1 1 1`, `50 25 25`); equal thirds unless said, none under a twentieth. |
| `date.format` | a pattern | What the date says: `%A %-d %B` is Thursday 1 October, `%a %-d %b %Y` is Thu 1 Oct 2026, `%d/%m/%Y` is 01/10/2026, `%Y-%m-%d` is 2026-10-01. |
| `date.place` | `top`, `above`, `below` | At the top of the screen on a glass of its own, or above or below the clock on the clock's. With no clock, a date placed with it takes the middle. |
| `date.ink` | `ink` or `#rrggbb` | The date's own colour. |
| `date.opacity` | 0.1 to 1 | The date's opacity. |
| `clock.face` | `type`, `seven`, `sixteen`, `flip`, `dial` | From 0.1.15: the clock set in the theme's type, or drawn: in seven or sixteen segments, on cards that fall, or with hands over a dial. A drawn face is as high as `measure.clock`, a dial twice that. |
| `clock.dial` | `station`, `numbers`, `roman`, `plain` | A dial's style: bars and strong hands on a light disc, the hours in numbers, in Roman numerals, or marks alone. It has a second hand when `clock.format` shows seconds. |
| `clock.unlit` | 0 to 0.5 | How much of an unlit segment shows. |
| `clock.hands`, `clock.marks` | `ink` or `#rrggbb` | A dial's hands, and its marks and numerals; `ink` is the clock's ink (a station dial has dark ones of its own). |
| `clock.second` | `accent` or `#rrggbb` | The second hand; `accent` is the look's (red on a station dial). |
| `clock.disc` | `style`, `none` or `#rrggbb` | The disc behind a dial's hands: the style's own (light on a station dial, none on the others), none, or a colour. |
| `clock.card` | `#rrggbb` | A flip clock's cards. |
| `date.glass` | 0 to 1 | How much of the glass behind a date at the top shows; 0 for none. |
| `date.tint` | `tint` or `#rrggbb` | The colour of the glass behind a date at the top; a date with the clock is on the clock's glass. |
| `measure.bar` | 48 to 240 | The bar's height, in units of a 720th of the picture's height. |
| `measure.clock` | 48 to 720 | The clock's height, in the same units (to 360 before 0.1.13). |
| `measure.date` | 16 to 360 | The date's height, in the same units (to 200 before 0.1.13). |

`colors` is read for `colours`, `#rgb` for a colour, `true`, `yes` and `1` for `on`, and `clock.plate` for `clock.glass`. The face size chosen in the Manager (normal, large, car) scales the measures together; a bar never takes more than a third of the picture. A clock or a date at the size a theme asks for is fitted to the screen: the date beside its glass and the margins, the clock in the whole width and in the height the date and the bar leave, its margin and its glass's room giving way first (from 0.1.13; before, the clock kept both and was never taller than half the picture). A size the user sets in the Manager is the user's: it is drawn as set, and what does not fit runs over the screen's edges.

## Patterns

A pattern says what shows and in which order, in the notation of `strftime`. The pieces most used:

| Piece | Gives | Piece | Gives |
| --- | --- | --- | --- |
| `%H` | the hour of 24, 13 | `%A` | the day, Thursday |
| `%I` | the hour of 12, 01 | `%a` | the day short, Thu |
| `%M` | the minutes, 05 | `%d` | the day of the month, 01 |
| `%S` | the seconds, 09 | `%B` | the month, October |
| `%p` | AM or PM | `%b` | the month short, Oct |
| `%Y` | the year, 2026 | `%m` | the month as a number, 10 |

A minus after the per cent sign drops a leading zero: `%-d` is 1, `%-I` is 1. Anything else in a pattern stands as written: `%A, %B %-d` is Thursday, October 1. Day and month names are in English for now.

## The looks that ship

glass-evo comes with four looks beside the built-in one, which follows the artwork. Each is a face theme like any other, in the repository under [`themes/`](https://github.com/foonerd/glass-evo/tree/main/themes), and a starting point for one's own.

| Look | What it is |
| --- | --- |
| Dark Glass | Black glass, fairly solid, whatever the artwork. |
| Clear | No backgrounds: the words and the buttons on the picture itself. |
| Warm | Amber on brown glass. |
| Night Drive | Large and high in contrast, for a glance while driving in the dark. |

## Installing and choosing

Copy the theme's folder to `/data/INTERNAL/glass/faces/` on the player, so that `/data/INTERNAL/glass/faces/<Name>/face.txt` exists. The Glass Manager's Screen tab then shows it under **How the screen looks**, in the row of looks, with its name and its description under a small likeness of the screen. A theme of the user's stands before a shipped look of the same name.

Choosing a look takes it as its author made it; the adjustments start again over the new one, and going back to the look that is saved brings its adjustments back. Nothing reaches the player's screen until **Save**.

![The look panel on the Manager's Screen tab](images/look-panel.png)

## A look a meter theme brings

A meter theme may bring a look for the face: a `face.txt` beside its `meters.txt`, written exactly as a face theme is. It needs no installing and no choosing: it comes on show with its theme and goes with it. While that theme is on show, three things lie one over the other, key for key:

1. the look chosen on the Screen tab, or the built-in one where none is chosen;
2. what the theme on show brings;
3. what the user adjusted in the Manager.

A theme that sets only its colours leaves the sizes, the clock and everything else as the user has them. A theme that sets every key draws the same on every player, but for what its user adjusted. The file is optional, and a theme without one draws in the chosen look as before. The name and the description in `[theme]` are for the row of looks and mean nothing here.

```
1280x720_MyDeck/
  meters.txt
  face.txt              a look for the face while this theme is on show
  background.png
  ...
```

The Manager's look panel says when the theme on show brings a look of its own, and its likeness is laid as the face lays it (from Glass 0.8.50). The row of looks still shows each look as it comes. What is adjusted and saved there is the user's, and stands over every theme's look.

A meter theme's look is drawn from glass-evo 0.1.26. An earlier glass-evo passes the file over.

## A picture when nothing plays

From glass-evo 0.1.32 with Glass 0.8.63, the screen can show a picture of your own in the theme's place while nothing plays, with the clock, the date and the bar of controls over it as the look has them. When music plays, the theme is back.

After the row of looks on the Screen tab stands one more tile, **Picture when nothing plays**. It opens the pictures to choose from: none (the theme shows), each picture on the player, and an upload. The picture is apart from the looks and goes with whichever is chosen. **Darken the picture**, in the Backgrounds section, keeps the clock readable over a bright one, and the glass behind the clock and the date blurs it where blur is on.

![The picture when nothing plays, chosen in the look panel](images/look-picture.png)

The pictures are kept on the player in `glass/backgrounds` on its Internal Storage share: put them there over the network, or upload them from the tile. JPEG, PNG and WebP, at most 32 MB, named with letters, digits, spaces and `. _ ( ) -`. A picture is scaled to cover the screen and cut from its middle.

In a face theme the two keys are `[idle] picture` (a file's name in that folder; empty for none) and `dim` (0 to 0.9, 0.25 unless said).

**Screen off.** From glass-evo 0.1.35 with Glass 0.8.67, "Screen off after, minutes" in the Backgrounds section turns the screen black after that many minutes with nothing playing and no touch; 0, the default, never. A tap wakes it and does nothing else, and music starting wakes it too. The pixels go dark, which on an OLED is the screen off; a panel's backlight is not touched. It goes black and comes back over a fade, "Over, milliseconds": 500 unless said, 0 for at once, up to 120000 (from glass-evo 0.1.36 with Glass 0.8.68). In a face theme the keys are `[idle] off`, minutes, and `fade`, milliseconds.

![Screen off after, and the fade, in the Backgrounds section](images/look-screen-off.png)

Not yet: remote displays and the browser views show the theme when nothing plays.

## The grid

From glass-evo 0.1.40 with Glass 0.8.73 the idle screen is a grid of nine cells above the bar: three rows, `top`, `middle` and `bottom`, by three columns, `left`, `centre` and `right`, equal thirds unless the look moves the split. The clock, the date and the forecast can each be placed on it: an element occupies one cell or a block of neighbouring cells (`place`), stands inside what it occupies where `align` says (left, centre or right, and top, middle or bottom), and is set at its own size: a size the look comes with is fitted to the cells, a size the user set is kept and runs over them where it is larger (from 0.1.41). Elements on the same cells with the same alignment stand one under the other on one glass. An element with no place stands as before: nothing a look already says moves.

A flip clock across the middle row is `clock.place = middle left-right`; a dial on the lower right four cells is `clock.place = middle-bottom centre-right`. On the Manager's Screen tab each of Clock, Date and Forecast has "On the grid": press one cell, then another for the block between them, and "Inside its cells" for where it stands; the Grid section has the split; the likeness draws it all.

![A flip clock across the middle row, the date across the top row, the forecast across the bottom](images/face-grid.png)

![The Clock section with the grid's cells, and the likeness](images/look-grid.png)

## The forecast

From glass-evo 0.1.39 with Glass 0.8.72 the idle screen can carry today's forecast for a place of the user's choosing: under the date, or where the date would stand when there is none. Two halves in one line: how it is now (the sky drawn, by day or by night, and the temperature), then the day (its sky, its lowest and its highest). The skies are drawn by the face, as its buttons are: clear, partly cloudy, cloud, fog, drizzle, rain, snow and thunder.

![The idle screen with today's forecast under the date](images/face-forecast.png)

The place is chosen in the look's **Forecast** section on the Manager's Screen tab, with the unit; nothing is asked of anyone before that, and the section says where the data comes from ([Open-Meteo](https://open-meteo.com/), CC BY 4.0). The forecast comes to the face from the player over the channel every display has, so a remote display and the Manager's Face tab show what the screen shows. In a face theme, `[weather] show = off` hides it for that look; the line takes the date's size (`measure.date`), ink, strength and glass.

![The Forecast section of the look panel](images/look-forecast.png)

## What the user adjusts over a look

Under the row of looks, a likeness of the player's screen, when nothing plays and while music plays, and beside it a section for each part. A click on a part of the likeness opens its section. Each section says in a line how it stands.

| Section | What it sets |
| --- | --- |
| Colours | The background colour and the highlight, each from the artwork or the user's own, and the colour of words and buttons. |
| Backgrounds | How solid every background is, moved together, and whether what lies behind is blurred, with a word on whether that suits the player. |
| Clock | Whether it shows, what it shows (a pattern offered or the user's own), its **Face** (In type, 7 segments, 16 segments, Flip clock, Dial with hands; for a dial its **Dial**: Station, Numbers, Roman numerals, Marks only) and its size, from half to four times the look's own. Behind More: its own colour, strength, background and background colour, and what its face has of its own: how much of an unlit segment shows, a dial's hands, marks and numerals, second hand and the disc behind the hands, a flip clock's cards. |
| Date | Whether it shows, what it shows, its size (half to four times) and where it stands: the top of the screen, above the clock or below it; behind More, its own colour, strength and background. |
| Buttons | Their size, from half to two and a half times the look's own; behind More, their own colour and strength. |

The adjustments are kept apart from the look: only what differs from the look is saved, so a theme that its author changes later shows the change. **Back to the look as it comes** drops the adjustments of the look in hand, and **Put everything back** returns the screen to the built-in look with no adjustments at all.

The clock's Face and its rows are shown where the installed glass-evo draws clock faces, 0.1.15 or later, with Glass 0.8.12 or later.

## Where a look shows

A look is the player's. It is drawn on the player's own screen while glass-evo holds it, in the Glass Manager's Face tab and Anymote where they carry the face ([[Choosing-the-Glass-interface]]), and on a remote display that runs the bundle ([[On-a-Remote-Display]]): the remote brings the look with the theme, a face theme of the user's included, and follows a change of it. A look a meter theme brings lies in the theme's folder and travels with it, so it is drawn wherever the theme is drawn with the face.
