---
agility: 1
companion: condor
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
might: 2
movement: Fly
name: Condor
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/condor
size: 1M
skills:
    - Alertness
speed: 7
stability: 0
stamina: = yours
type: statblock
---

| Animal, Companion |          -          |                            Level 1                            |          -          |            -             |
|:-----------------:|:-------------------:|:-------------------------------------------------------------:|:-------------------:|:------------------------:|
|  **1M**<br>Size   |   **7**<br>Speed    |                    **= yours**<br>Stamina                     | **0**<br>Stability  | **1 + M**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | **[Alertness](../../../../skill/intrigue/alertness.md)**<br>Skills |                     |                          |
|  **+2**<br>Might  |  **+1**<br>Agility  |                       **-1**<br>Reason                        | **+2**<br>Intuition |    **+1**<br>Presence    |

## Flurry of Wings {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.condor.level-1/flurry-of-wings" data-subtype="signature"}

*I can't draw a bead on them with that infernal bird flapping in my face!*

| **Companion, Melee, Weapon** |                  **Maneuver** |
|------------------------------|------------------------------:|
| **📏 Melee 1**               | **🎯 One creature or object** |

**Effect:** The target takes damage equal to 3 + the condor's [Might](../../../../rule/character/might.md) score. Additionally, enemies are [weakened](../../../../condition/weakened.md) while [adjacent](../../../../rule/combat/adjacent.md) to the condor until the end of your next [turn](../../../../rule/combat/turn.md).

**Spend 1 Ferocity:** An enemy who would be [weakened](../../../../condition/weakened.md) by this ability is [taunted](../../../../condition/taunted.md) instead.

## Moving Target {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.condor.level-1/moving-target"}

While the condor is [flying](../../../../movement/fly.md) and has a [speed](../../../../rule/character/speed.md) greater than 0, [ranged](../../../../rule/combat/ranged.md) [strikes](../../../../rule/combat/strike.md) against them take a [bane](../../../../rule/dice/bane.md).

## Condor Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/condor"}

### Dive Bomb {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.condor.level-3/dive-bomb"}

Whenever the condor makes a [strike](../../../../rule/combat/strike.md) while [rampaging](../../../../feature/beastheart/level-1/rampage.md), they deal extra damage equal to the number of squares they've moved on their [turn](../../../../rule/combat/turn.md) (to a maximum of 5).

### Borne Aloft {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.condor.level-6/borne-aloft"}

While the condor is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you gain wings and can [fly](../../../../movement/fly.md). While [flying](../../../../movement/fly.md), you gain a +2 [bonus](../../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../../rule/character/speed.md). If you are midair when the condor's [rampage](../../../../feature/beastheart/level-1/rampage.md) ends, you take no damage from the fall.

### Flight of the Condor {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.condor.level-10/flight-of-the-condor"}

While the condor is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the condor gain a +5 [bonus](../../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../../rule/character/speed.md).
