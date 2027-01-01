---
agility: 2
companion: wolf
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
might: 2
name: Wolf
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/wolf
size: 1M
skills:
    - Track
speed: 7
stability: 1
stamina: = yours
type: statblock
---

| Animal, Companion |         -         |                        Level 1                        |          -          |            -             |
|:-----------------:|:-----------------:|:-----------------------------------------------------:|:-------------------:|:------------------------:|
|  **1M**<br>Size   |  **7**<br>Speed   |                **= yours**<br>Stamina                 | **1**<br>Stability  | **1 + M**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | **[Track](../../../../skill/intrigue/track.md)**<br>Skills |                     |                          |
|  **+2**<br>Might  | **+2**<br>Agility |                   **-1**<br>Reason                    | **+2**<br>Intuition |    **+1**<br>Presence    |

## Clamping Jaws {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.wolf.level-1/clamping-jaws" data-subtype="signature"}

*With an unnerving growl, the wolf sinks powerful teeth into their quarry.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes damage equal to 3 + the wolf's [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are [grabbed](../../../../condition/grabbed.md) by the wolf.

**Spend 1 Ferocity:** If the target has M < STRONG, they are [grabbed](../../../../condition/grabbed.md) by the wolf.

## Retriever {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.wolf.level-1/retriever"}

The wolf can move at full [speed](../../../../rule/character/speed.md) while they have a creature [grabbed](../../../../condition/grabbed.md), no matter the [grabbed](../../../../condition/grabbed.md) creature's [size](../../../../rule/character/size.md).

## Wolf Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/wolf"}

### My, What Big Teeth You Have {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.wolf.level-3/my-what-big-teeth-you-have"}

Whenever the wolf makes a [strike](../../../../rule/combat/strike.md) against a creature while [rampaging](../../../../feature/beastheart/level-1/rampage.md), they can grab the target.

### Call of the Wild {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.wolf.level-6/call-of-the-wild"}

While the wolf is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the wolf gain a +2 [bonus](../../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../../rule/character/speed.md), and creatures within 5 squares can't be hidden or have [concealment](../../../../rule/combat/concealment.md) from you or the wolf.

### Dire Wolf {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.wolf.level-10/dire-wolf"}

While the wolf is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the wolf are surrounded by an [aura](../../../../rule/combat/aura.md) of dread, and enemies who start their [turn](../../../../rule/combat/turn.md) [adjacent](../../../../rule/combat/adjacent.md) to you or the wolf who have P < STRONG are [frightened](../../../../condition/frightened.md) until the end of their next [turn](../../../../rule/combat/turn.md).
