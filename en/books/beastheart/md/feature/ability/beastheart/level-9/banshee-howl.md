---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
distance: 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - effect: While [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) this way, a creature takes 10 psychic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
flavor: Your companion's howl, screech, roar, or psychic emanation presages death to those who hear it.
keywords:
    - Area
    - Companion
    - Magic
level: "9"
name: Banshee Howl
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/banshee-howl
subclass: guardian
target: Each enemy in the area
tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
type: ability
---

*Your companion's howl, screech, roar, or psychic emanation presages death to those who hear it.*

| **Area, Companion, Magic** |              **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------|-----------------------------:|
| **📏 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)**             | **🎯 Each enemy in the area** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
- **12-16:** 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
- **17+:** 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)

**Effect:** While [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) this way, a creature takes 10 psychic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).

**Spend 1 Ferocity:** This ability also affects a 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
