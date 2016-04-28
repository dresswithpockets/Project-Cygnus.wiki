Power is a stat that all players, NPCs and items possess.

### What does this mean?
Power is a linear representation of how much power the player, NPC or item has.

For players, their power is redetermined every time their level increases via the following equation:

![player power equation](http://i.imgur.com/xvCIOF4.png)

- Where `p = the power of the player`
- Where `A = the amplitude, or the power which the player's level must equal infinity in order to reach.`
- Where `l = the level of the player`
- Where `C = the shift constant, which changes the velocity of power in regards to player level.`

Right now, `A = 100` and `C = 1/40`

In NPC generation, an NPC's power is determined by the sub region they were spawned in. Their power is determined upon spawn like so:

![NPC power equation](http://i.imgur.com/6yJj6LN.png)

- Where `p = the power of the NPC`
- Where `x = distance between the NPC and the Area-Boss' spawn`
- Where `r = furthest perpendicular radial measure from the Area-Boss' spawn to an edge in the Area`
- Where `C = range of variability constant`

Right now, `C = 0.10` which produces results of +/- 10% in power of NPCs.

In item generation, an Item's power is determined based off of the NPC that dropped it, player that crafted/smelted it, or area that is spawned in. Power is based off of the rarity of the item. Upon generation, the item will add a value randomly obtained within this range:

![Item power range equation](http://i.imgur.com/xPEhmHO.png)

- Where `R = the range of possible power, to be randomly chosen`
- Where `A = the aforementioned Amplitude from the player power equation`
- Where `v = the rarity of this item, as an integer`
- Where `n = the number of player-obtainable rarities`

An Item's rarity is based off of the NPC that dropped it, the player that crafted/smelted it, or the area that it spawned in. Like so:

_If dropped by NPC, then:_

![npc item rarity](http://i.imgur.com/UxzmhBt.png)

  - Where `v = the rarity of this item`
  - Where `p = the power of the NPC`
  - Where `n = the number of player-obtainable rarities`
  - Where `A = the aforementioned Amplitude from the player Power Equation`

_If crafted or smelted, then the power will be equal to the power of the recipe used._

### Equipping and Using Items?
In order for players or NPCs to equip an item or use an item, the item's power must be equal to or less than the player or NPCs.