---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 7 Ferocity
cost_amount: "7"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 7 + I damage; P < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier2: 10 + I damage; P < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier3: 14 + I damage; P < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    - effect: Whenever a target more than 3 squares away from you fails the [saving throw](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) while [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) this way, you can [pull](scc.v1:mcdm.heroes.v1/movement/forced-movement) the target up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action).
      name: Effect
feature_type: ability
file_basename: jaws-of-death
file_dpath: feature/ability/beastheart/level-3
flavor: Spectral teeth clamp on a foe, chaining them to you and draining their life essence.
item_id: jaws-of-death
item_name: Jaws of Death
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "3"
name: Jaws of Death
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/jaws-of-death
source: mcdm.beastheart.v1
target: One creature
tier1: 7 + I damage; P < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier2: 10 + I damage; P < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier3: 14 + I damage; P < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
type: ability
---

```ds-feature
cost: 7 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 7 + I damage; P < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier2: 10 + I damage; P < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier3: 14 + I damage; P < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    - effect: Whenever a target more than 3 squares away from you fails the [saving throw](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) while [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) this way, you can [pull](scc.v1:mcdm.heroes.v1/movement/forced-movement) the target up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action).
      name: Effect
feature_type: ability
flavor: Spectral teeth clamp on a foe, chaining them to you and draining their life essence.
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 7 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
          tier1: 7 + I damage; P < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
          tier2: 10 + I damage; P < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
          tier3: 14 + I damage; P < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
        - effect: Whenever a target more than 3 squares away from you fails the [saving throw](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) while [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) this way, you can [pull](scc.v1:mcdm.heroes.v1/movement/forced-movement) the target up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action).
          name: Effect
    flavor: Spectral teeth clamp on a foe, chaining them to you and draining their life essence.
    keywords:
        - Beastheart
        - Magic
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "3"
    name: Jaws of Death
    power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/jaws-of-death
    target: One creature
    tier1: 7 + I damage; P < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    tier2: 10 + I damage; P < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    tier3: 14 + I damage; P < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    type: ability
name: Jaws of Death
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
