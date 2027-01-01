---
action_type: '[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: You deal sonic damage equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score to the target and [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) them up to a number of squares equal to 1 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. If this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) [pushes](scc.v1:mcdm.heroes.v1/movement/forced-movement) the target away from the creature they damaged, the creature takes half the triggering damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) is doubled.
flavor: The force of your counterattack cracks the air.
keywords:
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - Weapon
level: "1"
name: Thunderclap
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/thunderclap
subclass: punisher
target: One enemy
trigger: The target deals damage to a creature.
type: ability
---

*The force of your counterattack cracks the air.*

| **[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), Weapon** | **[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)** |
|-------------------|---------------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**    | **🎯 One enemy**     |

**Trigger:** The target deals damage to a creature.

**Effect:** You deal sonic damage equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score to the target and [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) them up to a number of squares equal to 1 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. If this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) [pushes](scc.v1:mcdm.heroes.v1/movement/forced-movement) the target away from the creature they damaged, the creature takes half the triggering damage.

**Spend 1 Ferocity:** The [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) is doubled.
