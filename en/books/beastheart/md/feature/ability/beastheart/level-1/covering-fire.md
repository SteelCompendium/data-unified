---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 2 + I damage
      tier2: 4 + I damage
      tier3: 6 + I damage
    - effect: If the target is not [prone](scc.v1:mcdm.heroes.v1/condition/prone), they must use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to fall [prone](scc.v1:mcdm.heroes.v1/condition/prone) or take extra damage equal to twice your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score. Your companion can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
      name: Effect
flavor: Keep your head down, or I'll shoot it off!
keywords:
    - Beastheart
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: Covering Fire
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/covering-fire
subtype: signature
target: One creature
tier1: 2 + I damage
tier2: 4 + I damage
tier3: 6 + I damage
type: ability
---

*Keep your head down, or I'll shoot it off!*

| **Beastheart, [Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** |     **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------------------|--------------------:|
| **📏 [Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5**                        | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 2 + I damage
- **12-16:** 4 + I damage
- **17+:** 6 + I damage

**Effect:** If the target is not [prone](scc.v1:mcdm.heroes.v1/condition/prone), they must use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to fall [prone](scc.v1:mcdm.heroes.v1/condition/prone) or take extra damage equal to twice your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score. Your companion can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
