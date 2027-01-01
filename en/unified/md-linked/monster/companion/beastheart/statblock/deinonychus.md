---
agility: 2
companion: deinonychus
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
might: 2
name: Deinonychus
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/deinonychus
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

## Terrible Claws {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.deinonychus.level-1/terrible-claws" data-subtype="signature"}

*The deinonychus kicks their prey, then slashes them with wicked claws.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes damage equal to 3 + the deinonychus's [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are [bleeding](../../../../condition/bleeding.md) until the end of their next [turn](../../../../rule/combat/turn.md).

**Spend 1 Ferocity:** A target who has M < STRONG is [bleeding](../../../../condition/bleeding.md) (save ends).

## Blood Frenzy {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.deinonychus.level-1/blood-frenzy"}

Whenever the deinonychus deals damage to a [bleeding](../../../../condition/bleeding.md) creature, they gain 1 [surge](../../../../rule/resource/surge.md).

## Deinonychus Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/deinonychus"}

### Tear You to Ribbons {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.deinonychus.level-3/tear-you-to-ribbons"}

Whenever the deinonychus makes a [strike](../../../../rule/combat/strike.md) against a creature while [rampaging](../../../../feature/beastheart/level-1/rampage.md), the target is [bleeding](../../../../condition/bleeding.md) until the end of their next [turn](../../../../rule/combat/turn.md).

### Slake My Thirst in Blood {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.deinonychus.level-6/slake-my-thirst-in-blood"}

Whenever you use an ability that deals [rolled damage](../../../../rule/damage/rolled-damage.md) to a [bleeding](../../../../condition/bleeding.md) creature while the deinonychus is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you gain 2 [surges](../../../../rule/resource/surge.md).

### Reaping Scythe {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.deinonychus.level-10/reaping-scythe"}

The deinonychus's claws slash at creatures underfoot. When the deinonychus moves [adjacent](../../../../rule/combat/adjacent.md) to an enemy or enters an enemy's space for the first time on a [turn](../../../../rule/combat/turn.md) while [rampaging](../../../../feature/beastheart/level-1/rampage.md), the deinonychus deals damage to that enemy equal to the deinonychus's [Might](../../../../rule/character/might.md) score.
