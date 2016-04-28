Power is a stat that all players, NPCs and items possess.

### What does this mean?
Power is a linear representation of how much power the player, NPC or item has.

For players, their power is redetermined every time their level increases via the following equation:

![power equation](http://i.imgur.com/XWyJjkK.png)

Where A = the amplitude, or the power which the player's level must equal infinity in order to reach.
Where C = the shift constant, which changes the velocity of power in regards to player level.

Right now, A = 100 and C = 1/40

### Items?
In order for players or NPCs to equip an item or use an item, the item's power must be equal to or less than the player or NPCs.