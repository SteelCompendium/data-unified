---
agility: 1
companion: boar
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
might: 2
name: Boar
organization: Companion
presence: 2
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/boar
size: 1M
skills:
    - Search
speed: 5
stability: 2
stamina: = yours
type: statblock
---

| Animal, Companion |         -         |                         Level 1                         |          -          |            -             |
|:-----------------:|:-----------------:|:-------------------------------------------------------:|:-------------------:|:------------------------:|
|  **1M**<br>Size   |  **5**<br>Speed   |                 **= yours**<br>Stamina                  | **2**<br>Stability  | **1 + M**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | **[Search](../../../../skill/intrigue/search.md)**<br>Skills |                     |                          |
|  **+2**<br>Might  | **+1**<br>Agility |                    **-1**<br>Reason                     | **+2**<br>Intuition |    **+2**<br>Presence    |

## Gore {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.boar.level-1/gore" data-subtype="signature"}

*With an enraged snort, the boar lunges forward to rip open foes with their tusks.*

| **Companion, Melee, Weapon** |                  **Maneuver** |
|------------------------------|------------------------------:|
| **📏 Melee 1**               | **🎯 One creature or object** |

**Effect:** The boar moves up to their [speed](../../../../rule/character/speed.md) in a straight line. When this movement ends, they can deal damage equal to 3 + their [Might](../../../../rule/character/might.md) score to an [adjacent](../../../../rule/combat/adjacent.md) target. If the boar moved closer to the target as part of this movement, the boar deals extra damage equal to their [Might](../../../../rule/character/might.md) score.

**Spend 1 Ferocity:** The target is [bleeding](../../../../condition/bleeding.md) until the end of their next [turn](../../../../rule/combat/turn.md).

## Spiteful Endurance {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.boar.level-1/spiteful-endurance"}

While the boar is [winded](../../../../rule/health/winded.md), they have [damage immunity](../../../../rule/damage/damage-immunity.md) equal to their [Might](../../../../rule/character/might.md) score and ignore the effects of [bleeding](../../../../condition/bleeding.md).

## Boar Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/boar"}

### Greased Pig {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.boar.level-3/greased-pig"}

While the boar is [rampaging](../../../../feature/beastheart/level-1/rampage.md), they have a +2 [bonus](../../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../../rule/character/speed.md) and a double [edge](../../../../rule/dice/edge.md) on the [Escape Grab](../../../../feature/common/maneuvers/escape-grab.md) maneuver.

### Wild Rush {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.boar.level-6/wild-rush"}

While the boar is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you can use their [Gore](../../../../feature/ability/companion/beastheart/boar/level-1/gore.md) maneuver, and you and the boar can [shift](../../../../movement/shifting.md) instead of move when using the [Charge](../../../../feature/common/main-actions/charge.md) action or the [Gore](../../../../feature/ability/companion/beastheart/boar/level-1/gore.md) maneuver.

### Immortal Rage {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.boar.level-10/immortal-rage"}

Whenever you or the boar use an ability that deals damage while the boar is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you gain 10 [temporary Stamina](../../../../rule/health/temporary-stamina.md).
