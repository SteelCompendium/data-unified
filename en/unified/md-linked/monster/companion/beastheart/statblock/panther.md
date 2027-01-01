---
agility: 2
companion: panther
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
might: 2
movement: Climb
name: Panther
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/panther
size: 1M
skills:
    - Sneak
speed: 7
stability: 1
stamina: = yours
type: statblock
---

| Animal, Companion |           -           |                        Level 1                        |          -          |            -             |
|:-----------------:|:---------------------:|:-----------------------------------------------------:|:-------------------:|:------------------------:|
|  **1M**<br>Size   |    **7**<br>Speed     |                **= yours**<br>Stamina                 | **1**<br>Stability  | **1 + M**<br>Free Strike |
| **—**<br>Immunity | **Climb**<br>Movement | **[Sneak](../../../../skill/intrigue/sneak.md)**<br>Skills |                     |                          |
|  **+2**<br>Might  |   **+2**<br>Agility   |                   **-1**<br>Reason                    | **+2**<br>Intuition |    **+1**<br>Presence    |

## Pounce {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.panther.level-1/pounce" data-subtype="signature"}

*The panther bunches up, then uncoils into a deadly leap.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes damage equal to 3 + the panther's [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are knocked [prone](../../../../condition/prone.md).

**Spend 1 Ferocity:** The panther can [jump](../../../../movement/jump.md) up to a number of squares equal to their [speed](../../../../rule/character/speed.md) before using this ability. If they jump at least 1 square in this way, a target who has M < STRONG is knocked [prone](../../../../condition/prone.md).

## Mighty Spring {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.panther.level-1/mighty-spring"}

Whenever the panther takes the [Advance](../../../../feature/common/move-actions/advance.md) move action or the [Charge](../../../../feature/common/main-actions/charge.md) action, they can [jump](../../../../movement/jump.md) up to a number of squares equal to their [speed](../../../../rule/character/speed.md) in any direction, including vertically, as part of this movement.

## Panther Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/panther"}

### Cat and Mouse {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.panther.level-3/cat-and-mouse"}

Whenever the panther makes a [strike](../../../../rule/combat/strike.md) against a creature while [rampaging](../../../../feature/beastheart/level-1/rampage.md), the panther can knock the target [prone](../../../../condition/prone.md).

### Single Bound {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.panther.level-6/single-bound"}

While the panther is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you can [jump](../../../../movement/jump.md) up to a number of squares equal to your [speed](../../../../rule/character/speed.md) as a [free maneuver](../../../../rule/combat/free-maneuver.md) once on each of your [turns](../../../../rule/combat/turn.md).

### Panther Spirit {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.panther.level-10/panther-spirit"}

While the panther is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the panther are invisible and can move through objects and terrain, which are [difficult terrain](../../../../movement/difficult-terrain.md) for you both. A creature who ends their [turn](../../../../rule/combat/turn.md) inside a solid object from moving this way is [teleported](../../../../movement/teleport.md) to the last unoccupied space they previously occupied.
