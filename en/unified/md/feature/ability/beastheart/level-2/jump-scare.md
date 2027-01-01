---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - effect: This ability targets only enemies with [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to your companion.
      name: Special
    - effect: Your companion [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score. During this movement, they are invisible. They then make a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll).
      name: Effect
      roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 4 damage; P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 6 damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 10 damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
flavor: Surprised to see me?
keywords:
    - Area
    - Companion
    - Magic
level: "2"
name: Jump Scare
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/jump-scare
subclass: prowler
target: Each enemy in the area
tier1: 4 damage; P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier2: 6 damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier3: 10 damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
type: ability
---

*Surprised to see me?*

| **Area, Companion, Magic** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------|----------------:|
| **📏 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)**             | **🎯 Each enemy in the area** |

**Special:** This ability targets only enemies with [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to your companion.

**Effect:** Your companion [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score. During this movement, they are invisible. They then make a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll).

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 4 damage; P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
- **12-16:** 6 damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
- **17+:** 10 damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
