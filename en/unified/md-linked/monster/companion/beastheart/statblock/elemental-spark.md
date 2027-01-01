---
agility: 2
companion: elemental-spark
free_strike: 1 + M
immunities:
    - Lightning 3
intuition: 2
keywords:
    - Companion
    - Elemental
level: 1
might: 2
name: Elemental Spark
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/elemental-spark
size: 1M
skills:
    - Magic
speed: 7
stability: 1
stamina: = yours
type: statblock
---

|    Companion, Elemental     |         -         |                        Level 1                        |          -          |            -             |
|:---------------------------:|:-----------------:|:-----------------------------------------------------:|:-------------------:|:------------------------:|
|       **1M**<br>Size        |  **7**<br>Speed   |                **= yours**<br>Stamina                 | **1**<br>Stability  | **1 + M**<br>Free Strike |
| **Lightning 3**<br>Immunity | **—**<br>Movement | **[Magic](../../../../skill/lore/magic.md)**<br>Skills |                     |                          |
|       **+2**<br>Might       | **+2**<br>Agility |                   **-1**<br>Reason                    | **+2**<br>Intuition |    **+1**<br>Presence    |

## Static Shock {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.elemental-spark.level-1/static-shock" data-subtype="signature"}

*An arc of lightning crackles from the spark.*

| **Companion, Magic, Melee** |                  **Maneuver** |
|-----------------------------|------------------------------:|
| **📏 Melee 1**              | **🎯 One creature or object** |

**Effect:** The target takes lightning damage equal to 2 + the spark's [Might](../../../../rule/character/might.md) score.

**Spend 1 Ferocity:** The [distance](../../../../rule/combat/distance.md) increases to [melee](../../../../rule/combat/melee.md) 5.

## Electric Surge {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.elemental-spark.level-1/electric-surge"}

The first time on a [turn](../../../../rule/combat/turn.md) that you or the spark deal lightning damage, you gain 1 [surge](../../../../rule/resource/surge.md).

## Elemental Spark Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/elemental-spark"}

### Electroshock {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.elemental-spark.level-3/electroshock"}

Whenever the spark makes a [strike](../../../../rule/combat/strike.md) against a creature while [rampaging](../../../../feature/beastheart/level-1/rampage.md), they can cause a target who has M < AVERAGE to be [dazed](../../../../condition/dazed.md) until the end of the target's next [turn](../../../../rule/combat/turn.md).

### Conductive {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.elemental-spark.level-6/conductive"}

While the spark is [rampaging](../../../../feature/beastheart/level-1/rampage.md), lightning sings through your blood, and whenever you make a [strike](../../../../rule/combat/strike.md) against a creature, you deal extra lightning damage equal to your [Might](../../../../rule/character/might.md) score.

### Lightning Speed {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.elemental-spark.level-10/lightning-speed"}

While the spark is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the spark can [shift](../../../../movement/shifting.md) up to your [speed](../../../../rule/character/speed.md) as a [free maneuver](../../../../rule/combat/free-maneuver.md) once on each of your [turns](../../../../rule/combat/turn.md).
