# Choosing the Glass interface

The Glass interface is a choice, never a default: the kiosk stays the player's interface until the screen is handed to glass-evo, and comes back when it is given back.

## Where the choice is made

In the Glass Manager, on the **Screen** tab, on a player that has the glass-evo component. Glass carries this from 0.7.97; on a player without the component nothing of it shows.

- **Use glass-evo on the screen** hands the screen over. The kiosk and the plugins that run one are turned off through the player's own plugin manager, and every change is recorded with what it was before.
- **Give the screen back to the kiosk** restores exactly what the take changed, and only where it is still as the take left it.

Each asks once before it goes. The status sheet's Screen section names the owner and what the last take changed.

## Getting the component

The Glass Manager fetches and updates the component itself from Glass 0.8.0. This page gains that part when it ships; until then glass-evo runs on players that test it.

See also [[The-Screen]] and [[Face-Themes]].
