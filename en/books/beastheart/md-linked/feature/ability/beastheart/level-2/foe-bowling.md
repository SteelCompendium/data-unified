---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 5 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 3 + M damage; [push](../../../../movement/forced-movement.md) 2; M < WEAK [prone](../../../../condition/prone.md)
      tier2: 5 + M damage; [push](../../../../movement/forced-movement.md) 3; M < AVERAGE [prone](../../../../condition/prone.md)
      tier3: 8 + M damage; [push](../../../../movement/forced-movement.md) 4; M < STRONG [prone](../../../../condition/prone.md)
    - effect: If the target is [force moved](../../../../movement/forced-movement.md) at least 1 square, an enemy [adjacent](../../../../rule/combat/adjacent.md) to the target at the end of this [forced movement](../../../../movement/forced-movement.md) is also targeted by this ability's [power roll](../../../../rule/dice/power-roll.md), but they don't trigger this effect.
      name: Effect
flavor: Your companion sends one enemy tumbling into another, taking them both out.
keywords:
    - Charge
    - Companion
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "2"
name: Foe Bowling
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/foe-bowling
subclass: punisher
target: One creature
tier1: 3 + M damage; [push](../../../../movement/forced-movement.md) 2; M < WEAK [prone](../../../../condition/prone.md)
tier2: 5 + M damage; [push](../../../../movement/forced-movement.md) 3; M < AVERAGE [prone](../../../../condition/prone.md)
tier3: 8 + M damage; [push](../../../../movement/forced-movement.md) 4; M < STRONG [prone](../../../../condition/prone.md)
type: ability
---

*Your companion sends one enemy tumbling into another, taking them both out.*

| **Charge, Companion, [Melee](../../../../rule/combat/melee.md), [Strike](../../../../rule/combat/strike.md), Weapon** | **[Main action](../../../../rule/combat/turn.md)** |
|----------------------------------------------|----------------:|
| **📏 [Melee](../../../../rule/combat/melee.md) 1**                               | **🎯 One creature** |

**[Power Roll](../../../../rule/dice/power-roll.md) + [Might](../../../../rule/character/might.md):**

- **≤11:** 3 + M damage; [push](../../../../movement/forced-movement.md) 2; M < WEAK [prone](../../../../condition/prone.md)
- **12-16:** 5 + M damage; [push](../../../../movement/forced-movement.md) 3; M < AVERAGE [prone](../../../../condition/prone.md)
- **17+:** 8 + M damage; [push](../../../../movement/forced-movement.md) 4; M < STRONG [prone](../../../../condition/prone.md)

**Effect:** If the target is [force moved](../../../../movement/forced-movement.md) at least 1 square, an enemy [adjacent](../../../../rule/combat/adjacent.md) to the target at the end of this [forced movement](../../../../movement/forced-movement.md) is also targeted by this ability's [power roll](../../../../rule/dice/power-roll.md), but they don't trigger this effect.
