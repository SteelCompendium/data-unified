---
agility: 2
companion: gummy-ball
free_strike: 1 + M
immunities:
    - Acid 3
intuition: 2
keywords:
    - Companion
    - Ooze
level: 1
might: 2
name: Gummy Ball
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/gummy-ball
size: 1L
skills:
    - Sneak
speed: 5
stability: 2
stamina: = yours
type: statblock
---

|    Companion, Ooze     |         -         |                        Level 1                        |          -          |            -             |
|:----------------------:|:-----------------:|:-----------------------------------------------------:|:-------------------:|:------------------------:|
|     **1L**<br>Size     |  **5**<br>Speed   |                **= yours**<br>Stamina                 | **2**<br>Stability  | **1 + M**<br>Free Strike |
| **Acid 3**<br>Immunity | **—**<br>Movement | **[Sneak](../../../../skill/intrigue/sneak.md)**<br>Skills |                     |                          |
|    **+2**<br>Might     | **+2**<br>Agility |                   **-1**<br>Reason                    | **+2**<br>Intuition |    **+1**<br>Presence    |

## Absorb {data-scc="mcdm.beastheart.v1/feature.ability.companion.beastheart.gummy-ball.level-1/absorb" data-subtype="signature"}

*With a sickening squelch, the ball oozes around their hapless prey.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes acid damage equal to 3 + the ball's [Might](../../../../rule/character/might.md) score, and if they have A < AVERAGE, the ball moves into the target's space. If the target completely fits within the ball's space, the target is [grabbed](../../../../condition/grabbed.md) by the ball.

**Spend 1 Ferocity:** A target [grabbed](../../../../condition/grabbed.md) this way takes acid damage equal to the ball's [Might](../../../../rule/character/might.md) score at the end of each of the ball's [turns](../../../../rule/combat/turn.md).

## Gelatinous {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.gummy-ball.level-1/gelatinous"}

The ball can occupy another creature's space. While occupying a creature's space, the ball has [line of effect](../../../../rule/combat/line-of-effect.md) to that creature. If the creature completely fits within the ball's space, the creature has [line of effect](../../../../rule/combat/line-of-effect.md) only to the ball and creatures outside the ball don't have [line of effect](../../../../rule/combat/line-of-effect.md) to the creature. The ball's space is [difficult terrain](../../../../movement/difficult-terrain.md).

## Gummy Ball Advancement Features {data-scc="mcdm.beastheart.v1/monster.companion.beastheart.advancement-features/gummy-ball"}

### Suck It Up {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.gummy-ball.level-3/suck-it-up"}

Whenever the ball makes a [strike](../../../../rule/combat/strike.md) while [rampaging](../../../../feature/beastheart/level-1/rampage.md), one target is [pulled](../../../../movement/forced-movement.md) up to 3 squares into the ball's space. If the target ends this movement and completely fits within the ball's space, the target is [grabbed](../../../../condition/grabbed.md) by the ball.

### Taffy Pull {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.gummy-ball.level-6/taffy-pull"}

While the ball is [rampaging](../../../../feature/beastheart/level-1/rampage.md), your arms and legs become viscous and stretchy, and you gain a +2 [bonus](../../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../../rule/character/speed.md) and [melee](../../../../rule/combat/melee.md) [distance](../../../../rule/combat/distance.md).

### Runaway Expansion {data-scc="mcdm.beastheart.v1/feature.companion.beastheart.gummy-ball.level-10/runaway-expansion"}

While the ball is [rampaging](../../../../feature/beastheart/level-1/rampage.md), you and the ball have acid immunity 10, and whenever a creature is reduced to 0 [Stamina](../../../../rule/health/stamina.md) while inside the ball, the ball's [size](../../../../rule/character/size.md) increases by 1 (to a maximum of 5). The ball's [size](../../../../rule/character/size.md) can't increase this way more than once a [turn](../../../../rule/combat/turn.md), and the ball shrinks back to their original [size](../../../../rule/character/size.md) when their [rampage](../../../../feature/beastheart/level-1/rampage.md) ends.
