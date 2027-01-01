---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
distance: 5 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 20
effects:
    - effect: Your companion summons a ghostly pack of creatures that resemble them to fill the area. The pack can appear in and move through creatures, objects, and terrain. Once summoned, the pack moves in a straight line toward your companion until it's centered on your companion's space, then continues moving in a straight line until it is up to 20 squares away.
      name: Effect
    - effect: Your companion targets each enemy inside the pack's area during its movement once with the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). If a creature is killed by this ability, their body is dragged off to Quintessence to be devoured at leisure.
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 9 damage
      tier2: 13 damage
      tier3: 18 damage
flavor: Your companion summons a ravening pack of spectral ancestors to devour your foes.
keywords:
    - Area
    - Companion
    - Magic
level: "9"
name: Wild Hunt
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/wild-hunt
subclass: spark
target: Each enemy in the area
tier1: 9 damage
tier2: 13 damage
tier3: 18 damage
type: ability
---

*Your companion summons a ravening pack of spectral ancestors to devour your foes.*

| **Area, Companion, Magic** |              **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------|-----------------------------:|
| **📏 5 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 20**    | **🎯 Each enemy in the area** |

**Effect:** Your companion summons a ghostly pack of creatures that resemble them to fill the area. The pack can appear in and move through creatures, objects, and terrain. Once summoned, the pack moves in a straight line toward your companion until it's centered on your companion's space, then continues moving in a straight line until it is up to 20 squares away.

Your companion targets each enemy inside the pack's area during its movement once with the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). If a creature is killed by this ability, their body is dragged off to Quintessence to be devoured at leisure.

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 9 damage
- **12-16:** 13 damage
- **17+:** 18 damage
