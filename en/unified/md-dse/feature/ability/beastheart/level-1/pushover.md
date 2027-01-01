---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 3 Ferocity
cost_amount: "3"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
      tier2: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
      tier3: 11 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6
    - effect: This [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) can pass through your space but not end there. If the target passes through your space, they fall [prone](scc.v1:mcdm.heroes.v1/condition/prone) and take extra damage equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
      name: Effect
feature_type: ability
file_basename: pushover
file_dpath: feature/ability/beastheart/level-1
flavor: You and your companion surround your foe in order to bring them down.
item_id: pushover
item_name: Pushover
keywords:
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: Pushover
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/pushover
source: mcdm.beastheart.v1
target: One creature or object
tier1: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
tier2: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
tier3: 11 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6
type: ability
---

```ds-feature
cost: 3 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
      tier2: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
      tier3: 11 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6
    - effect: This [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) can pass through your space but not end there. If the target passes through your space, they fall [prone](scc.v1:mcdm.heroes.v1/condition/prone) and take extra damage equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
      name: Effect
feature_type: ability
flavor: You and your companion surround your foe in order to bring them down.
keywords:
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 3 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
          tier2: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
          tier3: 11 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6
        - effect: This [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) can pass through your space but not end there. If the target passes through your space, they fall [prone](scc.v1:mcdm.heroes.v1/condition/prone) and take extra damage equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score.
          name: Effect
    flavor: You and your companion surround your foe in order to bring them down.
    keywords:
        - Companion
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "1"
    name: Pushover
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/pushover
    target: One creature or object
    tier1: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
    tier2: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
    tier3: 11 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6
    type: ability
name: Pushover
target: One creature or object
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
