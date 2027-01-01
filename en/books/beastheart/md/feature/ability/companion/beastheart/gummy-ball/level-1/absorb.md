---
action_type: Maneuver
class: beastheart
companion: gummy-ball
distance: Melee 1
effects:
    - effect: The target takes acid damage equal to 3 + the ball's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have A < AVERAGE, the ball moves into the target's space. If the target completely fits within the ball's space, the target is [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) by the ball.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: A target [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) this way takes acid damage equal to the ball's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score at the end of each of the ball's [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
flavor: With a sickening squelch, the ball oozes around their hapless prey.
keywords:
    - Companion
    - Melee
    - Weapon
level: "1"
name: Absorb
scc: mcdm.beastheart.v1/feature.ability.companion.beastheart.gummy-ball.level-1/absorb
subtype: signature
target: One enemy
type: ability
---

*With a sickening squelch, the ball oozes around their hapless prey.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes acid damage equal to 3 + the ball's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have A < AVERAGE, the ball moves into the target's space. If the target completely fits within the ball's space, the target is [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) by the ball.

**Spend 1 Ferocity:** A target [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) this way takes acid damage equal to the ball's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score at the end of each of the ball's [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
