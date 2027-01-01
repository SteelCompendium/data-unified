---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: 3 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 3 fire damage
      tier2: 5 fire damage
      tier3: 8 fire damage
    - effect: If your companion is in the area, they deal fire damage equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score to each target.
      name: Effect
flavor: As your arrows rain down on your foes, flames spiral around your companion, setting the arrows ablaze.
keywords:
    - Area
    - Beastheart
    - Weapon
level: "1"
name: Rain of Fire
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/rain-of-fire
target: Each enemy in the area
tier1: 3 fire damage
tier2: 5 fire damage
tier3: 8 fire damage
type: ability
---

*As your arrows rain down on your foes, flames spiral around your companion, setting the arrows ablaze.*

| **Area, Beastheart, Weapon** |              **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|------------------------------|-----------------------------:|
| **📏 3 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5**       | **🎯 Each enemy in the area** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 3 fire damage
- **12-16:** 5 fire damage
- **17+:** 8 fire damage

**Effect:** If your companion is in the area, they deal fire damage equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score to each target.
