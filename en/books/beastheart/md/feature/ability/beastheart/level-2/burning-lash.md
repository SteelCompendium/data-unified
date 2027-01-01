---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 2'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 6 + I fire or lightning damage; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 9 + I fire or lightning damage; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 14 + I fire or lightning damage; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))
    - cost: Spend 1 Ferocity
      effect: If you are within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) of the target, you can use a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver) to wield a second whip, dealing extra fire or lightning damage equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
flavor: A blazing tongue of energy entangles a foe.
keywords:
    - Companion
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: Burning Lash
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/burning-lash
subclass: spark
target: One creature
tier1: 6 + I fire or lightning damage; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 9 + I fire or lightning damage; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 14 + I fire or lightning damage; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))
type: ability
---

*A blazing tongue of energy entangles a foe.*

| **Companion, Magic, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|---------------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 2**                              | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 6 + I fire or lightning damage; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **12-16:** 9 + I fire or lightning damage; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **17+:** 14 + I fire or lightning damage; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))

**Spend 1 Ferocity:** If you are within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) of the target, you can use a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver) to wield a second whip, dealing extra fire or lightning damage equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
