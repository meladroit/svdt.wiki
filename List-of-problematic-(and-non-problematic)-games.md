## Games personally known to be problematic
### Lets svdt start up to emergency mode, but not main UI
These games seem to glitch svdt out while it tries to gfxInitDefault().
* Animal Crossing: New Leaf.

### Won't let svdt start at all
These games are a whole other problem, it seems. Possibly a problem in the ninjhax2 backend.
* Kirby: Triple Deluxe. svdt startup consistently hangs on a white lower screen during the bootloader stage.

## Games tested by others with problems
### Lets svdt start up to emergency mode, but not main UI
* Super Smash Bros. for 3DS.
* FIFA 13.

### Won't let svdt start at all
* Mario and Luigi: Dream Team. Same issue as Kirby 3DX.
* Virtue's Last Reward. Ditto.
* Pokémon Mystery Dungeon: Gates to Infinity. Ditto.

### Unspecified
* RE Mercenaries.

## Other notes
* Any problems that affect save_manager will affect svdt to some extent. They use the same ninjhax2 backend.
* <del>Anti-anti savegame restore measures are not implemented in svdt, and likely won't ever be, since every game has slight variations on the exact mechanism.</del>
* It is possible that for some games (released after 2015/06?), svdt (i.e. the ninjhax2 backend) does not access decrypted save data.

## On the plus side ... games personally tested to work
... by which I mean that svdt can access the games. *No guarantee of being able to restore save games in a usable way.*
### exploited (*hax) games
* Cubic Ninja
* Ocarina of Time 3D
* Ironfall: Invasion

### unexploited games
* Pilotwings Resort
* Yo-Kai Watch
* Gyakuten Saiban [Ace Attorney] 123
* Professor Layton and the Miracle Mask
* Professor Layton and the Azran Legacy
* Luigi's Mansion: Dark Moon
* Pokémon X
* Pokémon Shuffle
* Pokémon Rumble World