---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 9 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 13 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 18 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    - effect: Your companion can forgo dealing damage to targets of your choice.
      name: Effect
flavor: Your companion plows through the front lines, tossing enemies—and allies—this way and that.
keywords:
    - Area
    - Charge
    - Companion
level: "9"
name: Juggernaut
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/juggernaut
subclass: punisher
target: Each creature
tier1: 9 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 13 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 18 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
type: ability
---

*Your companion plows through the front lines, tossing enemies—and allies—this way and that.*

| **Area, Charge, Companion** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|-----------------------------|----------------:|
| **📏 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)**              | **🎯 Each creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 9 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **12-16:** 13 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **17+:** 18 damage; vertical [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)

**Effect:** Your companion can forgo dealing damage to targets of your choice.
