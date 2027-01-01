---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
distance: 5 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 1
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 cold damage; I < WEAK [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
      tier2: 7 cold damage; I < AVERAGE [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
      tier3: 12 cold damage; I < STRONG [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
    - effect: While [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) this way, a creature takes 5 cold damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn). A creature killed by this ability becomes an ice statue and their space is [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain).
      name: Effect
flavor: Black frost freezes boots to the floor and creeps up trapped victims until they're completely encased in ice.
keywords:
    - Area
    - Companion
    - Magic
level: "6"
name: Killing Frost
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-6/killing-frost
subclass: spark
target: Each enemy in the area
tier1: 5 cold damage; I < WEAK [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
tier2: 7 cold damage; I < AVERAGE [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
tier3: 12 cold damage; I < STRONG [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
type: ability
---

*Black frost freezes boots to the floor and creeps up trapped victims until they're completely encased in ice.*

| **Area, Companion, Magic** |              **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------|-----------------------------:|
| **📏 5 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 1**     | **🎯 Each enemy in the area** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 5 cold damage; I < WEAK [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
- **12-16:** 7 cold damage; I < AVERAGE [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
- **17+:** 12 cold damage; I < STRONG [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)

**Effect:** While [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) this way, a creature takes 5 cold damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn). A creature killed by this ability becomes an ice statue and their space is [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain).
