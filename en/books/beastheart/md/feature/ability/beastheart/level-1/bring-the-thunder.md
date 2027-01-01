---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 3 Ferocity
distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
flavor: Your companion unleashes a shattering roar, screech, or howl that terrifies your foes—or at least gets their attention.
keywords:
    - Area
    - Companion
    - Magic
level: "1"
name: Bring the Thunder
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/bring-the-thunder
target: Each enemy in the area
tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
type: ability
---

*Your companion unleashes a shattering roar, screech, or howl that terrifies your foes—or at least gets their attention.*

| **Area, Companion, Magic** |                **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------|-------------------------------:|
| **📏 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)**             | **🎯 Each enemy in the area** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
- **12-16:** 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
- **17+:** 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)

**Spend 1 Ferocity:** This ability also affects a 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
