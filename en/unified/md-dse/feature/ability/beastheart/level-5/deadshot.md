---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
cost_amount: "9"
cost_resource: Ferocity
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 12 + I damage
      tier2: 18 + I damage
      tier3: 30 + I damage
    - effect: If you are hidden, you remain hidden after the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
      name: Effect
feature_type: ability
file_basename: deadshot
file_dpath: feature/ability/beastheart/level-5
flavor: You channel your companion's feral senses to take the perfect shot.
item_id: deadshot
item_name: Deadshot
keywords:
    - Beastheart
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "5"
name: Deadshot
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/deadshot
source: mcdm.beastheart.v1
target: One creature or object
tier1: 12 + I damage
tier2: 18 + I damage
tier3: 30 + I damage
type: ability
---

```ds-feature
cost: 9 Ferocity
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15'
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 12 + I damage
      tier2: 18 + I damage
      tier3: 30 + I damage
    - effect: If you are hidden, you remain hidden after the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
      name: Effect
feature_type: ability
flavor: You channel your companion's feral senses to take the perfect shot.
keywords:
    - Beastheart
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 9 Ferocity
    distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15'
    effects:
        - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
          tier1: 12 + I damage
          tier2: 18 + I damage
          tier3: 30 + I damage
        - effect: If you are hidden, you remain hidden after the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
          name: Effect
    flavor: You channel your companion's feral senses to take the perfect shot.
    keywords:
        - Beastheart
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "5"
    name: Deadshot
    power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/deadshot
    target: One creature or object
    tier1: 12 + I damage
    tier2: 18 + I damage
    tier3: 30 + I damage
    type: ability
name: Deadshot
target: One creature or object
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
