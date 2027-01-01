---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 5 Ferocity
distance: 2 [burst](../../../../rule/combat/burst.md)
effects:
    - effect: This ability targets only enemies with [line of effect](../../../../rule/combat/line-of-effect.md) to your companion.
      name: Special
    - effect: Your companion [shifts](../../../../movement/shifting.md) up to a number of squares equal to their [Intuition](../../../../rule/character/intuition.md) score. During this movement, they are invisible. They then make a [power roll](../../../../rule/dice/power-roll.md).
      name: Effect
      roll: Power Roll + [Intuition](../../../../rule/character/intuition.md)
      tier1: 4 damage; P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
      tier2: 6 damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
      tier3: 10 damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
flavor: Surprised to see me?
keywords:
    - Area
    - Companion
    - Magic
level: "2"
name: Jump Scare
power_roll_characteristic: '[Intuition](../../../../rule/character/intuition.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/jump-scare
subclass: prowler
target: Each enemy in the area
tier1: 4 damage; P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
tier2: 6 damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
tier3: 10 damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
type: ability
---

*Surprised to see me?*

| **Area, Companion, Magic** | **[Main action](../../../../rule/combat/turn.md)** |
|----------------------------|----------------:|
| **📏 2 [burst](../../../../rule/combat/burst.md)**             | **🎯 Each enemy in the area** |

**Special:** This ability targets only enemies with [line of effect](../../../../rule/combat/line-of-effect.md) to your companion.

**Effect:** Your companion [shifts](../../../../movement/shifting.md) up to a number of squares equal to their [Intuition](../../../../rule/character/intuition.md) score. During this movement, they are invisible. They then make a [power roll](../../../../rule/dice/power-roll.md).

**[Power Roll](../../../../rule/dice/power-roll.md) + [Intuition](../../../../rule/character/intuition.md):**

- **≤11:** 4 damage; P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
- **12-16:** 6 damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
- **17+:** 10 damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
