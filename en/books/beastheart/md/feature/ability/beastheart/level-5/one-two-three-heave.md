---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 10 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 15 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 20 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 8; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    - effect: If your companion is [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target, this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) can ignore the target's [stability](scc.v1:mcdm.heroes.v1/rule.character/stability).
      name: Effect
flavor: Harnessing your companion's strength, you send your foe flying.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "5"
name: One, Two, Three, Heave
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/one-two-three-heave
target: One creature
tier1: 10 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 15 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 20 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 8; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
type: ability
---

*Harnessing your companion's strength, you send your foe flying.*

| **Beastheart, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|---------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                        | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 10 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **12-16:** 15 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **17+:** 20 + M damage; vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 8; [prone](scc.v1:mcdm.heroes.v1/condition/prone)

**Effect:** If your companion is [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target, this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) can ignore the target's [stability](scc.v1:mcdm.heroes.v1/rule.character/stability).
